<html><head></head><body><p>SystemVerilogでは、<strong>テストベンチや検証環境でランダム化を活用するための強力なAPIや構文が多数用意されています</strong>。以下に、ランダム化に関連する代表的なAPI・構文・キーワードを一覧で紹介します。</p>
<hr>
<h2>🎲 SystemVerilogのランダム化API・構文一覧</h2>

種類 | 名前 | 説明
-- | -- | --
キーワード | rand | ランダム化可能な変数を宣言（制約あり）
キーワード | randc | サイクルランダム（全値を一巡する）
メソッド | .randomize() | オブジェクトや変数をランダム化する
メソッド | .randomize() with { ... } | 制約付きランダム化
クラス | std::randomize() | スタティックなランダム化（非オブジェクト）
クラス | std::randomize() with { ... } | 制約付きスタティックランダム化
クラス | std::random | ランダム値生成クラス（next() など）
クラス | bitstream_cast<>() | ランダムビット列を型変換
クラス | constraint | クラス内で制約条件を定義
クラス | solve before | 制約の解決順序を指定
クラス | foreach | 配列の制約に使うループ構文
クラス | inside | 値が集合に含まれる制約
クラス | dist | 値の分布を指定（重み付き）
クラス | unique | 値が重複しないよう制約
クラス | soft | ソフト制約（他の制約で上書き可能）
クラス | pre_randomize() / post_randomize() | ランダム化前後の処理を記述するフック関数


<hr>
<h2>🔧 使用例（簡単なランダム化）</h2>
<pre><code class="language-systemverilog">class Packet;
  rand bit [7:0] addr;
  rand bit [15:0] data;

  constraint addr_range { addr inside {[8'h10:8'h1F]}; }

  function void print();
    $display("addr = %h, data = %h", addr, data);
  endfunction
endclass

Packet p;
initial begin
  p = new();
  if (p.randomize())
    p.print();
end
</code></pre>
<hr>
<h2>✅ 補足</h2>
<ul>
<li><code>rand</code> はクラス内でのみ使用可能</li>
<li><code>randc</code> は一巡するまで同じ値を出さない（テスト網羅性向上）</li>
<li><code>std::randomize()</code> はクラス外でも使える（関数内など）</li>
<li>制約は SAT ソルバで解決されるため、<strong>複雑な条件も記述可能</strong></li>
</ul>
<hr>
<p>さらに、<strong>ランダム化されたトランザクション生成（UVMとの連携）</strong>や、<strong>分布制御の実例</strong>なども紹介できます。どの方向に掘り下げましょう？</p>
</body></html>


<html><head></head><body><p><code>randcase</code> は SystemVerilog の制御構文のひとつで、<strong>ランダムな分岐処理を記述するための構文</strong>です。<code>case</code> 文に似ていますが、<strong>各分岐に「重み（確率）」を指定してランダムに選択される</strong>のが特徴です。</p>
<hr>
<h2>🎲 <code>randcase</code> の基本構文</h2>
<pre><code class="language-systemverilog">randcase
  weight1: statement1;
  weight2: statement2;
  ...
endcase
</code></pre>
<ul>
<li>各 <code>weight</code> は整数値で、<strong>その分岐が選ばれる確率の重み</strong>を表します</li>
<li><code>randcase</code> は <strong>1つの分岐だけをランダムに選択して実行</strong>します</li>
</ul>
<hr>
<h2>🔧 使用例</h2>
<pre><code class="language-systemverilog">initial begin
  randcase
    1: $display("選択肢A");
    2: $display("選択肢B");
    7: $display("選択肢C");
  endcase
end
</code></pre>
<p>この場合の選択確率は：</p>
<ul>
<li>A：10%（1/10）</li>
<li>B：20%（2/10）</li>
<li>C：70%（7/10）</li>
</ul>
<hr>
<h2>🧪 実用例：ランダムな命令生成</h2>
<pre><code class="language-systemverilog">task generate_random_instr();
  randcase
    3: instr = ADD;
    2: instr = SUB;
    1: instr = NOP;
  endcase
endtask
</code></pre>
<p>→ <code>ADD</code> が最も選ばれやすく、<code>NOP</code> は最も少ない確率で選ばれます。</p>
<hr>
<h2>✅ 注意点</h2>
<ul>
<li><code>randcase</code> は <strong>1回の評価で1つの分岐だけを実行</strong>します</li>
<li><code>weight</code> に <code>0</code> を指定すると、その分岐は選ばれません</li>
<li><code>randcase</code> は <strong>制約ソルバとは無関係</strong>で、純粋な重み付きランダム分岐です</li>
</ul>
<hr>
<h2>🧠 まとめ</h2>

特徴 | 内容
-- | --
構文 | randcase weight: statement; endcase
目的 | 重み付きランダム分岐
使用場面 | 命令生成、テストパターン選択、状態遷移など
類似構文 | case（条件分岐）、if（論理分岐）


<hr>
<p>さらに、<code>randcase</code> を使った状態遷移モデルや、UVMシーケンス内での応用例も紹介できます。どんな場面で使いたいか教えていただければ、具体的なコードでお見せできますよ！</p>
</body></html>