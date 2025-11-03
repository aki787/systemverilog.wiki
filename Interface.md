<html><head></head><body><p>UVM インターフェース</p>[/+][-]<html><head></head><body><p> もちろんです！<strong>UVM の仮想インターフェース（仮想インターフェース）</strong> は、<strong>テストベンチ（クラスベース）と DUT（デザイン）との接続を可能にする仕組み</strong>です。Verilog/SystemVerilog の <code>interface</code> を UVM クラス内で使うために、<code>virtual Interface</code> を使います。[/-]
<時間>
<h2>🧠なぜ仮想インターフェイスが必要ですか?</h2>
<ul>
<li>UVMはクラスベースで動作するが、DUTはモジュールベース</li>
<li>クラスから直接ポートにアクセスできないため、<strong>インターフェースを仮想的に参照する手段</strong>が必要</li>
<li><code>仮想インターフェイス</code> により、<strong>DUT の信号にアクセス可能</strong></li>
</ul>
<時間>
<h2>🧩基本的な構成と書く</h2>
<h3>1. <strong>インターフェースの定義</strong></h3>
<pre><code class="language-systemverilog">インターフェース my_if(入力ロジック clk);
ロジック rst;
ロジック[7:0]データ;
論理は有効です。
ロジック準備完了。
エンドインターフェース
</code></pre>
<時間>
<h3>2. <strong>DUT でインターフェイスを使用する</strong></h3>
<pre><code class="language-systemverilog">モジュールdut(入力ロジックclk、my_if intf);
// DUT内部でintf.data、intf.validなどを使用
エンドモジュール
</code></pre>
<時間>
<h3>3. <strong>テストベンチで仮想インターフェイスを宣言</strong></h3>
<pre><code class="language-systemverilog">クラス my_driver は uvm_driver #(my_transaction); を拡張します。
`uvm_component_utils(my_driver)
仮想 my_if vif; // 仮想インターフェースの宣言
関数 void build_phase(uvm_phase フェーズ);
super.build_phase(フェーズ);
if (!uvm_config_db#(virtual my_if)::get(this, "", "vif", vif)) 開始
`uvm_fatal("NOVIF", "仮想インターフェースが設定されていません")
終わり
終了関数
タスク run_phase(uvm_phase フェーズ);
// vif.valid, vif.data などで信号操作
タスク終了
エンドクラス
</code></pre>
<時間>
<h3>4. <strong>トップモジュールでインターフェースを生成し、config_db にセット</strong></h3>
<pre><code class="language-systemverilog">モジュールトップ;
ロジッククロック;
my_if intf(clk);
// DUTインスタンス
dut u_dut(.clk(clk), .intf(intf));
// テストベンチ起動
初期の始まり
uvm_config_db#(仮想 my_if)::set(null、"*"、"vif"、intf);
実行テスト();
終わり
エンドモジュール
</code></pre>
<時間>
<h2>✅ まとめ</h2>
ステップ | 内容
-- | --
① |インターフェースを定義
② | DUTにインターフェースを接続
③ | UVMクラスで仮想インターフェースを宣言
④ | uvm_config_dbを使って接続する
<時間>
<h2>🧪よくあるミスと対策</h2>
<ul>
<li><strong><code>uvm_config_db::set()</code> を忘れる</strong> → <code>get()</code> に失敗して <code>vif</code> が <code>null</code> になる</li>
<li><strong>型不一致</strong> → <code>virtual my_if</code> と <code>my_if</code> の違いに注意</li>
<li><strong>セキュリティ指定ミス</strong> → <code>uvm_config_db::get()</code> のパスが間違っていると取得できない</li>
</ul>
<時間>
<p>必要であれば、<code>仮想インターフェイス</code>を使ってみたや監視の具体的な実装例も紹介できますよ！どの部分を深掘りしましょうか？</p>
</body></html>
[コンテンツにスキップ](https://github.com/aki787/systemverilog/issues/1#start-of-content)
ナビゲーションメニュー
[aki787](https://github.com/aki787)
[systemverilog](https://github.com/aki787/systemverilog)

/検索するには入力してください
[コード](https://github.com/aki787/systemverilog)
問題
1
[プルリクエスト](https://github.com/aki787/systemverilog/pulls)
[アクション](https://github.com/aki787/systemverilog/actions)
[プロジェクト](https://github.com/aki787/systemverilog/projects)
[ウィキ](https://github.com/aki787/systemverilog/wiki)
[安全](https://github.com/aki787/systemverilog/security)
[洞察](https://github.com/aki787/systemverilog/pulse)
[設定](https://github.com/aki787/systemverilog/settings)
UVM ＃1
開ける
@[aki787](https://github.com/aki787)
説明
aki787
開いた[一昨日](https://github.com/aki787/systemverilog/issues/1#issue-3577183152)· [aki787](https://github.com/aki787)によって編集されました
所有者
UVMインターフェース

🧠なぜ仮想インターフェイスが必要ですか?
UVMはクラスベースで動作するが、DUTはモジュールベース
クラスから直接ポートにアクセスできないため、インターフェースを仮想的に参照する手段が必要
virtual interfaceこれにより、DUTの信号にアクセス可能
🧩基本的な構成と書き込み