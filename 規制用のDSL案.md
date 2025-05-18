# BBSDSL（改訂版）

掲示板用 投稿規制ルール DSL

---

## 1. 概要

本DSL（ドメイン特化言語）は、管理画面から **一行テキスト** で大量の投稿規制ルールを定義・運用できるよう設計されています。

- **非エンジニア** 管理者でも覚えやすいシンプル文法  
- 各ルールに「名前」「リスト種別」「条件式」「アクション」「エラーコード」「メタ情報」「フィールド置換」「フィールド設定」を一行で指定  
- 後続ルール参照（`USE`）や、レート制限・スコアリング・外部API連携などの高度機能にも対応  
- **コメント記法** で自由にメモを残せる  
- `SET` アクションで `user_info`／`unique` ハッシュへの値セット機能を標準搭載  

---

## 2. 文法構成

```
<ルール名>: [<リスト種別>] <条件式> => <アクション> [<置換指定>] [; ERROR <エラーコード>]
    [; <メタ機能>] [; SET <キー>=<値>(,<キー>=<値>)*] [# コメント]
```

- **ルール名**  
  - `/[A-Za-z_]\w*/`  
- **リスト種別**（省略可）  
  - `BLACKLIST`（デフォルト）／`WHITELIST`  
- **条件式**：`<フィールド> <演算子> <値>` を `AND`/`OR`/`()` で結合  
- **アクション**  
  - `BLOCK`／`ALLOW_IP`／`REPLACE`／`SCORE_ADD`／`SCORE_SUB`／`SCORE_CLEAR`／`SCORE_GT`／`SET`／`USE`  
- **置換指定**（`REPLACE` のみ）  
  ```
  [<フィールド>] /正規表現/ TO "置換後文字列"
  ```  
- **エラーコード**：`; ERROR <数値>`  
- **メタ機能**（省略可、複数可）  
  - `EXPIRE AT "YYYY-MM-DDTHH:MM:SS"`  
  - `EXPIRE AFTER(<数値><sec|min|h|d>)`  
  - `NOTIFY_ADMIN WITH code=<数値>`  
  - `LOG_IF true|false`  
- **SET**：`; SET user_info.foo="bar",unique.count=1`  
- **コメント**：  
  - 行末：`# コメント` または `// コメント`  
  - ブロック：`/* … */`  

---

## 3. フィールド一覧

| フィールド               | 説明                                    |
|------------------------|---------------------------------------|
| `message`              | 投稿本文                                 |
| `mail`                 | 投稿者メールアドレス                           |
| `name`                 | 投稿者名                                 |
| `title`                | スレッドタイトル                              |
| `ip`                   | 投稿元 IP                                 |
| `ua`                   | User-Agent                             |
| `session_id`           | セッションID                              |
| `user_info.<キー>`     | 忍法帖データハッシュ                     |
| `unique.<キー>`        | 管理者が提供する追加情報ハッシュ                         |

---

## 4. 演算子一覧

| 演算子                 | 意味                                                | 値の例                                    |
|----------------------|---------------------------------------------------|----------------------------------------|
| `HAS`                | 部分文字列を含む                                         | `"spam"`                                |
| `NOT_HAS`            | 部分文字列を含まない                                      | `"bot"`                                 |
| `MATCH`              | 正規表現マッチ（`/…/`）                                   | `/bot\|spider/i`                         |
| `EQ`                 | 等しい                                              | `"OK"`                                  |
| `NEQ`                | 等しくない                                           | `"NG"`                                  |
| `IN`                 | リスト内に含まれる                                         | `["a","b","c"]`                         |
| `NOT_IN`             | リスト内に含まれない                                       | `["JP","US"]`                           |
| `LT`/`GT`/`LE`/`GE`  | 数値・文字数・日付の比較                                     | `18` / `500` / `"2025-01-01"`            |
| `EXISTS`             | フィールドが定義済みか                                       | —                                      |
| `NOT_EXISTS`         | フィールドが未定義か                                        | —                                      |
| `EMPTY`              | 値が空または未定義か                                        | —                                      |
| `NOT_EMPTY`          | 値が空でないか                                           | —                                      |
| `COUNT_WITHIN(...)`  | 一定期間内の件数カウント (`COUNT_WITHIN(5min)`)          | —                                      |
| `UNIQUE_WITHIN(...)` | 同一内容リプレイ検知 (`UNIQUE_WITHIN(1h)`)               | —                                      |
| `API_CHECK(...)`     | 外部 API へ問い合わせ (`API_CHECK("url", message)`)       | —                                      |

---

## 5. 論理結合子

- `AND`：全て満たす  
- `OR`：いずれか満たす  
- `()`：グルーピング  

例：

```text
(message HAS "buy" OR message HAS "sell") AND ua MATCH /bot/
```

---

## 6. アクション一覧

| アクション       | 動作                                                |
|---------------|---------------------------------------------------|
| `BLOCK`       | 書き込みを完全に禁止                                        |
| `ALLOW_IP`    | IP を表示して書き込みを許可                                   |
| `REPLACE`     | `/pattern/ TO "to"` で指定フィールド中の全マッチを置換／削除（`to=""`で削除） |
| `SCORE_ADD`   | スコアを加算                                           |
| `SCORE_SUB`   | スコアを減算                                           |
| `SCORE_CLEAR` | スコアをリセット                                         |
| `SCORE_GT`    | スコア閾値超過で `BLOCK`                                |
| `SET`         | `user_info`／`unique` ハッシュにキー・値を設定              |
| `USE`         | 別ルールを再評価（再帰、深さ制限付き）                       |

---

## 7. メタ機能

- `; ERROR <数値>`  
- `; EXPIRE AT "YYYY-MM-DDTHH:MM:SS"`  
- `; EXPIRE AFTER(<数値><sec|min|h|d>)`  
- `; NOTIFY_ADMIN WITH code=<数値>`  
- `; LOG_IF true|false`  

---

## 8. コメント

1. **行コメント**：`#` または `//`  
2. **ブロックコメント**：`/* … */`

---

## 9. 文法例（抜粋）

```perl
use Regexp::Grammars;

my $DSL_BODY = qr{
  <rule_file> <[comment]>* <[rule_line]>* <[comment]>* <rule_file>

  <rule_line>
    <name> ':' <ws>
    <list_type>? <ws>
    <cond: <group> ( <ws> <logic_op> <ws> <group> )* > <ws>
    '=>' <ws>
    <action: BLOCK|ALLOW_IP|REPLACE|SCORE_ADD|SCORE_SUB
             |SCORE_CLEAR|SCORE_GT|SET|USE> <ws>
    (?: 
      <replace_field: message|mail|name|title|ip|ua|session_id> <ws>
      <replace_pat: /(?:[^\\/\\]|\\.)+/(?:[ismx]*)> <ws>
      TO <ws>
      <replace_to: /"(?:[^"\\]|\\.)*"/>
    )? <ws>
    ( ';' <ws> ERROR <ws> <error_code:\d+> )? <ws>
    (<meta: ';' <ws> (EXPIRE <ws> AT <ws> ".*?"
                       |EXPIRE <ws> AFTER <ws> \(.*?\)
                       |NOTIFY_ADMIN <ws> WITH <ws> code=\d+
                       |LOG_IF <ws> (?:true|false))
    >)* <ws>
    ( <comment> )?
  <rule_line>

  <name:       /[A-Za-z_]\w*/>
  <list_type:  /BLACKLIST|WHITELIST/>
  <group: <expr> | '\(' <ws> <cond> <ws> '\)'>
  <expr: <field> <ws> <op> <ws> <value>>
  <field: message|mail|name|title|ip|ua|session_id
           |user_info\.[A-Za-z0-9_]+|unique\.[A-Za-z0-9_]+>
  <op: HAS|NOT_HAS|MATCH|EQ|NEQ|IN|NOT_IN|LT|GT|LE|GE
       |EXISTS|NOT_EXISTS|EMPTY|NOT_EMPTY
       |COUNT_WITHIN|UNIQUE_WITHIN|API_CHECK>
  <value: /"(?:[^"\\]|\\.)*"/s
        |/\[(?:[^\]\[]|\\.)*\]/s
        |/\/(?:[^\/\\]|\\.)*\/[ismx]*/
        |/\d+/
        |/\S+/>
  <logic_op: AND|OR>
  <error_code: /\d+/>
  <ws: \s*>
}xms;

my $DSL_GRAMMAR = qr{\A $DSL_BODY \z}xms;
```

---

## 10. 実装ポイント

1. **パース＆AST化**：全文アンカー付きでキャッシュ  
2. **適用関数**：`apply_rules($ctx)` で実行  
3. **REPLACE**：指定フィールドを `s/$pat/$to/g`  
4. **SET**：`user_info`／`unique` へ代入  
5. **USE**：深さ制限付きで再帰  
6. **メタ**：`expire`→スキップ、`notify_admin`→通知、`log_if`→ログ  

---

## 11. 運用上の注意

- **優先度管理**：登録順または明示的フィールド  
- **文法エラー検知**：登録時にフィードバック  
- **パフォーマンス**：数百〜千ルール対応可能  
- **ログ・通知**：`LOG_IF`／`NOTIFY_ADMIN` を活用  

---
