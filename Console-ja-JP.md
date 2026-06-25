🌐 [English](Console) · [繁體中文](Console-zh-TW) · **日本語**

# コンソール

Shipping ビルドで UFUNCTION(exec) コンソールコマンドを検出してワンクリックで実行します。fly、god、ghost などのゲーム固有のチートコマンドも含まれます。

## このタブの機能

コンソールタブは UFUNCTION(exec) コンソールコマンドをスキャンし、ProcessEvent 経由で実行します。多くのゲームは `exec` 指定子でマークされたデバッグエントリポイントを同梱しており、これらはクック済み Shipping ビルドでも保持されます（しばしば UCheatManager のサブクラス内）。このため、すぐに使えるチート機能表面が提供されます。

## ワークフロー

1. **Load**: **Load** をクリックしてすべての UFunction をスキャンし、FUNC_Exec フラグ（0x200）を持つコマンドを表示します。スキャンにはデフォルトでエンジン側の UCheatManager コマンドが含まれます（**Game Only** をオフにすると非表示になります）。
2. **Filter**: テキストボックスを使用してコマンドを名前またはクラスで検索します（大文字小文字を区別しません、部分一致）。
3. **Inspect**: グリッドには **Class** | **Command** | **Flags** | **Params** 列が表示されます。行をクリックして選択するか、マウスを重ねて詳細を確認できます。
4. **グリッド経由で実行**: 行の **Run** をクリックして実行します。パラメータを持つコマンドはダイアログを開きます。引数なしのコマンドは直接実行されます。
5. **コマンドライン経由で実行**: 入力ボックスにコマンド名（または `/cmd` スタイル）を入力して **Run** をクリックします。複数のクラスが同じ名前を共有する場合、最初に正確一致したものが優先されます。
6. **Monitor**: 最近の実行は **Recent invocations** パネル（下部）に表示されます。タイムスタンプ、ステータス（OK/Err）、および再生用の **↻** ボタンが含まれます。

## デバッグカメラヘルパー

ToggleDebugCamera がロード済みリストに見つかった場合、**Debug Camera** コントロール行が表示され、CheatManager の DebugCameraControllerRef から読み取ったライブ状態（ON/OFF）が表示されます。以下の操作が使用できます：
- **Refresh (↻)**: メモリから現在の状態を再度読み込みます
- **Force On**: デバッグカメラが ON 状態であることを確認します（冪等性 — 既に ON の場合は何もしません）
- **Force Off**: デバッグカメラが OFF 状態であることを確認します（冪等性 — 既に OFF の場合は何もしません）
- **Copy CE Script**: ステートフル CE Auto Assembler チェックボックスを生成します（チェック = ON、チェック解除 = OFF）— Force On/Off と同じロバスト DLL パス、自己完結、接続時に AOBMaker に送信されます

Debug Camera の状態追跡が必要なのは、ToggleDebugCamera がステートフル（独自の DebugCameraControllerRef をフリップします: null → Enable、設定 → Disable）だからです。単に Run を実行するとその時の状態をトグルするだけなので、最初に状態を読み込まないと「OFF にする」は確実ではありません。

## Shipping でいくつかの Exec コマンドが機能しない理由

多くの UCheatManager コマンド（Fly、Ghost、God、Walk、Slomo など）は正常に実行されたように見えますが、Shipping ビルドでは何もしません。これは、関数の**本体**がコンパイルされるときに削除されるためです（UE ソースコードの `#if !UE_BUILD_SHIPPING`）— Epic は `UE_BUILD_SHIPPING=1` でシップするため、本体はコンパイルされます。UFUNCTION(exec) メタデータはクッカーを生き残り、リフレクションに存在するため、コマンドは検出して ProcessEvent 経由で実行できます。ただし、空のネイティブサンクを実行して 0 を返し、ゲーム内効果がありません。

**回避策**: 選択された exec のクラス名に「CheatManager」が含まれているかどうかを確認してください。エンジン側のチートが通常削除されていることを示唆するヒントが表示されます。ゲーム固有の exec コマンド（例：`BP_GameMode_C` または カスタムサブシステムで宣言されたデベロッパーチート）には本体があり、正常に機能することが多いです。コンソールパネルの **Game Only** フィルターは削除されたエンジンコマンドを非表示にするため、ゲーム固有のコマンドに集中できます。

## 関連

- [Interesting-Funcs-and-Props-ja-JP](Interesting-Funcs-and-Props-ja-JP) より広い関数発見用
- [Live-Walker-ja-JP](Live-Walker-ja-JP) インスタンス検査用
- [Class-Struct-ja-JP](Class-Struct-ja-JP) クラス定義表示用
- **Teleport** タブ — カーソル/マーカーベースの移動（CheatManager テレポートが利用不可の場合、BugItGo 相互運用を含みます）
