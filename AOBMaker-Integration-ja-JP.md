🌐 [English](AOBMaker-Integration) · [繁體中文](AOBMaker-Integration-zh-TW) · **日本語**

# AOBMaker Integration

[AOBMaker](https://github.com/bbfox0703/AOBMaker-Release) は、Cheat Engine 用の **任意** の DLL プラグインです。AOBMaker を読み込んでおくと、UE5CEDumper から Cheat Engine を直接操作できます。メモリビューアーを指定のアドレスに移動したり、型付きのレコードをアドレスリストに追加したり、シンボルを登録したり、開いているテーブルに Auto Assembler スクリプトや補助スクリプトを注入したりできるので、コピーと貼り付けの手間がなくなります。

AOBMaker は **あくまで機能拡張** です。UE5CEDumper の主要な機能は、AOBMaker がなくてもすべて動作します。AOBMaker がない場合、一部の機能は *クリップボードへのコピーに切り替わり*、*AOBMaker 専用* のいくつかの機能は無効になります。

> この接続は、ゲームとのメインの接続とは **別** のものです。UE5CEDumper は、ゲームに注入した DLL とは `\\.\pipe\UE5DumpBfx` で、AOBMaker プラグインとは `\\.\pipe\AOBMakerCEBridge` で通信します。ツールバーの **Connect** はゲームの DLL との接続を指し、AOBMaker のステータスチップ（後述）はこの接続とは独立しています。

## AOBMaker の接続

1. AOBMaker を <https://github.com/bbfox0703/AOBMaker-Release> からダウンロードします。
2. （任意）DLL を Cheat Engine の `autorun/` フォルダーにコピーし、Cheat Engine を再起動します。
3. CE のプラグイン設定で、この DLL を CE プラグインとして追加します。
4. Cheat Engine をアタッチした状態でゲームを実行します。UE5CEDumper がブリッジを自動で検出します。

上部のツールバーにあるステータスチップには、**AOBMaker · Connected**（プラグインに接続できる）または **AOBMaker · Offline** が表示されます。横の **⟳** ボタンで再検出できます。移動用やレコード用のボタンも使うたびに再検出するので、チップは状態をひと目で確認するためのものです。手動で更新する必要はありません。オフラインのときは、状態メッセージ（と **System** タブ）に *理由* が表示されます。たとえば *AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded* や、ほかのプログラムがプラグインの唯一の接続を使っている場合の *AOBMaker pipe busy* です（後者の場合は、Cheat Engine をもう 1 つ起動しても解決しません。そのプログラムを閉じてから **⟳** を押してください）。

---

## 代替手段 *がある* 機能

次の機能は、AOBMaker が接続されているかどうかにかかわらず使えます。**接続時は Cheat Engine に直接送り、オフライン時はクリップボードにコピーします**。コピーした内容は、CE のメモリレコードとして貼り付けます（アドレスリストを右クリック → Paste）。いずれも Cheat Engine の **Auto Assembler（AA）** スクリプトを生成します。

| ページ | 機能 | AOBMaker あり | AOBMaker なし（代替手段） |
|------|---------|---------------|--------------------|
| [Live Walker](Live-Walker-ja-JP) | **Copy CE AA Script**（オブジェクト情報ヘッダーの **AA** ボタン） | 現在のオブジェクトのアドレスを登録する AA スクリプトを CE のテーブルに注入します | クリップボードにコピーします |
| [Live Walker](Live-Walker-ja-JP) | 関数の **AA(Baked)** | 値を埋め込んだ呼び出し用の AA スクリプトを CE に注入します | クリップボードにコピーします |
| [Console](Console-ja-JP) | exec コマンドの **Copy AA Script (Baked)**（**AA(B)**）と、デバッグカメラの **Copy CE Script** | 単体で動く AA スクリプトを CE に注入します | クリップボードにコピーします |
| [Interesting Functions & Properties](Interesting-Funcs-and-Props-ja-JP) | 関数の **Copy AA Script (Baked)**（**AA(B)**）（Baked Invoke） | 呼び出し用の AA スクリプトを CE に注入します | クリップボードにコピーします。*AA Script export will fall back to clipboard* というバナーが表示されます |
| [Teleport](Teleport-ja-JP) | **Coordinate Library** カードの **Push to CE** | ライブラリ全体と、絞り込みのできる選択ウィンドウを、1 つのレコードとして CE に注入します | 貼り付け可能な CE のメモリレコードとしてクリップボードにコピーします |
| [Teleport](Teleport-ja-JP) | **God Mode** カードと **Keep Foreground** カードの **Add to CE**、**Global Pointers → Cheat Engine symbols** カードの **Get GWorld** / **Get GameEngine** | オン／オフを切り替えるレコードやシンボルのレコードを CE に追加します | 貼り付け可能な CE のメモリレコードとしてクリップボードにコピーします |
| Tools メニュー | **Add "Inject DLL" Record to Current CE Table** | `UE5Dumper.dll` を注入してパイプサーバーを起動するレコードを、開いているテーブルに追加します | 貼り付け用の CE の XML としてクリップボードにコピーします |

> **Tools → Install CE autorun Helper (every table, permanent)…** には、AOBMaker も単体の `.CT` も必要ありません。Cheat Engine の `autorun\` フォルダーにスクリプトを書き込み、すべてのテーブルで `ue5_inject()` を使えるようにします。

---

## AOBMaker 専用の機能（代替手段なし）

次の機能には AOBMaker が **必要** です。「Cheat Engine の UI を操作する」ことは、クリップボードでは代わりができないためです。プラグインがない場合、ボタンは無効になります（または、操作しても *「AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded」* と表示されるだけです）。AOBMaker を使わない代わりの方法がある場合は、併記しています。

### [Live Walker](Live-Walker-ja-JP)

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| **HEX**（フィールド、ポインターの参照先、現在のオブジェクト、**Outer** にあるもの） | Cheat Engine の **Memory Viewer** の 16 進表示を、そのアドレスに移動します | ボタンを押しても何も起きないか、無効になります |
| **+CE**（フィールドやポインターの参照先にあるもの）と **+CE Field (flat)**（複数選択しての一括追加） | そのアドレスを、型付きのメモリレコードとして CE の **アドレスリスト** に 1 クリックで追加します | ボタンは無効になります（代わりに **Copy CE XML** / **Copy CE Field** を使うと、同じ内容をクリップボードにコピーできます） |
| 関数の **INV** | 単体で動く呼び出し用スクリプト（パラメーターを入力する CE のフォーム付き）を CE に送ります | ボタンは無効になります。クリップボードへの代替手段がある **AA(Baked)** を使ってください |

### System タブ

**System** タブ（グローバルポインター）では、エンジンのグローバル変数を表示し、CE の該当箇所に直接移動できます。

| 機能 | AOBMaker で行うこと |
|---------|--------------------|
| **HEX**（GObjects / GNames / GWorld / FSparseDelegateStorage / &GEngine） | Memory Viewer を、そのグローバル変数のアドレスに移動します |
| **ASM**（GObjects / GNames / GWorld） | **逆アセンブラー** を、そのグローバル変数を参照している、AOB スキャンでヒットした命令に移動します |
| **SYM**（GWorld、&GEngine） | GWorld（`gworld_addr`）または &GEngine のスロット（`gengine_addr`）を、AOB スキャンで解決する永続的な CE シンボルとして登録する AA スクリプトを生成します（ゲームを再起動しても使えます） |

### [Properties](Properties-ja-JP)

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| **Freeze** | そのクラスの **生存中のすべてのインスタンス** でプロパティの値を固定する AA スクリプトを作り、開いている CE テーブルに注入します | ボタンは **無効** になります。ツールヒントに、プラグインのインストール方法が表示されます |

### Tools メニュー

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| **Inject Helper into Current CE Table** | 現在開いている `.CT` に `ue5_invoke_helper.lua` を埋め込み、Baked Invoke のスクリプトを実行できるようにします | **Export CE Helper Lua File...** で補助スクリプトをディスクに保存し、手動で CE に追加します |
| **Inject Freeze Helper into Current CE Table** | 開いている `.CT` に `ue5_freeze_helper.lua` を埋め込み、Freeze のレコードが動作するようにします | **Export Freeze Helper Lua File...** で保存し、手動で追加します |

### Teleport タブ

| 機能 | AOBMaker で行うこと | AOBMaker がない場合 |
|---------|--------------------|-----------|
| **Add action records to CE** | テレポート用の操作スクリプト（Save/Recall pose、BugItGo、To cursor、TP facing、TP to coords、Cursor ON/OFF、Clear markers など）すべてと、Move Speed / Gravity / Super Jump のオン／オフ用レコードを、CE のアドレスリストに直接送ります | 代わりに **Save .CT…** を使うと、同じ操作を `.CT` ファイルに書き出せます。そのファイルを CE で開いてください |
| **See-through (occluders)** カードの **Add to CE** | DLL を通じて See-through を操作する、オン／オフ切り替え用のレコード（チェックでオン、チェックを外すとオフ）を送ります | ボタンは無効になります |
| **Coordinate Library** カードの **Push to CE (no DLL)** | メモリに直接書き込んでテレポートする選択ウィンドウを送ります。DLL を注入しておく必要はありません | **ボタンは無効になります**。クリップボードへの代替手段は意図的に用意していません。このスクリプトは **Standalone Trainer** の Setup レコードで定義される補助関数を呼び出しますが、その補助関数を届けられるのは AOBMaker による送信だけです。貼り付けたコピーでは決して動作しません。代わりに **Push to CE**（DLL を使う版）を使ってください |
| **Standalone Trainer (no DLL)** カードの **Export to CE (this game/version)**（*試験的な機能*） | 値を埋め込んだ、DLL を使わないトレーナーのレコード（Setup と、Move Speed / Gravity / Super Jump / God Mode / 座標へのテレポート）を送ります | ボタンは無効になります。理由は同じで、これらのレコードはひとまとまりで届き、Setup が自動で有効になる必要があるためです |

---

## 仕組み（概要）

ブリッジは、先頭に長さを付けた JSON メッセージをプラグインに送ります。送るメッセージは、`NavigateHexView`（HEX）、`NavigateDisassembler`（ASM）、`CreateAAScript`（AA、Freeze、Teleport などのレコード）、`CreateSymbolScript`（SYM）と、補助 Lua 用のメニュー項目で使う `InjectTableFile` です。ブリッジはリクエストのたびに接続し直し、使うときに接続できるかを確認し直します。そのため、Cheat Engine を閉じたり開き直したりしても問題なく動作します。ツールバーのチップは、次にボタンを押したときか、**⟳** をクリックしたときに更新されます。

---

## 関連ページ

- [Live Walker](Live-Walker-ja-JP) — **AA** / **HEX** / **+CE** / **INV** / **AA(Baked)** ボタン
- [Properties](Properties-ja-JP) — **Freeze** ボタン
- [Console](Console-ja-JP) — Baked Invoke の **AA(B)** とデバッグカメラ
- [Interesting Functions & Properties](Interesting-Funcs-and-Props-ja-JP) — Baked Invoke の **AA(B)**
- [Teleport](Teleport-ja-JP) — **Add action records to CE**、各カードの **Add to CE**、**Coordinate Library** からの送信
- [System](System-ja-JP) — **HEX / ASM / SYM** ボタン
- [Quick Start](Quick-Start-ja-JP)
