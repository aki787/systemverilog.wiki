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