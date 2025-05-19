## 1. 概要

**BoardGuard DSL** は電子掲示板の投稿規制ルールを「一行テキスト」で定義し、管理画面から柔軟に追加・編集できるドメイン特化言語です。非エンジニア管理者でも理解しやすいシンプルな文法ながら、複雑な条件分岐、文字列／数値演算、時刻操作、外部サービス連携、投稿削除など多彩な機能を備えています。

---

## 2. バージョン履歴

* **v1.0** : ブラックリスト／ホワイトリスト、BLOCK／REPLACE／SCORE 系アクション、コメント・メタ情報対応
* **v1.1** : SET（user\_info／attr書き込み）、USE（ルール再利用）追加
* **v1.2** : 算術演算（+ - \* / %）、文字列関数（UPPER/LOWER/CONCAT/SUBSTR/REPLACE）追加
* **v1.3** : time フィールド、FORMAT\_TIME 関数追加
* **v1.4** : DELETE アクション（投稿削除）追加

---

## 3. 文法概要

```ebnf
<Rule> ::= <Name> ':' [<ListType>] <Condition> '=>' <Action> [<Args>...] [';' 'ERROR' <Code>] [';' <Meta>...] [# <Comment>]
```

* **Name** : 英字またはアンダースコアで始まる識別子 (\[A-Za-z\_]\w\*)
* **ListType** : BLACKLIST（デフォルト）/WHITELIST
* **Condition** : 式を AND/OR で結合、() でグルーピング
* **Action** : BLOCK, ALLOW\_IP, REPLACE, SCORE\_ADD, SCORE\_SUB, SCORE\_CLEAR, SCORE\_GT, SET, USE, DELETE
* **Args** : アクションごとの引数（後述）
* **; ERROR Code** : エラーコード
* **; Meta** : メタ情報（後述）
* **コメント** : 行末 # または //、ブロック /\* ... \*/

### 3.1 リテラルと式

| 種類     | 例                                                   |
| ------ | --------------------------------------------------- |
| 文字列    | 'hello world'                                       |
| 数値     | 123                                                 |
| 配列     | \['a','b','c']                                      |
| 正規表現   | /foo\d+/i                                           |
| フィールド  | message, user\_info.count, attr.status              |
| 算術式    | user\_info.count \* 3 + (10 / user\_info.num - 1)   |
| 関数呼び出し | UPPER(name), FORMAT\_TIME(time,'%Y-%m-%dT%H:%M:%S') |

---

## 4. フィールド一覧

| フィールド            | 説明                |
| ---------------- | ----------------- |
| message          | 投稿本文              |
| mail             | メールアドレス           |
| name             | 投稿者名              |
| title            | スレッドタイトル          |
| ip               | 投稿元 IP            |
| host             | 投稿元ホスト名           |
| ua               | User-Agent        |
| session\_id      | セッション ID          |
| time             | 現在時刻の UNIX エポック秒  |
| user\_info.<key> | ユーザー情報ハッシュ        |
| attr.<key>       | スレッド属性ハッシュ        |
| setting.<key>    | 掲示板設定ハッシュ（読み取り専用） |
| unique.<key>     | 独自拡張用ハッシュ         |

---

## 5. 演算子一覧

| 演算子                  | 意味                   | 値の例                 |        |
| -------------------- | -------------------- | ------------------- | ------ |
| HAS / NOT\_HAS       | 部分文字列（不）含有           | 'spam'              |        |
| MATCH                | 正規表現マッチ              | /curl               | wget/i |
| EQ / NEQ             | 等価 / 非等価             | 'guest'             |        |
| IN / NOT\_IN         | 配列内（不）含有             | \['a','b']          |        |
| IN\_CIDR             | CIDR 範囲内チェック         | '192.0.2.0/24'      |        |
| LT / GT / LE / GE    | 大小比較                 | 100, '2025-01-01'   |        |
| EXISTS / NOT\_EXISTS | フィールド有無チェック          | —                   |        |
| EMPTY / NOT\_EMPTY   | 空文字列チェック             | —                   |        |
| COUNT\_WITHIN(n)     | 一定期間内投稿数             | COUNT\_WITHIN(5min) |        |
| UNIQUE\_WITHIN(n)    | 一定期間内同一投稿検知          | UNIQUE\_WITHIN(1h)  |        |
| API\_CHECK           | 外部 Proxy 判定 API 呼び出し | —                   |        |
| DNSBL\_CHECK         | DNSBL 照会             | —                   |        |
| SET                  | ハッシュ書き込み             | —                   |        |

> n は s (秒), m (分), h (時), d (日)

---

## 6. 組み込み関数

| 関数                     | 説明                 | 引数                         |
| ---------------------- | ------------------ | -------------------------- |
| UPPER(str)             | 文字列を大文字化           | str                        |
| LOWER(str)             | 文字列を小文字化           | str                        |
| CONCAT(a,b,...)        | 複数文字列を連結           | 可変長                        |
| SUBSTR(str,off\[,len]) | 部分文字列取得            | str, off\[, len]           |
| REPLACE(str,pat,rep)   | 正規表現置換             | str, /…/flags, rep         |
| FORMAT\_TIME(ts,fmt)   | UNIX 時刻をフォーマット文字列化 | ts (数値), fmt (strftime 形式) |

---

## 7. アクション一覧

| アクション                                              | 説明                                |
| -------------------------------------------------- | --------------------------------- |
| BLOCK                                              | 書き込みを完全に禁止                        |
| ALLOW\_IP                                          | IP 表示後に書き込み許可                     |
| REPLACE                                            | 文字列置換 (message/mail/name/title)   |
| SCORE\_ADD / SCORE\_SUB                            | スコアを加算 / 減算                       |
| SCORE\_CLEAR                                       | スコアを 0 にリセット                      |
| SCORE\_GT <num>                                    | スコア超過で BLOCK 相当                   |
| SET <field>.<key>=<expr>                           | ハッシュ書き込み (user\_info/attr/unique) |
| USE <RuleName>                                     | 既存ルール再利用 (再帰深度 5 制限あり)            |
| DELETE \[scope=]\[period=]\[newer\_than=]\[limit=] | 投稿削除 (詳細次節)                       |

---

## 8. DELETE アクション詳細

```ebnf
<Rule>: <Condition> => DELETE [scope=<THREAD|BOARD>] [period=<n>[smhd]] [newer_than=<n>[smhd]|<YYYY-MM-DD>T<hh:MM:SS>] [limit=<num>]
```

* scope: THREAD (デフォルト) / BOARD
* period: 過去何単位前までを対象
* newer\_than: 指定単位以内 or 指定日時以降
* limit: 削除件数上限 (0=全件)
* 実行順序: newer\_than 指定時 DESC, 他 ASC

**例**

```
DelOldSpam: message HAS 'spam' => DELETE scope=THREAD period=7d limit=100
# 7日より古いスパム投稿をスレッド内で最大100件削除

DelRecent: user_info.count GT 10 => DELETE newer_than=1h limit=5
# 過去1時間以内に10回以上投稿したユーザーの最新5件を削除
```

---

## 9. メタ情報

* ; EXPIRE AT '<YYYY-MM-DD>T[HH\:MM\:SS](HH:MM:SS)'
* ; EXPIRE AFTER(<num>\<s|m|h|d>)
* ; NOTIFY\_ADMIN WITH code=<num>
* ; LOG\_IF true|false

複数指定可。

---

## 10. コメント記法

* 行コメント: # …, // …
* ブロックコメント: /\* … \*/

```
# サンプルルール
TestRule: WHITELIST ua MATCH /Mobile/i => ALLOW_IP ; LOG_IF true
```

---

## 11. 記述例


---

### 例1: キーワード「spam」を含む投稿を即時ブロック

```dsl
# 単純なスパム検知ルール
SpamCheck:
  BLACKLIST message HAS "spam"
  => BLOCK      ; ERROR 1001 ; LOG_IF true
```

* `message` に `"spam"` を含むとブロック
* 管理用エラーコード `1001` を返し、ログを出力

---

### 例2: 管理者 IP は常に許可（ホワイトリスト）

```dsl
# 特定 IP はホワイトリスト
AdminAllow:
  WHITELIST ip EQ "203.0.113.5"
  => ALLOW_IP
```

* `ip` が `"203.0.113.5"` の投稿は IP 表示付きで必ず許可

---

### 例3: NGワードを置換して投稿を受け入れ

```dsl
# NGワードを「**CENSORED**」に置換
CensorBadWords:
  BLACKLIST message MATCH /fuck|shit/i
  => REPLACE message /fuck|shit/i TO "**CENSORED**"
```

* 正規表現で `fuck` または `shit` を検出し、投稿本文中を一括置換

---

### 例4: 5分間で10回以上の投稿をブロック

```dsl
# 短時間での連投を制限
RateLimit:
  BLACKLIST COUNT_WITHIN(5min) GT 10
  => BLOCK ; ERROR 429
```

* 直近 5 分間で投稿数が 10 件を超えたユーザーをブロック（HTTP 429 相当）

---

### 例5: “http” を含むたびにスコア加算、累積 20 点超でブロック

```dsl
# リンクスパム防止
LinkSpam:
  BLACKLIST message HAS "http"
  => SCORE_ADD 5
     ; SCORE_GT 20 ; ERROR 1002
```

1. `message` に `"http"` を含むたびにスコア＋5
2. 累積スコアが 20 超でブロック

---

### 例6: user\_info.clicks をインクリメント

```dsl
# クリック回数をカウント
CountClicks:
  BLACKLIST message HAS "click"
  => SET user_info.clicks = user_info.clicks + 1
```

* `SET` の右辺に四則演算が使えるため、既存値に対して `+1`

---

### 例7: スレッド内の 7 日より古い投稿を最大 100 件削除

```dsl
# 古い投稿を定期クリーンアップ
CleanupOld:
  BLACKLIST session_id EXISTS
  => DELETE scope=THREAD period=7d limit=100
```

* `period=7d`（7 日より古い）、`scope=THREAD`、最大 100 件

---

### 例8: 掲示板全体の直近 1 時間以内の最新 10 件を削除

```dsl
# 最近の投稿をまとめて削除
PruneRecent:
  BLACKLIST session_id EXISTS
  => DELETE scope=BOARD newer_than=1h limit=10
```

* `newer_than=1h`（1 時間以内）、`scope=BOARD`、最新順に 10 件

---

### 例9: 投稿末尾にタイムスタンプを自動挿入

```dsl
# 投稿内容の末尾に現在時刻を追加
StampMessage:
  BLACKLIST message NOT_HAS "[TIMESTAMP]"
  => SET message = CONCAT(
       message,
       " [",
       FORMAT_TIME(time, "%Y-%m-%d %H:%M:%S"),
       "]"
     )
```

* `time` 組み込み変数を `FORMAT_TIME` でフォーマットして挿入
* 既に `"[TIMESTAMP]"` がない場合のみ適用

---

## 12. 運用上の注意

* 判定順: ファイル内登録順
* 深度制限: USE の再帰は最大 5 階層
* パフォーマンス: AST キャッシュで高速評価
* 拡張性: evaluate\_rhs / eval\_expr に新機能追加可
* テスト推奨: DELETE / 時刻演算は検証環境で事前確認

---