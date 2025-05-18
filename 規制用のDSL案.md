# EXDSL(仮称)

EXぜろちゃんねる用 規制ルールDSL

---

## 1. 概要

本DSL（ドメイン特化言語）は、管理画面から **一行テキスト** で大量の投稿規制ルールを定義・運用できるよう設計されています。

* **非エンジニア** 管理者でも覚えやすいシンプル文法
* 各ルールに「名前」「リスト種別（黒／白）」「条件式」「アクション」「エラーコード」を一行で指定
* 後続ルール参照や、レート制限・スコアリング・外部API連携などの高度機能に対応
* **コメント記法** でメモを自由に残せる
* **user\_info 設定** 機能を追加可能

---

## 2. DSL 全体構成

```
<ルール名>: [<リスト種別>] <条件式> => <アクション> [WITH <パラメータ>] [; ERROR <エラーコード>] [; <メタ機能>] [; SET <user_info キー>=<値>] [# コメント]
```

* `<ルール名>`：識別子（後続で `USE <ルール名>` による参照可）
* `<リスト種別>`（省略可）：

  * `BLACKLIST`（デフォルト）：マッチ時に規制対象
  * `WHITELIST`：マッチ時に許可（未マッチは別ルールへフォールスルー）
* `<条件式>`：フィールド＋演算子＋値を `AND`/`OR` でつないだ論理式
* `<アクション>`：

  * `BLOCK`／`ALLOW_IP`／`DELETE_WORD`／`REPLACE_WORD`
  * `SCORE_ADD`／`SCORE_SUB`／`SCORE_CLEAR`／`SCORE_GT`
  * `SET`
* `WITH <パラメータ>`（省略可）：アクション固有の引数
* `; ERROR <エラーコード>`（省略可）：管理用エラー番号
* `; <メタ機能>`（省略可）：`EXPIRE AT`/`AFTER`、`NOTIFY_ADMIN`、`LOG_IF` 等
* `; SET <user_info キー>=<値>`：（例：`user_info.is_ban="checked"`）
* `# コメント`／`// コメント`：行末コメント。行頭から単独行コメントも可
* `/* ... */`：ブロックコメント（複数行）

---

## 3. フィールド一覧

| フィールド            | 内容                                            |
| ---------------- | --------------------------------------------- |
| `message`        | 投稿本文                                          |
| `mail`           | 投稿者メールアドレス                                    |
| `name`           | 投稿者名                                          |
| `title`          | スレッドタイトル                                      |
| `ip`             | 投稿元 IP アドレス                                   |
| `ua`             | User-Agent                                    |
| `session_id`     | セッションID                                       |
| `user_info.<キー>` | 忍法帖情報ハッシュ（例：`user_info.ninLv`, `user_info.is_ban`） |
| `unique.<キー>` | 追加情報ハッシュ（例：`unique.data_1`, `unique.data_2`） |

---

## 4. 演算子一覧

| 演算子                 | 意味                  | 値の形式例                         |
| ------------------- | ------------------- | ----------------------------- |
| `HAS`               | 部分文字列を含む            | `"spam"`                      |
| `NOT_HAS`           | 部分文字列を含まない          | `"bot"`                       |
| `MATCH`             | 正規表現マッチ（`/…/` リテラル） | `/bot spider/i`        |
| `EQ`                | 等しい                 | `"CN-OK"`                     |
| `NEQ`               | 等しくない               | `"guest"`                     |
| `IN`                | リスト内に含まれる           | `["a","b","c"]`               | 
| `NOT_IN`            | リスト内に含まれない          | `["JP","US"]`                 |
| `LT`/`GT`/`LE`/`GE` | 数値／文字数／日付などの大小比較    | `18` / `500` / `"2025-01-01"` |

---

## 5. 論理結合子

* `AND`：論理積（全条件を満たす）
* `OR`：論理和（いずれか満たす）
* `()`：グルーピング

```text
(message HAS "buy" OR message HAS "sell") AND ua MATCH /bot/
```

---

## 6. アクション一覧

| アクション          | 動作内容                                  |
| -------------- | ------------------------------------- |
| `BLOCK`        | 書き込みを完全に禁止。                           |
| `ALLOW_IP`     | IPアドレスを表示した上で書き込みを許可。 |
| `DELETE_WORD`  | 条件にマッチしたワードをメッセージから削除。                |
| `REPLACE_WORD` | ワードを指定文字列に置換（`WITH replace_to="…"`）。  |
| `SCORE_ADD`    | 条件マッチごとにスコアを累積（後続の `SCORE_GT` 判定用）。   |
| `SCORE_SUB`    | 条件マッチごとにスコアを減算（負のスコア処理）。              |
| `SCORE_CLEAR`  | 累積スコアを 0 にリセット（クリア）。                  |
| `SCORE_GT`     | 累積スコアが指定値を超えたら規制（`BLOCK` 相当）。         |
| `SET`          | `user_info` ハッシュにキーと値を設定または上書き。       |

---

## 7. パラメータ

* `WITH replace_to="<文字列>"`：`REPLACE_WORD` の置換後文字列
* `WITH code="<文字列>"`      ：`ALLOW_IP` 時の表示コード
* `; ERROR <番号>`           ：管理用エラーコード
* `; SET <user_info キー>=<値>`：`user_info` に設定する値

---

## 8. ルール再利用

* `USE <ルール名>`：既存ルールを呼び出し、そのアクションを適用

```text
FinalCheck: USE SpamCheck
```

---

## 9. 高度機能

### 9.1 レートリミット

* `COUNT_WITHIN(<期間>)`：一定期間内の投稿数をカウント

  ```text
  session_id COUNT_WITHIN(5min) GT 10 => BLOCK ; ERROR 9001
  ```
* `UNIQUE_WITHIN(<期間>)`：同一内容の投稿リプレイを検知

  ```text
  message UNIQUE_WITHIN(1h) EQ false => BLOCK ; ERROR 9002
  ```

### 9.2 キャプチャ＆再利用

* `MATCH … AS <変数名>`：正規表現キャプチャ結果を一時変数に格納

  ```text
  message MATCH /order\s+(\d{6})/ AS order_id
  OrderBlock: BLACKLIST order_id EQ "123456" => BLOCK ; ERROR 9101
  ```

### 9.3 スコアリング

* **スコア加算**：`SCORE_ADD <数値>`
* **スコア減算**：`SCORE_SUB <数値>`
* **スコアクリア**：`SCORE_CLEAR`
* **累積スコア判定**：`SCORE_GT <数値>`

```text
message MATCH /http:\/\//     => SCORE_ADD 1
ua MATCH /curl|wget/i         => SCORE_ADD 2
message MATCH /ok/i           => SCORE_SUB 1
SCORE_CLEAR                  => RESET   # 例：条件後にリセット
SCORE_GT 3                    => BLOCK ; ERROR 9201
```

### 9.4 外部サービス連携

* `API_CHECK("<URL>", <フィールド>)`：外部スパム判定APIへ問い合わせ

  ```text
  API_CHECK("https://spamapi.example.com/check", message) EQ true
      => BLOCK ; ERROR 9301
  ```

### 9.5 メタ管理機能

* `EXPIRE AT "<日時>"` / `EXPIRE AFTER(<期間>)`：期間限定ルール
* `NOTIFY_ADMIN WITH code=<番号>`：マッチ時に管理者へ通知
* `LOG_IF true|false`：監査ログへ出力

---

## 10. コメント機能

1. **行コメント**

   * `#` または `//` で行末までコメント
   * 単独行も可

   ```text
   # ファイル冒頭のコメント
   SpamCheck: BLACKLIST message HAS "spam" => BLOCK ; ERROR 1001  // スパム検知
   ```

2. **ブロックコメント**

   * `/* ... */` で複数行をコメント

   ```text
   /*
     休日セール禁止ルール
     2025/06/01 まで有効
   */
   HolidaySaleBan: BLACKLIST message HAS "sale" => BLOCK
       ; EXPIRE AT "2025-06-01T00:00:00"
   ```

---

## 11. 文法例（Regexp::Grammars）

```perl
use Regexp::Grammars;

my $grammar = qr{
  <rule_file>
    <[comment]>*
    <[rule_line]>*
    <[comment]>*
  <rule_file>

  <comment:
     (?:\# [^\n]*)
   | (?:\/\/ [^\n]*)
   | (?:\/\* .*? \*\/)
  >xs

  <rule_line>
    <name> ':' <ws>
    <list_type>? <ws>
    <cond:
      <expr> ( <[logic_op]> <expr> )*
    > <ws>

    '=>' <ws>

    <action:
      BLOCK
    | ALLOW_IP
    | DELETE_WORD
    | REPLACE_WORD
    | SCORE_ADD
    | SCORE_SUB
    | SCORE_CLEAR
    | SCORE_GT
    | SET
    > <ws>

    (<params: WITH \s+ <param_list> >)? <ws>
    ( ';' <ws> ERROR <ws> <error_code:\d+> )? <ws>
    (<meta:
       ';' <ws> (
         EXPIRE \s+ (?:AT|AFTER) \s+ \S+
       | NOTIFY_ADMIN \s+ WITH \s+ code=\d+
       | LOG_IF \s+ (?:true|false)
       )
    >)* <ws>
    ( <comment> )?
  <rule_line>xsm

  <name:       /[A-Za-z_]\w*/ >
  <list_type:  /BLACKLIST|WHITELIST/ >
  <expr:       <field> <ws> <op> <ws> <value> >
  <field:      message|mail|name|title|ip|ua|session_id|user_info\.[A-Za-z0-9_]+|unique\.[A-Za-z0-9_]+ >
  <op:         HAS|NOT_HAS|MATCH|EQ|NEQ|IN|NOT_IN|LT|GT|LE|GE
              |COUNT_WITHIN|UNIQUE_WITHIN|SCORE_ADD|SCORE_SUB|SCORE_CLEAR|SCORE_GT
              |API_CHECK|SET >
  <value:
       /" (?: [^"\\] | \\ . )* "/
     | /\[ (?: [^\]\[] | \\ . )* \]/s   # 配列リテラル内も改行OK
     | /\/ (?: [^\/\\] | \\ . )* \/ [ismx]*/
     | /\d+/
     | /\S+/
  >
  <logic_op:  AND|OR >
  <param_list:
    <param> ( <ws> ',' <ws> <param> )*
  >
  <param:     /[A-Za-z_]\w*/ '=' (/" (?:[^"\\]|\\.)* "/ | /\d+/) >
  <error_code:/\d+/ >
  <ws:        \s* >
}xs;
```

---

## 12. 評価モデル／実装ポイント

1. **パース ＆ AST 化**

   * 起動時またはルール更新時に一括処理してメモリにキャッシュ
2. **リスト種別判定**

   * `BLACKLIST`：`eval_rule()==true` → アクション実行
   * `WHITELIST`：`eval_rule()==true` → 許可、未マッチ時は次ルールまたはデフォルト処理
3. **アクション実行**

   * `BLOCK`：書き込み拒否レスポンス
   * `ALLOW_IP`: IP 表示後許可
   * `DELETE_WORD`/`REPLACE_WORD`: `$ctx->{message}` を書き換え
   * `SCORE_ADD`/`SCORE_SUB`/`SCORE_CLEAR`/`SCORE_GT`: スコア管理
   * `SET`: `$ctx->{user_info}{<キー>}` に指定値を代入
4. **エラーコード**

   * フロント／ログで参照できるよう返却値に含める
5. **テスト機能**

   * 管理画面で擬似投稿 ⇒ どのルールにマッチしたか／何を実行したか即時結果表示

---

## 13. 運用上の注意

* **優先度管理**：ルール登録順 or 明示的優先度フィールドで制御
* **文法エラー検知**：登録時のパースエラーを管理画面にフィードバック
* **パフォーマンス**：数百～千ルールでも、ASTキャッシュ＋高速評価で対応可能
* **ログ・通知**：`LOG_IF`／`NOTIFY_ADMIN` を組み合わせ、重要事象を見逃さない

---
