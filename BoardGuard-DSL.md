<html><head></head><body><h1>BoardGuard DSL</h1>
<hr>
<h2>1. 概要</h2>
<p>本DSL は、掲示板管理者が <strong>一行テキスト</strong> で複雑な投稿規制ルールを定義・運用できるよう設計された軽量言語です。</p>
<ul>
<li>
<p>非エンジニアでも扱いやすい直感的な文法</p>
</li>
<li>
<p>各ルールを「名前」「リスト種別」「条件式」「アクション」「エラーコード」「メタ情報」を一行で指定</p>
</li>
<li>
<p>高度機能（スコアリング、レート制限、外部API連携、フィールド設定、再利用）対応</p>
</li>
<li>
<p>行末コメント／ブロックコメントでメモを残せる</p>
</li>
</ul>
<hr>
<h2>2. 文法概要</h2>
<pre><code>&lt;ルール名&gt;: [&lt;リスト種別&gt;] &lt;条件式&gt; =&gt; &lt;アクション&gt; [; ERROR &lt;エラーコード&gt;] [; &lt;メタ機能&gt;] [; SET &lt;user_info キー&gt;=&lt;値&gt;] [# コメント]
</code></pre>
<ul>
<li>
<p><strong>&lt;ルール名&gt;</strong>: 英字または <code inline="">_</code> 開始、英数字＋<code inline="">_</code> の識別子</p>
</li>
<li>
<p><strong>&lt;リスト種別&gt;</strong>（省略可）: <code inline="">BLACKLIST</code> / <code inline="">WHITELIST</code>（省略時は <code inline="">BLACKLIST</code>）</p>
</li>
<li>
<p><strong>&lt;条件式&gt;</strong>: フィールド＋演算子＋値 を <code inline="">AND</code>/<code inline="">OR</code> で組み合わせ、<code inline="">()</code> でグループ化</p>
</li>
<li>
<p><strong>&lt;アクション&gt;</strong>: 後述のアクション一覧参照</p>
</li>
<li>
<p><strong>; ERROR</strong>: 管理用エラーコード（数値）</p>
</li>
<li>
<p><strong>; &lt;メタ機能&gt;</strong>: <code inline="">EXPIRE AT</code> / <code inline="">EXPIRE AFTER</code> / <code inline="">NOTIFY_ADMIN</code> / <code inline="">LOG_IF</code></p>
</li>
<li>
<p><strong>; SET</strong>: <code inline="">user_info</code> ハッシュへの設定</p>
</li>
<li>
<p><strong>#/</strong>* コメント: 行末 or 単独行 (<code inline="">#</code> または <code inline="">//</code>、<code inline="">/*...*/</code>)</p>
</li>
</ul>
<hr>
<h2>3. フィールド一覧</h2>

フィールド | 説明
-- | --
message | 投稿本文
mail | 投稿者メールアドレス
name | 投稿者名
title | スレッドタイトル
ip | 投稿元 IP アドレス
ua | User-Agent
session_id | セッションID
user_info.<キー> | 管理者任意のハッシュ情報（例: user_info.is_ban）
unique.<キー> | システム任意のハッシュ情報（例: unique.data_1）


<hr>
<h2>7. REPLACE 構文</h2>
<pre><code>=&gt; REPLACE [&lt;フィールド&gt;] /&lt;正規表現&gt;/ TO "&lt;置換文字列&gt;"
</code></pre>
<ul>
<li>
<p><code inline="">&lt;フィールド&gt;</code> を省略すると、条件式の最初の <code inline="">&lt;field&gt;</code> を使う</p>
</li>
<li>
<p><code inline="">TO ""</code> で削除と同等</p>
</li>
<li>
<p>例:</p>
<pre><code class="language-text">SpamFoo:
  BLACKLIST message MATCH /spam/
  =&gt; REPLACE /foo(\d+)/ TO "bar$1"
</code></pre>
<pre><code class="language-text">ChangeName:
  BLACKLIST name MATCH /bot/
  =&gt; REPLACE name /bot/ TO "robot"
</code></pre>
</li>
</ul>
<hr>
<h2>8. メタ情報・エラーコード・SET</h2>
<ul>
<li>
<p><code inline="">; ERROR &lt;数値&gt;</code>：管理用エラーコード</p>
</li>
<li>
<p><code inline="">; EXPIRE AT "YYYY-MM-DDTHH:MM:SS"</code> / <code inline="">EXPIRE AFTER(&lt;秒|min|h|d&gt;)</code></p>
</li>
<li>
<p><code inline="">; NOTIFY_ADMIN WITH code=&lt;数値&gt;</code></p>
</li>
<li>
<p><code inline="">; LOG_IF true|false</code></p>
</li>
<li>
<p><code inline="">; SET &lt;キー&gt;=&lt;値&gt;</code>（例: <code inline="">SET user_info.is_ban="1"</code>）</p>
</li>
</ul>
<hr>
<h2>9. 高度機能</h2>
<h3>9.1 レートリミット</h3>
<pre><code>session_id COUNT_WITHIN(5min) GT 10 =&gt; BLOCK ; ERROR 9001
</code></pre>
<h3>9.2 重複投稿検知</h3>
<pre><code>message UNIQUE_WITHIN(1h) EQ false =&gt; BLOCK ; ERROR 9002
</code></pre>
<h3>9.3 外部API連携</h3>
<pre><code>API_CHECK("https://…/check", message) EQ true =&gt; BLOCK ; ERROR 9301
</code></pre>
<hr>
<h2>10. コメント機能</h2>
<ul>
<li>
<p>行コメント: <code inline="">#</code> または <code inline="">//</code></p>
</li>
<li>
<p>ブロックコメント: <code inline="">/* … */</code></p>
</li>
</ul>
<hr>
<h2>11. 文法例（Regexp::Grammars）</h2>
<pre><code class="language-perl">my $grammar = qr{
  &lt;rule_file&gt;
    &lt;[comment]&gt;* &lt;[rule_line]&gt;* &lt;[comment]&gt;*
  &lt;rule_file&gt;

  &lt;comment&gt;
    (?:\# [^\n]*)
  | (?:\/\/ [^\n]*)
  | (?:\/\* .*? \*\/)
  &gt;xs

  &lt;rule_line&gt;
    &lt;name&gt; ':' &lt;ws&gt;
    &lt;list_type&gt;? &lt;ws&gt;
    &lt;cond: &lt;expr&gt; ( &lt;ws&gt; &lt;logic_op&gt; &lt;ws&gt; &lt;expr&gt; )* &gt; &lt;ws&gt;
    '=&gt;' &lt;ws&gt;
    &lt;action: BLOCK|ALLOW_IP|REPLACE|SCORE_ADD|SCORE_SUB|SCORE_CLEAR|SCORE_GT|SET|USE&gt;
    &lt;ws&gt;
    (?:
      &lt;replace_field: message|mail|name|title|ip|ua|session_id&gt; &lt;ws&gt;
      &lt;replace_pat: /(?:[^\/\\]|\\.)+/(?:[ismx]*)&gt; &lt;ws&gt;
      TO &lt;ws&gt; &lt;replace_to: /"(?:[^"\\]|\\.)*"/&gt;
    )? &lt;ws&gt;
    ( ';' &lt;ws&gt; ERROR &lt;ws&gt; &lt;error_code:\d+&gt; )? &lt;ws&gt;
    (&lt;meta&gt;
       ';' &lt;ws&gt; (?:EXPIRE\s+AT\s+".*?"|EXPIRE\s+AFTER\s*\(.*?\)|NOTIFY_ADMIN\s+WITH\s+code=\d+|LOG_IF\s+(?:true|false))
    &gt;)* &lt;ws&gt;
    ( &lt;comment&gt; )?
  &lt;rule_line&gt;

  &lt;name: /[A-Za-z_]\w*/&gt;
  &lt;list_type: /BLACKLIST|WHITELIST/&gt;
  &lt;expr: &lt;field&gt; &lt;ws&gt; &lt;op&gt; &lt;ws&gt; &lt;value&gt;&gt;
  &lt;field: message|mail|name|title|ip|ua|session_id|user_info\.[A-Za-z0-9_]+|unique\.[A-Za-z0-9_]+&gt;
  &lt;op: HAS|NOT_HAS|MATCH|EQ|NEQ|IN|NOT_IN|LT|GT|LE|GE|EXISTS|NOT_EXISTS|EMPTY|NOT_EMPTY|COUNT_WITHIN|UNIQUE_WITHIN|API_CHECK|SET&gt;
  &lt;value: /"(?:[^"\\]|\\.)*"/ | /\/(?:[^\/\\]|\\.)+\/[ismx]*/ | /\d+/ | /\S+/&gt;
  &lt;logic_op: AND|OR&gt;
  &lt;ws: \s*&gt;
}xs;
</code></pre>
<hr>
<h2>12. 実装／評価ポイント</h2>
<ol>
<li>
<p><strong>ASTキャッシュ</strong>：起動時または更新時に一括パース</p>
</li>
<li>
<p><strong>優先順序</strong>：登録順または管理画面で設定</p>
</li>
<li>
<p><strong>アクション実行</strong>：<code inline="">Check</code> 関数で評価・置換・スコア管理・制御フロー</p>
</li>
<li>
<p><strong>テスト機能</strong>：管理画面で擬似投稿 ⇒ 即時結果表示</p>
</li>
</ol>
<hr>
<h2>13. 運用上の注意</h2>
<ul>
<li>
<p>文法エラー時は登録拒否・画面フィードバック</p>
</li>
<li>
<p>重複ルール名の検出・禁止</p>
</li>
<li>
<p>千ルール規模でも高速評価可能</p>
</li>
<li>
<p><code inline="">LOG_IF</code>／<code inline="">NOTIFY_ADMIN</code> で重要事象を見逃さない</p>
</li>
</ul></body></html>