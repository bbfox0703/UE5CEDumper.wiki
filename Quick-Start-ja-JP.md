🌐 [English](Quick-Start) · [繁體中文](Quick-Start-zh-TW) · **日本語**

# Quick Start: Install & Run

UE5CEDumper をゲームに読み込ませ、ライブデータを UI に送る方法は 3 つあります。

- **方法 A — プロキシ DLL**（推奨。Cheat Engine は不要）
- **方法 B — Cheat Engine による DLL インジェクション**（プロキシを読み込めないゲーム向け）
- **方法 C — 実行中のゲームに注入**（Cheat Engine も再起動も不要。ただしゲームを起動するたびにやり直し）

使う方法は **1 つ** に絞ってください。2 つを同時に使ってはいけません（[方法を併用しない](#方法を併用しない) を参照）。

---

## 0. ファイルの入手

**オプション 1 — リリースをダウンロードする（最も簡単）：**
**[Releases](https://github.com/bbfox0703/UE5CEDumper/releases)** から最新の `UE5CEDumper-vNNNN-win-x64.zip` をダウンロードし、任意の場所に展開します。

**オプション 2 — ソースからビルドする：**
```bat
bootstrap.cmd
build.cmd publish clean
```
`bootstrap.cmd` は、このマシンにあるツールと足りないツールを一覧表示します。指示しない限り、何もインストールしません（各項目の説明は [docs/toolchain.md](https://github.com/bbfox0703/UE5CEDumper/blob/main/docs/toolchain.md) にあります）。続いて `build.cmd publish clean` でリリース用のバイナリをビルドします。出力先は `dist\` です。*ビルドには Visual Studio 2026 / MSVC 19.50 が必要です。ビルドとテストにはこのバージョンを使っており、それより古いバージョンはテストしていません。ほかに CMake 3.25 以降、Ninja、.NET SDK 10 も必要です。*

どちらの方法でも、次のファイルが揃います。

| ファイル | 使う方法 | 役割 |
|------|:--------:|---------|
| `UE5DumpUI.exe` | すべて | 接続に使う GUI です。補助の `.dll` は同じフォルダーに置いたままにしてください。 |
| `proxy\version.dll`、`proxy\dxgi.dll`、`proxy\winmm.dll`、`proxy\dinput8.dll` | **A** | 4 種類のプロキシです。このうち **1 つ** をゲームフォルダーにコピーします。 |
| `UE5CEDumper.CT` | **B** | DLL を注入してパイプサーバーを起動する Cheat Engine テーブルです。 |
| `UE5Dumper.dll` | **B**、**C** | ゲームに注入する DLL 本体です。 |
| `inject-ue.ps1` | **C** | コマンドライン用のインジェクターです（省略可。UI だけでも注入できます）。 |
| `ue5_dissect.lua`、その他の `.dll` | 補助 | 実行時や CE 用の補助ファイルです。置き場所は変えないでください。 |

**動作要件：** Windows 10/11 x64（Linux の場合は [Linux の Proton で使う](#linux-の-proton-で使う) を参照）・実行中の **UE4 / UE5 x64** ゲーム・**Cheat Engine 7.6 以降**（方法 B の場合のみ）。

---

## 方法 A — プロキシ DLL（推奨）

Cheat Engine は不要です。ゲームの起動時に、Windows が本ツールの DLL を自動で読み込みます（サイドロード）。

1. **プロキシ DLL を 1 つ置きます**。`proxy\` から 1 ファイルだけを、ゲームの **実行ファイルがあるフォルダー**（ゲームの `.exe` と同じ場所）にコピーします。**まず `version.dll` を試してください**。
2. **ゲームを通常どおり起動します**。プロキシが自動で読み込まれ、バックグラウンドでパイプサーバーを起動します。
3. **セーブデータをロードし、メインのゲームワールドに入ります**。これで UE のオブジェクトがメモリ上に揃います。
4. **接続してスキャンします**。`UE5DumpUI.exe` を起動し、**Connect** → **Start Scan** の順にクリックします。
5. **閲覧と解析を行います**。`UObject` ツリーの閲覧、インスタンスの検索、コンテナーの中身の確認、CE 用の構造体のエクスポートができます。

### どのプロキシ DLL を使うか

- **`version.dll`** — ほとんどのゲームで動作します。最初に試してください。
- **`dxgi.dll`** — ゲームは起動するのに UI が **接続できない** 場合に使います。原因は、その EXE が `version.dll` をインポートしていないことです。**D3D11/D3D12 の UE ゲームはすべて `dxgi` をインポートする** ので、確実に読み込まれます。
- **`winmm.dll`** — `dxgi.dll` や `version.dll` のファイル名が ReShade などの MOD ローダーに使われている場合の予備です。
- **`dinput8.dll`** — 最後の手段です。これを読み込む UE ゲームはわずかです。

> 💡 UI の **Proxy Deploy** タブでは、Steam ライブラリ（またはドライブ）をスキャンし、ゲームごとに適したプロキシを提案して配置まで行えます。詳しくは [Proxy Deploy](Proxy-Deploy-ja-JP) を参照してください。

### モジュラービルド（例：Satisfactory）

ゲームによっては、実際の実行ファイルがゲーム自身のフォルダーではなく `Engine\Binaries\Win64\` の下にあります。この場合は、プロキシを **その実際の `.exe` と同じ場所** に置きます（**Proxy Deploy** タブはこの構成を検出し、自動でそこに配置します）。*Satisfactory v1.2.3.1 / UE 5.6 と `version.dll` の組み合わせで検証済みです。*

### UE5CEDumper を更新したあと

ゲームフォルダーに置いたプロキシは、配置したときのリリースのままです。UE5CEDumper を更新したら、プロキシを読み込むゲームをそれぞれ終了し、**Proxy Deploy** タブで **Update All** をクリックしてから、ゲームを再び起動します。古いリリースのプロキシは以前の共有の名前付きパイプを使っている場合があり、新しい UI はそのパイプには接続しません（[ゲームへの接続](#ゲームへの接続) を参照）。また、古いプロキシには、新しいリリースで DLL に追加された機能もありません。

---

## 方法 B — Cheat Engine による DLL インジェクション

プロキシを読み込め **ない** 場合に使います。たとえば、DLL の検索パスを制限する **EA app / Epic ランチャー** のタイトルや、サイドロードされた DLL をブロックする改ざん防止機能があるゲームです。DLL がプロセスに入ってしまえば、スキャンの動作は方法 A とまったく同じです。

1. **アタッチします**。**Cheat Engine 7.6 以降** を開いてゲームのプロセスにアタッチします。ゲームのデータをメモリに載せるため、**先にセーブデータをロードしておきます**。
2. **テーブルを開きます**。`UE5CEDumper.CT` を開き、`init <== enable after process attached` を有効にしてから `Inject DLL + Start Pipe Server` を有効にします。
3. **自動スキャンを待ちます**。DLL が GObjects / GNames / GWorld を見つけ、UE のバージョンとメモリレイアウトを自動で検出します。数秒待ってください。
4. **接続します**。`UE5DumpUI.exe` を起動し、**Connect** をクリックします（スキャンは `.CT` の側で実行済みです）。
5. **閲覧と解析を行います**。手順は方法 A と同じです。

> 💡 普段から Cheat Engine を使っている場合は、UI の **Tools** メニューにある 2 つのショートカットを使うと、単体の `.CT` をロードせずに済みます。**Install CE autorun Helper (every table, permanent)…** は、すべての CE テーブルで `ue5_inject()` 関数を使えるようにします。**Add "Inject DLL" Record to Current CE Table** は、開いているテーブルに一度だけ使う注入用レコードを追加します。

---

## 方法 C — 実行中のゲームに注入

Cheat Engine もプロキシファイルもゲームの再起動も要りません。ただし、ゲームを起動するたびにこの操作が必要です。

1. **ゲームを起動し**、セーブデータをロードします。
2. **注入します**。`UE5DumpUI.exe` で **Proxy Deploy** タブを開き、**Inject into running game…** をクリックしてゲームのプロセスを選びます。DLL がスキャンを終えると、UI は自動で接続します。ゲームが管理者権限で動いている場合は UAC のダイアログが表示され、UI は昇格した権限で注入できます。ただし、そのゲームに接続できるのは、同じく管理者権限で動いている `UE5DumpUI.exe` だけです。先に UI を管理者として起動してください。
3. **閲覧と解析を行います**。手順は方法 A と同じです。

スクリプトから使う場合は、同じフォルダーにある `inject-ue.ps1` でコマンドラインから同じことができます（`.\inject-ue.ps1` は、実行中の UE ゲームが 1 つだけならそのゲームに注入します。`-List` で一覧を表示し、`-ProcessId <PID>` で対象を指定します）。注入したら、UI で **Connect** をクリックします。

対象は x64 のゲームだけです。ほかのインジェクションと同様に、ウイルス対策ソフトに検出される場合があります。また、カーネルレベルのアンチチート（EAC / BattlEye）にはブロックされます。シングルプレイやオフラインでの使用に限ってください。

---

## Linux の Proton で使う

UE5CEDumper は Windows 用のプログラムです。UI をゲームと同じ Proton プレフィックス（そのゲームの Windows 環境を収めたフォルダー）で動かせば、Steam が Proton で動かしているゲームにも使えることを、[Gonzako](https://github.com/Gonzako) さんが [Issue #522](https://github.com/bbfox0703/UE5CEDumper/issues/522) で報告しています。メンテナーは Linux ではテストしていません。

1. **[protontricks](https://github.com/Matoking/protontricks) をインストールします**。ゲームの Proton プレフィックスの中で Windows のプログラムを動かすツールです。
2. **ゲームを起動し**、セーブデータをロードします。
3. **ゲームのプレフィックスで UI を起動します**。コマンドは `protontricks-launch --appid <AppID> /path/to/UE5DumpUI.exe` です。ゲームの App ID は、`protontricks -l` でゲームの一覧を表示するか、`protontricks -s <name>` でゲーム名から検索して調べます。
4. **注入します**。**Proxy Deploy** タブを開き、**Inject into running game…** をクリックしてゲームのプロセスを選びます。手順は上の方法 C と同じです。

- 別のプレフィックスで起動した UI からは、ゲームが見えず、接続もできません。プレフィックスごとに、Windows のプロセスと名前付きパイプが別々になっているためです。
- Linux で動作が報告されているのは方法 C だけです。方法 A と方法 B が Linux で使えるかどうかは、まだわかっていません。
- Flatpak 版の protontricks には、[protontricks の README](https://github.com/Matoking/protontricks) にあるシェルのエイリアスを追加するまで `protontricks-launch` コマンドがありません。また、既定では Steam のインストールフォルダーにしかアクセスできません。`flatpak override --user --filesystem=<PATH> com.github.Matoking.protontricks` で、`UE5DumpUI.exe` があるフォルダーへのアクセスを protontricks に許可してください。ゲームの Steam ライブラリが別の場所にある場合は、そのフォルダーも同じように許可します。
- ログ（`%LOCALAPPDATA%\UE5CEDumper\Logs`）は、ゲームのプレフィックスの `drive_c/users/` フォルダーの下にあります。

---

## ゲームへの接続

DLL を実行している各ゲームは、それぞれ専用の名前付きパイプ `\\.\pipe\UE5DumpBfx_<PID>` を提供します。ツールバーの **Connect** は、これらのパイプを探します。

- **ゲームが 1 つの場合** — UI はすぐにそのゲームに接続します。
- **ゲームが複数ある場合** — **Connect to a game** ウィンドウが開き、各ゲームが EXE の名前と PID で一覧表示されます。その下の行はゲームのウィンドウタイトルです。1 つ選んで **Connect** をクリックします（ダブルクリックでもかまいません）。あとで別のゲームに切り替えるには、**Disconnect** をクリックしてから **Connect** をクリックします。
- **ゲームがない場合** — 表示されるメッセージは「No game is running UE5Dumper」で始まります。プロキシを配置したゲームを起動するか、実行中のゲームに注入してください。

UI が接続できない場合は、その理由と対処がメッセージに示されます。

- **「PID N's pipe is up, but no connection to it came free in time.」** そのゲームへの接続がすべて使われているか、ゲームが応答していません（デバッガーで停止している、またはプロセスが中断されている）。DLL が同時に処理できる接続は 6 本で、この UI は 2 本、各 AI クライアントの [MCP サーバー](MCP-Server-ja-JP) は 1 本ずつ使います。ゲームのログに記録があれば、接続を使っていたプログラムがメッセージに示されます。そのうち 1 つを終了してから、もう一度接続してください。古いリリースの DLL は 3 本までしか処理できない場合があります。[Proxy Deploy](Proxy-Deploy-ja-JP) タブの **Update All** で、この上限が上がります。
- **「PID N runs as administrator (elevated) or under another Windows account, so Windows refused this UI its pipe.」** `UE5DumpUI.exe` を終了して管理者として起動し直すか、ゲームを通常どおり起動してから、もう一度接続してください。
- **Old UE5Dumper DLL**（メッセージボックス）。古いリリースの DLL を実行しているゲームがあります。多くの場合、ゲームのフォルダーに残っているプロキシです。古い DLL は以前の共有パイプ `\\.\pipe\UE5DumpBfx` を使っており、この UI はそのパイプには接続しません。ゲームを終了し、[Proxy Deploy](Proxy-Deploy-ja-JP) タブで **Update All** をクリックしてから、ゲームを再び起動してください。ほかのゲームも実行中の場合、このゲームは一覧に ⚠ の行として表示され、選択できません。

> 💡 Claude Code や Claude Desktop などの AI クライアントもゲームを読み取れます。AI クライアントは UI と並行して動き、それぞれ専用の接続を使います。詳しくは [MCP Server](MCP-Server-ja-JP) を参照してください。

---

## 方法を併用しない

使う方法は **1 つ** に絞ってください。誤って DLL を 2 回読み込むことはまれです。**Inject into running game…** は、すでに DLL があるゲームに「already active; Inject will just Connect」と表示し、注入せずに接続だけを行います。Cheat Engine のテーブルも、DLL がすでに読み込まれて動作中であることを伝えます。

それでもゲームに 2 つ目のコピーが入った場合（ゲームフォルダーのプロキシと、あとから注入したコピーなど）は、あとから読み込まれたコピーが処理を引き取ります。あとのコピーは自身のスキャンを終えると、先に読み込まれたコピーを停止し、ゲームのパイプを引き継ぎます。先のコピーを見つけていた Cheat Engine のテーブルは、通常はそのまま使えます。先のコピーが保持していた機能は終了します。対象は、God Mode、移動と時間の設定、force field と Fly の保持、Teleport のマーカー、値のスキャンです。UI が接続していた場合は「Disconnected」と表示されるので、もう一度 **Connect** をクリックしてください。

---

## トラブルシューティング

| 症状 | 対処 |
|---------|-----|
| **UI が接続できない（プロキシ）** | プロキシの種類が合っていない可能性があります。**`dxgi.dll`** を試してください（`dxgi.dll` の名前がほかで使われている場合は **`winmm.dll`**）。または、プロキシが *実際の* exe と同じ場所にない可能性があります。モジュラービルドでは `Engine\Binaries\Win64\` に置きます。DLL が一度でも読み込まれたかどうかは、[Proxy Deploy](Proxy-Deploy-ja-JP) の **Loaded?** 列で確認できます。 |
| **UI が接続できない（CE）** | ゲームにアタッチしていること、`init` と `Inject DLL` の両スクリプトが有効になっていることを確認してください。**Connect** をクリックするのは、スキャンが終わってからにします。 |
| **Connect でメッセージが表示される** | メッセージに原因と対処が示されます。[ゲームへの接続](#ゲームへの接続) を参照してください。 |
| **更新後に「Old UE5Dumper DLL」と表示される** | 古いリリースのプロキシがゲームフォルダーに残っています。ゲームを終了し、[Proxy Deploy](Proxy-Deploy-ja-JP) タブで **Update All** を実行してから、ゲームを再び起動してください。 |
| **空になる／オブジェクトがない** | スキャンの前に **セーブデータをロードし、メインのゲームワールドに入ってください**。タイトル画面やメニュー画面の時点では、エンジンのオブジェクトがまだ揃っていません。 |
| **EA / Epic ランチャーのタイトル** | ランチャーが DLL の検索パスを制限するため、プロキシが読み込まれません。**方法 C（注入）** か **方法 B（Cheat Engine）** を使ってください。 |
| **GWorld が見つからない** | 一部のゲームは `GWorld` をおとりの値の陰に隠しています。ダンパーは自動で本物を見つけ出そうとしますが、**Object Tree** や **Instances** タブから始めることもできます。 |
| **Linux：注入するプロセスの一覧にゲームがない** | UI がゲームとは別のプレフィックスで動いている可能性があります。`protontricks-launch --appid <AppID> /path/to/UE5DumpUI.exe` で UI を起動してください（[Linux の Proton で使う](#linux-の-proton-で使う) を参照）。 |

---

## 次のステップ

- 全機能の一覧、パネル、スクリーンショット：**[リポジトリの README](https://github.com/bbfox0703/UE5CEDumper#readme)**
- より詳しいガイド（ヒント、エクスポート形式、技術ノート）：リポジトリの **`docs/`** フォルダー
- AI クライアント（Claude Code、Claude Desktop）からゲームを読み取る：**[MCP Server](MCP-Server-ja-JP)**
