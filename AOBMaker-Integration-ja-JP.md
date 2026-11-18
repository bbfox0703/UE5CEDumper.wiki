🌐 [English](AOBMaker-Integration) · [繁體中文](AOBMaker-Integration-zh-TW) · **日本語**

# AOBMaker Integration

[AOBMaker](https://github.com/bbfox0703/AOBMaker-Release) は、Cheat Engine 用の **任意** の DLL プラグインで、一緒に使う AOBMaker アプリもあります。プラグインを読み込んでおくと、UE5CEDumper から Cheat Engine を直接操作できます。メモリビューアーや逆アセンブラーを指定のアドレスに移動したり、型付きのレコードをアドレスリストに追加したり、シンボルを登録したり、Structure Dissect に構造体を作成したり、開いているテーブルに Auto Assembler スクリプトや補助スクリプトを注入したりできるので、コピーと貼り付けの手間がなくなります。

AOBMaker は **あくまで機能拡張** です。UE5CEDumper の主要な機能は、AOBMaker がなくてもすべて動作します。AOBMaker がない場合、一部の機能は *クリップボードへのコピーに切り替わり*、それ以外の *AOBMaker 専用* の機能は無効になります。

> これらの接続は、ゲームとのメインの接続とは **別** のものです。UE5CEDumper は、ゲームに注入した DLL とは `\\.\pipe\UE5DumpBfx_<PID>`（ゲームごとに 1 本）で、AOBMaker プラグインとは `\\.\pipe\AOBMakerCEBridge` で、AOBMaker アプリとは `\\.\pipe\AOBMaker` で通信します。ツールバーの **Connect** はゲームの DLL との接続を指し、AOBMaker の状態表示（後述）はこの接続とは独立しています。

## AOBMaker の接続

1. AOBMaker を <https://github.com/bbfox0703/AOBMaker-Release> からダウンロードします。
2. （任意）DLL を Cheat Engine の `autorun/` フォルダーにコピーし、Cheat Engine を再起動します。
3. CE のプラグイン設定で、この DLL を CE プラグインとして追加します。
4. Cheat Engine をアタッチした状態でゲームを実行します。UE5CEDumper がブリッジを自動で検出します。
5. GObjects / GNames の **SYM** を使う場合だけ、AOBMaker アプリも起動します。UE5DumpUI と同じ権限レベルで実行してください。管理者として実行した AOBMaker アプリは、管理者として実行していない UE5DumpUI からの要求を拒否します。

**+CE** で追加するビットフィールドのレコードと、**SYM** の結果（Cheat Engine がシンボルを実際に有効にしたかどうか）には、AOBMaker v20260930 以降が必要です。それより古いプラグインでは、ビットフィールドの bool はバイト全体として追加され、SYM は結果を判定できないと表示します。どちらの場合も、ステータス行に理由が表示されます。

### ツールバーの状態表示

上部のツールバーには **AOBMaker** の後に 2 つの丸印と **⟳** ボタンが表示されます。

| 部分 | 表示する内容 |
|------|---------------|
| **DLL** ● | Cheat Engine 内の AOBMaker プラグインです。緑：接続済みで、HEX、ASM、+CE、SYM が Cheat Engine に送られます。灰色：接続できません。丸印にマウスポインターを合わせると、理由が表示されます。 |
| **UI** ●（ピンクのラベル） | AOBMaker アプリです。緑：実行中です。灰色：実行していません。これが必要なのは GObjects / GNames の **SYM** だけです。この丸印は 3 秒ごとに自動で確認し直し、そのときアプリには接続しません。 |
| **⟳** | 2 つの丸印をすぐに確認し直します。 |

移動用やレコード用のボタンも使うたびにプラグインを再検出するので、手動で更新する必要はありません。オフラインのときは、状態メッセージ（と **System** タブ）に *理由* が表示されます。たとえば *AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded* や、ほかのプログラムがプラグインの唯一の接続を使っている場合の *AOBMaker pipe busy* です（後者の場合は、Cheat Engine をもう 1 つ起動しても解決しません。そのプログラムを閉じてから **⟳** を押してください）。

Cheat Engine がほかのプロセスを開いている場合や、何も開いていない場合は、ツールバーの AOBMaker の状態表示の後に琥珀色の **⚠ CE is not on this game** が表示されます。ツールヒントには、両方のプロセスが表示されます。この状態で送ったレコードは、違うプロセスを指してしまいます。この確認は、ゲームへの接続時、**⟳** を押したとき、プラグインに再び接続できたとき、Cheat Engine が **+CE** のレコードを拒否したときに行います。Cheat Engine で正しいゲームを開いたら、**⟳** を押して警告を消してください。

### 機能ごとに必要なもの

| 必要なもの | 機能 |
|-------|----------|
| 不要（クリップボードを使います） | [代替手段がある機能](#代替手段がある機能) に挙げた機能 |
| AOBMaker の **Cheat Engine プラグイン** | それ以外の AOBMaker 機能すべて：**HEX**、**ASM**、**+CE**、**INV**、**Freeze**、GWorld / &GEngine の **SYM**、**⚙ Write site in CE**、**Push to CE Structure Dissect**、後述の Tools メニューの項目と Teleport からの送信 |
| プラグイン **と AOBMaker アプリ** | GObjects と GNames の **SYM**（GObjects をエクスポートしているゲームでの GObjects を除きます） |

AOBMaker アプリが必要なボタンは、見た目が違います。ピンクの枠線と、小さな **UI** タグが付いています。このタグは、ツールバーの **UI** の丸印が緑のときはピンクに、灰色のときは灰色になります。ほかの AOBMaker のボタンに必要なのは、プラグインだけです。

---

## 代替手段がある機能

次の機能は、AOBMaker が接続されているかどうかにかかわらず使えます。**接続時は Cheat Engine に直接送り、オフライン時はクリップボードにコピーします**。コピーした内容は、CE のメモリレコードとして貼り付けます（アドレスリストを右クリック → Paste）。いずれも Cheat Engine の **Auto Assembler（AA）** スクリプトを生成します。

| ページ | 機能 | AOBMaker あり | AOBMaker なし（代替手段） |
|------|---------|---------------|--------------------|
| [Live Walker](Live-Walker-ja-JP) | **Copy CE AA Script**（オブジェクト情報ヘッダーの **AA** ボタン） | 現在のオブジェクトのアドレスを登録する AA スクリプトを CE のテーブルに注入します | クリップボードにコピーします |
| [Live Walker](Live-Walker-ja-JP) | 関数の **AA(Baked)** | 値を埋め込んだ呼び出し用の AA スクリプトを CE に注入します | クリップボードにコピーします |
| [Instances](Instances-ja-JP) | **AA**（**Copy CE AA Script** 列） | インスタンスをシンボルとして登録する AA スクリプトを、チェックを外した状態で CE のアドレスリストに追加します。チェックを入れるとシンボルが登録されます | クリップボードにコピーします。Cheat Engine がスクリプトを受け付けなかった場合もコピーし、どちらになったかをステータス行に表示します |
| [Console](Console-ja-JP) | exec コマンドの **Copy AA Script (Baked)**（**AA(B)**）と、デバッグカメラの **Copy CE Script** | 単体で動く AA スクリプトを CE に注入します | クリップボードにコピーします |
| [Interesting Functions & Properties](Interesting-Funcs-and-Props-ja-JP) | 関数の **Copy AA Script (Baked)**（**AA(B)**）（Baked Invoke） | 呼び出し用の AA スクリプトを CE に注入します | クリップボードにコピーします。*AA Script export will fall back to clipboard* というバナーが表示されます |
| [Teleport](Teleport-ja-JP) | **Coordinate Library** カードの **Push to CE** | ライブラリ全体と、絞り込みのできる選択ウィンドウを、1 つのレコードとして CE に注入します | 貼り付け可能な CE のメモリレコードとしてクリップボードにコピーします |
| [Teleport](Teleport-ja-JP) | **God Mode** カードと **Keep Foreground** カードの **Add to CE**、**Global Pointers → Cheat Engine symbols** カードの **Get GWorld** / **Get GameEngine** | オン／オフを切り替えるレコードやシンボルのレコードを CE に追加します | 貼り付け可能な CE のメモリレコードとしてクリップボードにコピーします |
| Tools メニュー | **Add "Inject DLL" Record to Current CE Table** | `UE5Dumper.dll` を注入してパイプサーバーを起動するレコードを、開いているテーブルに追加します | 貼り付け用の CE の XML としてクリップボードにコピーします |

> **Tools → Install CE autorun Helper (every table, permanent)…** には、AOBMaker も単体の `.CT` も必要ありません。Cheat Engine の `autorun\` フォルダーにスクリプトを書き込み、すべてのテーブルで `ue5_inject()` を使えるようにします。

> Teleport タブの **Coordinate Library**、**Keep Foreground**、**See-through (occluders)**、**Standalone Trainer (no DLL)** の各カードは、試験的な機能を有効にしている間だけ表示されます（[System](System-ja-JP) を参照）。

---

## AOBMaker 専用の機能（代替手段なし）

次の機能には AOBMaker が **必要** です。「Cheat Engine の UI を操作する」ことは、クリップボードでは代わりができないためです。プラグインがない場合、ボタンは無効になります（または、操作しても *「AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded」* と表示されるだけです）。AOBMaker を使わない代わりの方法がある場合は、併記しています。

### 結果の行：Value Search、Instances、Snapshot、SPC Query

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| 行の **HEX** | その行のアドレスを Cheat Engine の 16 進表示に表示します | ボタンは無効になります。代わりに、その行のコピー用のボタンを使ってください |
| 行の **+CE** | そのアドレスを型付きのメモリレコードとして CE の **アドレスリスト** に追加します。その後、CE の「Find out what accesses this address」を使えます | ボタンは無効になります |

- [Value Search](Value-Search-ja-JP)：結果の各行と、グループスキャンの詳細にある値ごとの行にあります。自分自身のアドレスを持たないグループの行には、どちらのボタンも表示されません。
- [Instances](Instances-ja-JP)：インスタンスの各行と、コンテナーの一致の各行（検索したアドレスがコンテナーの中にある場合の、そのコンテナーの所有者）に **HEX** があります。フィールドの行には **HEX** と **+CE** があります。
- [Snapshot](Snapshot-ja-JP) と [SPC Query](SPC-Query-ja-JP)：コピー用のボタンと同じく、現在のゲームの実行中に取得したデータだけで使えます。Snapshot で配列の要素の行を送ろうとすると拒否されます。スナップショットには、その所有者のアドレスしか記録されていないためです。

**+CE**（ここでも Live Walker でも同じ）は、ビットフィールドの bool を、そのビットを指す Binary レコードとして追加します。文字列は、文字列のポインターをたどる String レコードとして追加し、長さには **⚙ Options** の **String Len:** を使います。列挙型と FName は数値として追加します。

### そのほかの HEX：Object Tree、Class Pivot、Related

| 機能 | AOBMaker で行うこと |
|---------|--------------------|
| **Show in CE hex view (AOBMaker)**（[Object Tree](Object-Tree-ja-JP) の右クリックメニュー） | そのオブジェクトを Cheat Engine の 16 進表示に表示します |
| **HEX**（[Class Pivot](Class-Pivot-ja-JP)、[Related](Related-ja-JP)） | その行のオブジェクトを Cheat Engine の 16 進表示に表示します |

### 関数：ASM と書き込み箇所

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| 関数の **ASM**（[Live Walker](Live-Walker-ja-JP) の Functions リスト、[Interesting Funcs](Interesting-Funcs-and-Props-ja-JP)、[Live Funcs](Live-Funcs-ja-JP)）、**Props** ダイアログと、フィールドやクラスを使う関数の一覧を表示するダイアログ（**Find Func** など）の **⚙ Disassemble in CE** | 関数のネイティブコードを CE の逆アセンブラーで開き、`<function> (code)` という名前のレコードとしてテーブルに追加します。このレコードは右クリックして操作できます。関数にネイティブコードのアドレスがない場合は、ステータス行にその旨が表示されます | ボタンは無効になります |
| [Call Trace](Call-Trace-ja-JP) の **Call stack** タブにあるフレームの **ASM** | その戻りアドレスを CE の逆アセンブラーで開きます。トレースを読み取ったゲームにまだ接続している間だけ使えます | ボタンは無効になります。**Copy** でアドレスをクリップボードにコピーできます |
| **Props** ダイアログの **⚙ Write site in CE** | 選択したフィールドの最初の書き込み箇所（ネイティブ関数の中で、そのフィールドに書き込む命令）を CE の逆アセンブラーで開きます。AOB やコードインジェクションの起点になる場所です | ボタンは無効になります。**Copy write sites** を使うと、AOBMaker がなくてもアドレスを 1 行に 1 つずつコピーできます |

[Interesting Funcs](Interesting-Funcs-and-Props-ja-JP) タブの **Props** ダイアログでは、ネイティブ関数について、各フィールドに書き込む命令を **Write sites** 列に表示します。表示するのは最初の 1 つと、そのほかにいくつあるかです。セルのツールヒントにはすべてのアドレスが表示され、*このオブジェクトを通して* 書き込むものかどうかも示されます。*別のポインターを通して* と表示された箇所は、このオブジェクトのフィールドに書き込むとは限りません。

### [Live Walker](Live-Walker-ja-JP)

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| **HEX**（フィールド、ポインターの参照先、現在のオブジェクト、**Outer** にあるもの） | Cheat Engine の **Memory Viewer** の 16 進表示を、そのアドレスに移動します。Cheat Engine がどこに移動したか、または移動しなかった理由がステータス行に表示されます | ボタンは無効になります |
| **+CE**（フィールドやポインターの参照先にあるもの）と **+CE Field (flat)**（複数選択しての一括追加） | そのアドレスを、型付きのメモリレコードとして CE の **アドレスリスト** に 1 クリックで追加します | ボタンは無効になります（代わりに **Copy CE XML** / **Copy CE Field** を使うと、同じ内容をクリップボードにコピーできます） |
| 関数の **INV** | 単体で動く呼び出し用スクリプト（パラメーターを入力する CE のフォーム付き）を CE に送ります | ボタンは無効になります。クリップボードへの代替手段がある **AA(Baked)** を使ってください |
| **Export CSX → Push to CE Structure Dissect** | 現在のオブジェクトの構造体を、入れ子の構造体、ビットフィールド、文字列も含めて、Cheat Engine の Structure Dissect に直接作成します。**UE5CEDumper (DLL)** の下に **UE5CEDumper: Structure `<name>`** というレコードを追加し、このレコードにチェックを入れると構造体を作り直します。同じ構造体をもう一度送ると、前の構造体を置き換えます。Cheat Engine 7.7 より前のバージョンでは、ビットフィールドの bool はバイト全体として表示されます | メニュー項目は無効になります。**CSX — CE 7.7+ (Binary bitfields)** または **CSX — Pre-CE 7.7 (Byte)** で `.CSX` ファイルに保存し、CE でインポートしてください |

### System タブ

**System** タブ（グローバルポインター）では、エンジンのグローバル変数を表示し、CE の該当箇所に直接移動できます。**HEX** や **ASM** を押すと、Cheat Engine の表示がどこに移動したか、または移動しなかった理由が、タブの上部に表示されます。

| 機能 | AOBMaker で行うこと |
|---------|--------------------|
| **HEX**（GObjects / GNames / GWorld / FSparseDelegateStorage / &GEngine） | Memory Viewer を、そのグローバル変数のアドレスに移動します |
| **ASM**（上の 5 つそれぞれの **AOB:** の行） | **逆アセンブラー** を、そのグローバル変数を参照している、AOB スキャンでヒットした命令に移動します |
| **SYM**（GWorld、&GEngine） | GWorld（`gworld_addr`）または &GEngine のスロット（`gengine_addr`）を、AOB スキャンで解決する CE シンボルとして登録する AA スクリプトを生成します。レコードを有効にするたびにスキャンし直すので、ゲームを再起動しても使えます |
| **SYM**（GObjects、GNames）：**AOBMaker アプリも必要** | 同じ方法で GObjects（`gobjects_addr`）または GNames（`gnames_addr`）を登録します。AOB は AOBMaker アプリが作成します。シンボルが DLL の見つけたアドレスに一致する場合だけ送ります。一致しない場合は、*Not pushed* と理由がタブに表示されます |

続いて **SYM** は、Cheat Engine がシンボルを実際に有効にしたかどうかを表示します。有効にならなかった場合は、Cheat Engine が示した理由を赤字で表示します。プラグインからの応答が時間内に返らなかった場合も、スクリプトは追加されているかもしれません。もう一度 **SYM** を押す前に、Cheat Engine のアドレスリストを確認してください。

**グローバル変数をエクスポートしているゲーム**（*Satisfactory* などのモジュール構成のビルド）には、スキャンする AOB がありません。こうしたゲームでは、GWorld、&GEngine、GObjects の **SYM** は、ゲームのエクスポートからシンボルを登録します。Cheat Engine はレコードを有効にするときにエクスポートを名前で解決するので、ゲームの再起動やパッチの適用の後も使えます。このとき GObjects の **SYM** には AOBMaker アプリは不要です（ボタンにピンクの印は付きません）。この機能には、UI と同じビルドの DLL が必要です。System タブに **⚠ DLL outdated — redeploy from Proxy Deploy tab (game must be closed)** と表示されている場合は、先に配置し直してください。

### [Properties](Properties-ja-JP)

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| **Freeze** | そのクラスの **生存中のすべてのインスタンス** でプロパティの値を固定する AA スクリプトを作り、開いている CE テーブルに注入します | ボタンは **無効** になります。ツールヒントに、プラグインのインストール方法が表示されます |

**Freeze** はツールバーの状態に連動します。**⟳** やいずれかのパネルがプラグインを見つけると、すぐに押せるようになります。

### Tools メニュー

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| **Inject Helper into Current CE Table** | 現在開いている `.CT` に `ue5_invoke_helper.lua` を埋め込み、Baked Invoke のスクリプトを実行できるようにします | **Export CE Helper Lua File...** で補助スクリプトをディスクに保存し、手動で CE に追加します |
| **Inject Freeze Helper into Current CE Table** | 開いている `.CT` に `ue5_freeze_helper.lua` を埋め込み、Freeze のレコードが動作するようにします | **Export Freeze Helper Lua File...** で保存し、手動で追加します |
| **Add Auto Structure Dissect to Current CE Table** | 開いている `.CT` に `ue5_dissect.lua` を埋め込み、チェックを外した状態のレコード **UE5CEDumper: Auto Structure Dissect (UObjects)** を追加します。このレコードにチェックが入っている間、Cheat Engine の Structure Dissect は、どの UObject のアドレスについても UE のリフレクション情報から自動で内容を埋めます。ゲームに `UE5Dumper.dll` が読み込まれている必要があります | `ue5_dissect.lua`（`UE5CEDumper.CT` と一緒に配布されています）を自分で CE に読み込み、その `enableAutoCallback()` を呼び出します |

> ⚠ **Cheat Engine 7.7** には、独自の Unreal Engine 用の構造体解析機能があります。Auto Structure Dissect にチェックが入っている間、Cheat Engine の *Unreal Engine → Use when dissecting structures* はオフになり、本ツールのレコードのチェックを外すと元に戻ります。その間にこの項目をもう一度オンにしないでください。両方がオンのときの結果は定まりません。Cheat Engine 7.6 以前にはこのメニューがないので、影響はありません。

Cheat Engine がこのレコードのチェックを外した場合（たとえば、ゲームの再起動時に Cheat Engine にエントリを無効にさせた場合）や、レコードを削除した場合は、Auto Structure Dissect はオフになり、Cheat Engine 自身の構造体解析機能が戻ります。DLL を読み込んだ状態でゲームが再び動き始めたら、もう一度チェックを入れてください。

### Teleport タブ

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| **Add action records to CE** | テレポート用の 17 個のレコード（Save 1-3、Recall 1-3、Recall last、BugIt、BugItGo、Cursor、Get POV、Get current coords、TP facing direction、TP to coordinates、Cursor ON、Cursor OFF、Clear all）、移動用の 4 個のオン／オフ切り替え（Move Speed、Gravity、Super Jump、Gravity Direction）、時間用の 2 個のオン／オフ切り替え（World、Player）、さらに試験的な機能が有効なときは Fly 用の 4 個のオン／オフ切り替えを、CE のアドレスリストに直接送ります | 代わりに **Save .CT…** を使うと、同じレコードを `.CT` ファイルに書き出せます。そのファイルを CE で開いてください |
| **See-through (occluders)** カードの **Add to CE** | DLL を通じて See-through を操作する、オン／オフ切り替え用のレコード（チェックでオン、チェックを外すとオフ）を送ります | ボタンは無効になります |
| **Coordinate Library** カードの **Push to CE (no DLL)** | メモリに直接書き込んでテレポートする選択ウィンドウを送ります。DLL を注入しておく必要はありません | **ボタンは無効になります**。クリップボードへの代替手段は意図的に用意していません。このスクリプトは **Standalone Trainer** の Setup レコードで定義される補助関数を呼び出しますが、その補助関数を届けられるのは AOBMaker による送信だけです。貼り付けたコピーでは決して動作しません。代わりに **Push to CE**（DLL を使う版）を使ってください |
| **Standalone Trainer (no DLL)** カードの **Export to CE (this game/version)**（*試験的な機能*） | 値を埋め込んだ、DLL を使わないトレーナーのレコード（Setup と、Move Speed / Gravity / Super Jump / God Mode / 座標へのテレポート）を送ります。すべてのレコードはチェックを外した状態で届きます。先に **UE5 Trainer: Setup (tick this first)** にチェックを入れ、その後で使いたい機能にチェックを入れてください | ボタンは無効になります。理由は同じで、これらのレコードはひとまとまりで届く必要があるためです |

---

## UE5CEDumper を更新した後

Cheat Engine のテーブルにすでにあるレコードやスクリプトは、作成したときの内容のままです。UE5CEDumper を更新しても変わりません。使っているテーブルを新しいバージョンにするには、次のようにします。

1. **Auto Structure Dissect**：古い **UE5CEDumper: Auto Structure Dissect (UObjects)** レコードのチェックを外して削除し、**Tools → Add Auto Structure Dissect to Current CE Table** をもう一度実行してから、新しいレコードにチェックを入れます。
2. **呼び出し用の補助スクリプト**：**Tools → Inject Helper into Current CE Table** をもう一度実行します。テーブル内の古いものが置き換わります。
3. **オン／オフ切り替えと操作用のレコード**（Debug Camera、Fly、God Mode、Keep Foreground、See-through、移動、時間、トレーナーの座標へのテレポート）：古いレコードを削除し、もう一度送るかコピーします。

プロキシ DLL を使っている場合は、[Proxy Deploy](Proxy-Deploy-ja-JP) タブで配置し直し、ゲーム内の DLL を UI と同じバージョンにしてください。

---

## 仕組み（概要）

ブリッジは、先頭に長さを付けた JSON メッセージをプラグインに送ります。送るメッセージは、`NavigateHexView`（HEX）、`NavigateDisassembler`（ASM）、`CreateMemoryRecord` と `CreateRecordTree`（+CE と、ASM が追加するレコード）、`CreateAAScript`（AA、Freeze、Teleport、Structure Dissect などのレコード）、`CreateSymbolScript`（SYM）、Tools メニューの Lua ファイルで使う `InjectTableFile`、「CE is not on this game」の確認に使う `GetAttachedProcess` です。GObjects / GNames の **SYM** では、AOBMaker アプリにも AOB を要求します（`GenerateAob`）。ブリッジはリクエストのたびに接続し直し、使うときに接続できるかを確認し直します。そのため、Cheat Engine を閉じたり開き直したりしても問題なく動作します。ツールバーの丸印は、次にボタンを押したときか、**⟳** をクリックしたときに更新されます。

---

## 関連ページ

- [Live Walker](Live-Walker-ja-JP) — **AA** / **HEX** / **+CE** / **INV** / **ASM** / **AA(Baked)** ボタンと **Push to CE Structure Dissect**
- [Value Search](Value-Search-ja-JP)、[Instances](Instances-ja-JP)、[Snapshot](Snapshot-ja-JP)、[SPC Query](SPC-Query-ja-JP) — 結果の行の **HEX** / **+CE**
- [Properties](Properties-ja-JP) — **Freeze** ボタン
- [Console](Console-ja-JP) — Baked Invoke の **AA(B)** とデバッグカメラ
- [Interesting Functions & Properties](Interesting-Funcs-and-Props-ja-JP) — Baked Invoke の **AA(B)**、**ASM**、**Props** ダイアログの書き込み箇所
- [Live Funcs](Live-Funcs-ja-JP) と [Call Trace](Call-Trace-ja-JP) — 関数とフレームの **ASM**
- [Teleport](Teleport-ja-JP) — **Add action records to CE**、各カードの **Add to CE**、**Coordinate Library** からの送信
- [System](System-ja-JP) — **HEX / ASM / SYM** ボタン
- [Quick Start](Quick-Start-ja-JP)
