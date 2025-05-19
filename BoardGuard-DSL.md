
# 電子掲示板投稿規制用DSL “BoardGuard” 仕様書

---

## 1. 概要

**BoardGuard DSL** は、電子掲示板の投稿規制ルールを「一行テキスト」で定義・運用できるドメイン特化言語です。

- 非エンジニア管理者向けにシンプル設計  
- `<名前>: [<リスト種別>] <条件式> => <アクション> [オプション…]` 形式  
- 書き込み禁止／IP 表示許可／文章置換／スコアリング／外部連携…多彩な機能  
- `user_info`／`attr`／`setting` ハッシュの参照・設定が可能  
- コメント記法（`#`／`//`／`/*…*/`）対応  

---

## 2. 文法概要

```

<ルール名>: \[<リスト種別>] <条件式>
=> <アクション>
[ REPLACE 用置換指定 ]
[ ; ERROR <エラーコード> ]
[ ; メタ情報… ]
[ ; SET <フィールド>.<キー>=<値>… ]
[ # コメント ]

```

- `<ルール名>`：英数字＋アンダーバー  
- `<リスト種別>`（省略可）  
  - `BLACKLIST`（デフォルト）  
  - `WHITELIST`  
- `<条件式>`：`<フィールド> <演算子> <値>` を `AND`/`OR` で組合せ  
- `<アクション>`：後述の標準アクション  
- `REPLACE` 用置換指定：  
```

\<message|mail|name|title> /…/ TO "<置換文字列>"

````
- `; ERROR <数値>`：エラーコード  
- `; メタ情報`：`EXPIRE AT`/`EXPIRE AFTER`/`NOTIFY_ADMIN`/`LOG_IF`  
- `; SET <フィールド>.<キー>=<値>`：`user_info`/`unique`/`attr` への書込  
- コメント：`# …`／`// …`／`/* … */`

---

## 3. フィールド一覧

| フィールド                | 説明                                 |
| ------------------------- | ------------------------------------ |
| `message`                 | 投稿本文                             |
| `mail`                    | メールアドレス                     |
| `name`                    | 投稿者名                             |
| `title`                   | スレッドタイトル                     |
| `ip`                      | 投稿元 IP                            |
| `host`                    | 投稿元ホスト名                       |
| `ua`                      | User-Agent                          |
| `session_id`              | セッション ID                       |
| `time`                    | 現在 UNIX タイムスタンプ（秒）       |
| `user_info.<キー>`        | ユーザー情報ハッシュ                 |
| `attr.<キー>`             | スレッド属性ハッシュ                 |
| `setting.<キー>`          | 掲示板設定ハッシュ（読み取り専用）   |
| `unique.<キー>`           | 独自拡張用ハッシュ                   |

---

## 4. 演算子一覧

| 演算子                   | 意味                                                     | 値の例               |
| ------------------------ | -------------------------------------------------------- | -------------------- |
| `HAS` / `NOT_HAS`        | 部分文字列の有無                                         | `"spam"`             |
| `MATCH`                  | 正規表現マッチ                                           | `/bot/i`             |
| `EQ` / `NEQ`             | 等価 / 非等価                                            | `"guest"`            |
| `IN` / `NOT_IN`          | リスト内含有 / 非含有                                    | `["a","b","c"]`      |
| `IN_CIDR`                | CIDR 範囲判定                                            | `"192.0.2.0/24"`     |
| `LT` / `GT` / `LE` / `GE`| 数値／文字列比較                                         | `100`, `"2025-01-01"`|
| `EXISTS` / `NOT_EXISTS`  | フィールド存在チェック                                   | —                    |
| `EMPTY` / `NOT_EMPTY`    | 空文字列チェック                                         | —                    |
| `COUNT_WITHIN(<期間>)`   | 一定期間内投稿数カウント                                 | `(5min)`             |
| `UNIQUE_WITHIN(<期間>)`  | 一定期間内同一投稿検知                                   | `(1h)`               |
| `API_CHECK`              | 外部 Proxy 判定 API 呼び出し                             | —                    |
| `DNSBL_CHECK`            | DNSBL 照会                                               | —                    |
| `SET`                    | `user_info`/`attr` 書込用                                 | —                    |

---

## 5. アクション一覧

| アクション            | 説明                                                       |
| --------------------- | ---------------------------------------------------------- |
| `BLOCK`               | 書き込み禁止                                               |
| `ALLOW_IP`            | IP 表示の上で許可                                         |
| `REPLACE`             | `message`/`mail`/`name`/`title` の置換                    |
| `SCORE_ADD` / `SCORE_SUB` | スコア加減算                                           |
| `SCORE_CLEAR`         | スコアリセット                                             |
| `SCORE_GT`            | スコア閾値超過時に BLOCK 相当                             |
| `SET`                 | `user_info`/`unique`/`attr` のキー書込                   |
| `USE <ルール名>`      | 既存ルール再利用（再帰・深度制限あり）                    |
| `DELETE`              | 投稿削除（スレッド／全体、期間、個数、順序指定可）       |

---

## 6. メタ情報

- `; EXPIRE AT "<YYYY-MM-DD>T<HH:MM:SS>"`
- `; EXPIRE AFTER(<数値><sec|min|h|d>)`
- `; NOTIFY_ADMIN WITH code=<数値>`
- `; LOG_IF true|false`

※ 複数指定可

---

## 7. 組み込み関数

条件式・SET 右辺・REPLACE 置換対象などで以下の関数が利用可：

- `UPPER(str)` / `LOWER(str)`
- `CONCAT(a,b,…)`
- `SUBSTR(str, offset[, length])`
- `REPLACE(str, /pattern/, repl)`
- `FORMAT_TIME(<UNIX秒>, "<strftime形式>")`

---

## 8. サンプル

```text
# スパム検知ルール
SpamCheck: BLACKLIST message HAS "spam" AND time GT FORMAT_TIME(time, "2025-05-01T00:00:00")
=> BLOCK ; ERROR 1001 ; LOG_IF true

UserCountHigh: BLACKLIST user_info.count GT 10
=> SCORE_ADD ; SET user_info.alert="HighLoad"

OldPosts: DELETE scope=THREAD period=7d limit=5
=> USE CleanupRule
````

---

## 9. 運用上の注意

* **優先度**：登録順
* **深度制限**：`USE` は `MAX_DEPTH=5` で停止
* **パフォーマンス**：AST キャッシュによる高速評価
* **拡張性**：`eval_expr`/`evaluate_rhs` へ新演算子・関数追加可

---

