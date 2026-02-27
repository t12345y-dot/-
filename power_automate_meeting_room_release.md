# Power Automate 会議室スロット自動解放フロー 設定手順

## 概要
毎日16:00 JSTに実行し、翌営業日の会議室予約ブロック（プレースホルダー）を自動削除するクラウドフローです。

---

## 事前準備

### 1. 必要な権限の確認
- `JP_TYO_FRO_14_001_[Priority]` カレンダーへの **削除権限** を実行アカウントに付与済みであること
- 「Japanese Holidays」カレンダーが Outlook に追加済みであること

### 2. ログ用 SharePoint リストの作成（任意）
SharePoint に以下の列を持つリスト「会議室解放ログ」を作成する：

| 列名 | 型 |
|---|---|
| Title | 1行テキスト（実行日時を記入） |
| TARGET_BUSINESS_DAY | 1行テキスト |
| EventsFound | 数値 |
| EventsDeleted | 数値 |
| EventsFailed | 数値 |
| ErrorMessage | 複数行テキスト |

---

## フロー全体構成

```
[トリガー] 繰り返し (毎日 16:00 JST)
│
├─ [変数の初期化] × 8個
│
├─ [変数の設定] DayOffset = 1
│
└─ [Do Until] IsBusinessDay = true
    ├─ CheckDate を計算
    ├─ 曜日チェック (土日判定)
    ├─ 祝日チェック (Japanese Holidays カレンダー照会)
    └─ 営業日確定 → varTargetDate にセット
         │
         ├─ [イベントの取得] 会議室カレンダー (TARGET_BUSINESS_DAY の全日)
         │
         ├─ [Apply to each] 取得したイベントを反復
         │   ├─ [条件] 件名が完全一致するか？
         │   │   ├─ はい → [イベントの削除] + 削除数カウント
         │   │   └─ いいえ → スキップ
         │   └─ [実行条件 (失敗時)] → 失敗数カウント + エラー記録
         │
         ├─ [SharePoint アイテムの作成] ログ記録
         │
         └─ [スコープ: エラーハンドリング]
             └─ 失敗時 → メール送信
```

---

## 手順詳細

### STEP 1: フローの新規作成

1. Power Automate (https://make.powerautomate.com) にアクセス
2. 左メニュー **「作成」** → **「スケジュール済みクラウドフロー」** を選択
3. 以下を設定して **「作成」**：

| 項目 | 設定値 |
|---|---|
| フロー名 | 会議室スロット自動解放 |
| 開始日 | 任意（本日でOK） |
| 繰り返し | 1日 |
| 時間 | 16 |
| 分 | 00 |
| タイムゾーン | (UTC+09:00) 大阪、札幌、東京 |

---

### STEP 2: 変数の初期化（8個）

トリガーの直下に **「新しいステップ」→「変数の初期化」** を8回追加する。

| 名前 | 型 | 初期値 |
|---|---|---|
| varDayOffset | 整数 | `1` |
| varIsBusinessDay | ブール値 | `false` |
| varCheckDate | 文字列 | （空白） |
| varTargetDate | 文字列 | （空白） |
| varEventsFound | 整数 | `0` |
| varEventsDeleted | 整数 | `0` |
| varEventsFailed | 整数 | `0` |
| varErrorMessage | 文字列 | （空白） |

---

### STEP 3: Do Until ループ（営業日探索）

**「新しいステップ」→「コントロール」→「Do Until」** を追加。

#### ループ終了条件
- 左辺：`varIsBusinessDay`（動的なコンテンツから選択）
- 演算子：`次の値に等しい`
- 右辺：`true`

#### ループ内ステップ 3-1：CheckDate を計算

**「アクションの追加」→「変数の設定」**

| 項目 | 設定値 |
|---|---|
| 名前 | varCheckDate |
| 値 | `addDays(utcNow(), variables('varDayOffset'), 'yyyy-MM-dd')` |

> ※ 「式」タブで上記を入力してください。

#### ループ内ステップ 3-2：曜日を取得

**「アクションの追加」→「変数の初期化」**（ループ内で都度上書き用）

代わりに **「条件」** を直接使う：

**「アクションの追加」→「コントロール」→「条件」**

条件式（「式」タブで入力）：
```
and(
  not(equals(dayOfWeek(variables('varCheckDate')), 0)),
  not(equals(dayOfWeek(variables('varCheckDate')), 6))
)
```

> `0` = 日曜日、`6` = 土曜日

##### 「はい」の分岐内（平日の場合）：

**「アクションの追加」→「Office 365 Outlook」→「イベントのカレンダー ビューを取得する (V2)」**

| 項目 | 設定値 |
|---|---|
| カレンダーID | `Japanese Holidays` |
| 開始時刻 | `formatDateTime(variables('varCheckDate'), 'yyyy-MM-dd')T00:00:00` |
| 終了時刻 | `formatDateTime(variables('varCheckDate'), 'yyyy-MM-dd')T23:59:59` |

**「アクションの追加」→「コントロール」→「条件」**

| 項目 | 設定値 |
|---|---|
| 左辺 | `length(outputs('イベントのカレンダービューを取得する(V2)')?['body/value'])` |
| 演算子 | `次の値に等しい` |
| 右辺 | `0` |

> 「式」タブで `length(outputs('イベントのカレンダービューを取得する(V2)')?['body/value'])` と入力

**祝日なし（「はい」）の場合：**

1. **「変数の設定」** → `varIsBusinessDay` = `true`
2. **「変数の設定」** → `varTargetDate` = `variables('varCheckDate')`

**祝日あり（「いいえ」）の場合：**

**「変数の増分」** → `varDayOffset` を `1` 増やす

##### 「いいえ」の分岐内（土日の場合）：

**「変数の増分」** → `varDayOffset` を `1` 増やす

---

### STEP 4: 会議室カレンダーからイベントを取得

Do Until の外（下）に追加。

**「新しいステップ」→「Office 365 Outlook」→「イベントのカレンダー ビューを取得する (V2)」**

| 項目 | 設定値 |
|---|---|
| カレンダーID | `JP_TYO_FRO_14_001_[Priority]` |
| 開始時刻 | `formatDateTime(variables('varTargetDate'), 'yyyy-MM-dd')T00:00:00+09:00` |
| 終了時刻 | `formatDateTime(variables('varTargetDate'), 'yyyy-MM-dd')T23:59:59+09:00` |

**「詳細オプションを表示する」** をクリックして：

| 項目 | 設定値 |
|---|---|
| $top | `50` |

取得後に **「変数の設定」** → `varEventsFound` に以下の式を設定：
```
length(outputs('イベントのカレンダービューを取得する(V2)_2')?['body/value'])
```

---

### STEP 5: Apply to each で各イベントを処理

**「新しいステップ」→「コントロール」→「それぞれに適用する」**

| 項目 | 設定値 |
|---|---|
| 以前の手順から出力を選択 | `body/value`（STEP 4のイベント一覧） |

#### 5-1: 件名の完全一致チェック

Apply to each 内に **「条件」** を追加：

| 項目 | 設定値 |
|---|---|
| 左辺 | `items('それぞれに適用する')?['subject']` |
| 演算子 | `次の値に等しい` |
| 右辺 | `[Priorityroom]To be released at 4:00 p.m. on the prior business day` |

> ⚠️ 件名は**完全一致**のみ。部分一致は使用しないこと。

#### 5-2:「はい」の分岐 ─ イベントを削除

**「アクションの追加」→「Office 365 Outlook」→「イベントの削除 (V2)」**

| 項目 | 設定値 |
|---|---|
| カレンダーID | `JP_TYO_FRO_14_001_[Priority]` |
| イベントID | `items('それぞれに適用する')?['id']` |

削除成功後に **「変数の増分」** → `varEventsDeleted` を `1` 増やす。

#### 5-3: 削除失敗時のエラーハンドリング

「イベントの削除 (V2)」のアクションの後に、**同じ「はい」分岐内**に **「変数の設定」** を追加。

このアクションの **「実行条件の設定」** を開き：
- `イベントの削除 (V2)` のチェックを以下に変更：
  - ✅ 失敗しました
  - ☐ 成功しました（外す）

| 項目 | 設定値 |
|---|---|
| 名前 | varEventsFailed |
| 値 | `add(variables('varEventsFailed'), 1)` |

続けて **「変数の設定」** → `varErrorMessage` にエラー内容を設定：
```
concat('イベント削除失敗 - ID:', items('それぞれに適用する')?['id'], ' エラー:', actions('イベントの削除_(V2)')?['error']?['message'])
```

#### 5-4:「いいえ」の分岐 ─ スキップ（何もしない）

分岐に何も追加しない（空のままでOK）。

---

### STEP 6: ログ記録（SharePoint）

Apply to each の外（下）に追加。

**「新しいステップ」→「SharePoint」→「アイテムの作成」**

| 項目 | 設定値 |
|---|---|
| サイトのアドレス | 自社 SharePoint サイト URL |
| リスト名 | 会議室解放ログ |
| Title | `formatDateTime(utcNow(), 'yyyy-MM-dd HH:mm:ss')` |
| TARGET_BUSINESS_DAY | `variables('varTargetDate')` |
| EventsFound | `variables('varEventsFound')` |
| EventsDeleted | `variables('varEventsDeleted')` |
| EventsFailed | `variables('varEventsFailed')` |
| ErrorMessage | `variables('varErrorMessage')` |

---

### STEP 7: エラー通知（失敗時のみメール送信）

#### スコープでエラーを一括管理

**「新しいステップ」→「コントロール」→「スコープ」** を STEP 4〜6 全体を囲むように作成し、名前を「メイン処理」とする。

その下に **「新しいステップ」→「Office 365 Outlook」→「メールの送信 (V2)」** を追加。

このメール送信アクションの **「実行条件の設定」** を開き：
- `スコープ「メイン処理」` のチェックを以下に変更：
  - ✅ 失敗しました
  - ✅ タイムアウトしました
  - ☐ 成功しました（外す）
  - ☐ スキップされました（外す）

| 項目 | 設定値 |
|---|---|
| 宛先 | フローオーナーのメールアドレス |
| 件名 | `[アラート] 会議室解放フロー失敗 - ` + `formatDateTime(utcNow(), 'yyyy-MM-dd')` |
| 本文 | 以下参照 |

**本文（式）：**
```
concat(
  '会議室スロット自動解放フローでエラーが発生しました。\n\n',
  '実行日時: ', formatDateTime(utcNow(), 'yyyy-MM-dd HH:mm:ss'), '\n',
  'TARGET_BUSINESS_DAY: ', variables('varTargetDate'), '\n',
  '取得イベント数: ', string(variables('varEventsFound')), '\n',
  '削除成功数: ', string(variables('varEventsDeleted')), '\n',
  '削除失敗数: ', string(variables('varEventsFailed')), '\n',
  'エラー内容: ', variables('varErrorMessage')
)
```

---

## 重要な安全制約チェックリスト

設定完了後、以下を必ず確認してください：

- [ ] 削除対象カレンダーが `JP_TYO_FRO_14_001_[Priority]` のみであること
- [ ] 件名フィルターが **完全一致**（`equals`）を使用していること
- [ ] 部分一致（`contains`）を使用していないこと
- [ ] 削除日付が `TARGET_BUSINESS_DAY` の 00:00〜23:59 のみであること
- [ ] イベント数が 0 件でもエラーなく正常終了すること（Apply to each は空でもエラーにならない）
- [ ] 成功通知が送信されないこと

---

## テスト手順

### テスト前の準備
1. 会議室カレンダーにテスト用イベントを1件作成：
   - 件名：`[Priorityroom]To be released at 4:00 p.m. on the prior business day`
   - 日付：翌営業日
2. 件名が異なるイベントも1件作成（削除されないことを確認するため）

### テスト実行
1. フロー編集画面右上の **「テスト」** → **「手動」** を選択
2. **「フローの実行」** をクリック
3. 実行履歴で各ステップの成功を確認

### 確認項目
- [ ] `varTargetDate` が翌営業日の日付になっている
- [ ] 対象イベントが削除されている
- [ ] 件名が異なるイベントは削除されていない
- [ ] SharePoint ログに実行記録が追加されている
- [ ] メール通知が送信されていない（成功時は通知なし）

---

## トラブルシューティング

### カレンダーIDが見つからない場合
- Office 365 Outlook コネクタの「カレンダーID」フィールドでドロップダウンから選択
- 表示されない場合は、対象カレンダーへの権限付与が必要

### 祝日カレンダーの名称が違う場合
- 「Japanese Holidays」が表示されない場合、Outlook の祝日カレンダーの正式名称を確認
- Outlook Web → カレンダー → 左サイドバーで確認

### タイムゾーンのズレ
- 日付計算は `utcNow()` を使用しているため、JST (+09:00) との差に注意
- 開始・終了時刻に `+09:00` を明示的に付与すること

---

## 式リファレンス

| 用途 | 式 |
|---|---|
| 翌日の日付 | `addDays(utcNow(), 1, 'yyyy-MM-dd')` |
| N日後の日付 | `addDays(utcNow(), variables('varDayOffset'), 'yyyy-MM-dd')` |
| 曜日取得（0=日, 6=土） | `dayOfWeek(variables('varCheckDate'))` |
| 日付のフォーマット | `formatDateTime(variables('varTargetDate'), 'yyyy-MM-dd')` |
| 配列の件数 | `length(outputs('アクション名')?['body/value'])` |
| 現在時刻（UTC） | `utcNow()` |
| 文字列結合 | `concat('text1', variables('var1'), 'text2')` |
