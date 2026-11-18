🌐 [English](System) · [繁體中文](System-zh-TW) · **日本語**

# System

**System** タブは、ダンパーの状態と診断情報をまとめたダッシュボードです。見つけたエンジンのグローバルポインター（**GObjects / GNames / GWorld** と、任意の **FSparseDelegateStorage** と **&GEngine**）、検出した UE のバージョン、オブジェクト数、健全性と診断の情報（ビルドの一致、AOBMaker の状態、ProcessEvent のセルフテスト、DLL のディスパッチ負荷、パイプ通信のライブログ、ログフォルダーのメンテナンス）を表示します。タブのいちばん下には、試験的な機能を切り替えるチェックボックスがあります。ゲームに接続していないときは **「Not connected — connect to view pointers」** と表示します。

このタブのアドレスは、ツールバーの **Address:** 形式の選択に従って表示します（[Options & CE Export Options](Options-and-CE-Export-Options-ja-JP) を参照）。

---

## UE Version

ダンパーが対象としているエンジンのバージョンを表示します。バージョンを **どのように** 決めたかは、横のバッジでわかります。

| バッジ | 意味 |
|-------|---------|
| **✓ Detected** | 信頼度の高い自動検出です。 |
| **🔧 User Override** | ユーザーがバージョンを手動で指定しています（ゲームごとに保存され、**Auto** を選ぶまで起動のたびに再適用されます）。 |
| **⚠ Does not fit this game**（琥珀色） | 有効になっている指定バージョンが、このゲーム自身の関数と合いません。関数のパラメーターの数とサイズが、別の UE バージョンのレイアウトでの位置にあります。バージョンの下に、その意味を説明する文が表示されます。**Auto** か、合うバージョンを選んでください。 |
| **⚠ Low Confidence** | 確実性の低い予備の方法（パターンの一致だけ、またはパブリッシャーに基づく推定）で見つけたバージョンで、正しくない可能性があります。値、エクスポート結果、関数呼び出しがおかしい場合は、下の設定で正しいバージョンを指定してください。 |

- **Override** — このゲームに特定の UE バージョンを強制するドロップダウンです。**UE 4.11** ～ **UE 5.8** と **Auto** から選びます。ゲームごとに保存され、起動のたびに再適用されます。検出したバージョンが明らかに間違っている場合にだけ使ってください。何が変わるかは、ツールヒントに説明があります。
  - **単なるラベルではありません**。DLL がこのゲームを読み取る方法が変わります。GObjects、GNames、プロパティのオフセットはゲームから実測したもので、そのまま使います。実測できないものは指定したバージョンに従います。UE4 のプロパティのフィールド、ソフトポインターと遅延ポインター、セットとマップ、CE へのエクスポートのレイアウト、スキャンで実測するまでの関数のパラメーターがこれにあたります。
  - バージョンが間違っていると、これらを読み違えます。読み違えた内容に基づく書き込みや関数呼び出しは、ゲームをクラッシュさせることがあります。
  - 起動時には、保存した指定バージョンにより「古すぎる」チェックも省略されます。このチェックとスパースデリゲートのスキャンには、変更が次回の起動から反映されます。
  - スキャンでゲームの関数を実測した後は、関数と矛盾するバージョンは **拒否** されます。タブの上部に *「UE x.y does not fit this game: … The override was not applied.」* と表示されます。それより前に保存した指定や、スキャンで確認できる前に選んだ指定の場合は、代わりに琥珀色の **⚠ Does not fit this game** バッジが表示されます。
  - **Auto** を選ぶと、検出したバージョンにすぐ戻ります。今回のセッションに戻り先となるこのゲームの検出結果がない場合は、Auto が次回の起動から適用されることを示す青い文が表示され、ゲームを再起動するまでは指定したバージョンが有効なままです。
- **Publisher** — バイナリが既知のパブリッシャー（Square Enix など）と一致した場合に表示されるヒントの行です。パブリッシャーの情報はバージョンの検出結果に影響する場合があります。
- **Invoke timeout (ms)** — UFunction を呼び出すときの待ち時間です（既定値は **5000**、つまり 5 秒で、範囲は 1000～60000 です）。ログに `GameThreadDispatch: invoke timeout` が出る場合は値を増やしてください（Blueprint ウィジェットのデリゲートは、10～30 秒必要になることがよくあります）。ゲームごとに保存されます。既定値と異なる場合は **⏱ Custom** バッジが表示されます。5000 に戻すとバッジは消えます。

> ⚠ 検出が明らかに間違っている場合を除き、Override は **Auto** のままにしてください。

バージョンの下に、次の警告枠が表示される場合があります。

- **Unsupported engine** — ゲームが UE 4.10 以前か Unreal Engine 3 です。これらのエンジンには本ツールが読み取るオブジェクト配列のレイアウトがないため、意図的にスキャンを行いません（UE4/UE5 のゲームが誤って古すぎると判定された場合は、**Override** で正しいバージョンを指定してから、接続し直してください）。
- **⚠ Dynamic offsets were not fully measured**（琥珀色）— 一部の構造体のオフセットが実測できず、UE バージョンごとの既定値を使っています。ダンパーは動作しますが、そのオフセットから求めた値やエクスポート結果が正しくない可能性があります。

---

## Global pointers

ダンパーが解決したポインターごとにカードが 1 枚表示されます。カードには **解決したアドレス**、一致した **AOB パターン ID**（専用の行）、ポインターを見つける手がかりになった **スキャンでヒットした命令** を示す **AOB:** 行が表示されます。カードごとのボタンは次のとおりです。

| ボタン | 動作 | AOBMaker が必要か |
|--------|--------|:---------------:|
| **Copy**（アドレスの行） | 解決したポインターのアドレスをクリップボードにコピーします。 | 不要 |
| **HEX** | Cheat Engine の 16 進表示で、ポインターのアドレスに移動します。 | **必要** |
| **ASM**（**AOB:** の行） | Cheat Engine の逆アセンブラーで、AOB スキャンでヒットした命令に移動します。 | **必要** |
| **Copy**（**AOB:** の行） | スキャンでヒットしたアドレスをクリップボードにコピーします。 | 不要 |
| **SYM**（*GObjects / GNames*） | GObjects を `gobjects_addr` シンボルとして、または GNames を `gnames_addr` として登録する CE の AA スクリプトを生成します。AOB は AOBMaker アプリが作成します。 | **必要。AOBMaker アプリも必要** |
| **SYM**（*GWorld*） | GWorld のアドレスを `gworld_addr` シンボルとして登録する CE の AA スクリプトを生成します。 | **必要** |
| **SYM**（*&GEngine*） | &GEngine のスロットを `gengine_addr` シンボルとして登録する CE の AA スクリプトを生成します。 | **必要** |

**HEX / ASM / SYM** ボタンは [AOBMaker CE プラグイン](AOBMaker-Integration-ja-JP) を直接操作します。プラグインに接続していないときは無効になります（クリップボードへの代替手段はないので、代わりに **Copy** を使ってください）。**HEX** や **ASM** を押すと、Cheat Engine がどこに移動したか（例：*CE disassembler: GObjects AOB scan hit @ …*）がタブの上部に表示されます。移動しなかった場合は、その理由が赤字で表示されます。

**SYM** について：

- GObjects と GNames の **SYM** ボタンには、ピンクの枠線と小さな **UI** の表示が付いています。これらには AOBMaker アプリも必要で、UE5DumpUI と同じ権限レベルで実行しておく必要があります。この表示は、ツールバーの AOBMaker の **UI** の丸印が緑のときはピンクに、灰色のときは灰色になります。シンボルが DLL の見つけたアドレスに一致する場合だけ送ります。一致しない場合は、*Not pushed* と理由がタブに表示されます。
- AOB で登録したシンボルは、有効にしたときに再スキャンするので、ゲームを再起動しても使えます。
- グローバル変数をエクスポートしているゲーム（*Satisfactory* などのモジュール構成のビルド）では、GWorld、&GEngine、GObjects の **SYM** は、ゲームのエクスポートからシンボルを登録します。Cheat Engine がエクスポートを名前で解決するので、ゲームの再起動やアップデートの後も使えます。このとき GObjects の **SYM** には AOBMaker アプリは不要です（ピンクの表示は付きません）。この機能には、UI と同じビルドの DLL が必要です（下の **DLL build** を参照）。
- 続いて **SYM** は、Cheat Engine がシンボルを実際に有効にしたかどうかを表示します。有効にならなかった場合は、Cheat Engine が示した理由を赤字で表示します。v20260930 より前の AOBMaker プラグインはこれを報告できないので、その場合 **SYM** はレコードにチェックが入っているか確認するよう求めます。プラグインからの応答が時間内に返らなかった場合は、もう一度 **SYM** を押す前に、Cheat Engine のアドレスリストを確認してください。

表示される可能性のある状態メッセージは、**⚠ AOB failed — found via …**（予備の方法で見つかった）、**🔴 All AOB patterns failed**、**GWorld not found (non-critical)** です。GWorld は必須ではなく、GWorld がなくても多くの機能は動作します。

> GWorld / GameEngine を *そのまま使えるポインターシンボル*（`[UE_GWorld]+offset`）として Cheat Engine に送る方法は、[Teleport](Teleport-ja-JP) ページの **Global Pointers** カードを参照してください。こちらは DLL を通じて実行中にアドレスを解決するので、生のアドレスよりもゲームの再起動に強くなります。

### FSparseDelegateStorage

**任意** のポインター（UE 4.23 以降）です。`MulticastSparseDelegateProperty` のドリルダウンと、**Find Refs** でのスパースデリゲートの検索に使います。AOB が見つからない場合、スパースデリゲートのドリルダウンは無効になります（「bound」フラグは表示されますが、バインドの詳細は取得できません）。**UE 4.23 より前** のエンジンにはスパースデリゲート自体が存在しないので、見つけるものがありません。本ツールの制限ではありません。

### &GEngine (engine slot)

**任意** のポインターで、`UEngine*` を保持する静的なスロットです。見つかった場合は、エンジンの検索でオブジェクトプールをたどる必要がなくなり、GameEngine を起点とする CE のレコードがゲームの再起動後も使えます。AOB が見つからない場合、エンジンの検索は GObjects のスキャンで代用し（低速です）、GameEngine を起点とする CE のエクスポートはアドレスだけになります。

---

## Total Objects

ダンパーが GObjects 配列の中に確認した、生存中の `UObject` の数です。配列を正しく見つけられたかを手早く確認する目安になります（妥当な数は数万～数百万です。極端に小さい数やあり得ない数の場合は、別の配列を見つけています）。

---

## Extra Scan & Cache

- **Extra Scan** — 見つからなかったポインターがある場合にだけ表示されます。より強力なスキャン手法（5～20 秒）を実行して、ポインターを探し出します（**Test Extra Scan** は開発者向けの診断機能で、スキャンの進行状況の UI を *模擬的に* 表示するだけです。実際には再スキャンしません）。
- **Cache Management** — ダンパーは、成功したスキャンパターンをゲームごとにキャッシュし、次回以降の起動で即座に解決できるようにします。**Clear This Game** を押すと、現在のゲームは次回フルスキャンを行います。**Reset All** はすべてのゲームのキャッシュ済みパターンを消去します（古いキャッシュファイルは、`.001`～`.010` の番号付きバックアップとして残します）。

---

## Diagnostics

- **UI build / DLL build** — UI と注入された DLL のビルド番号と、その判定結果です。判定は **✓ matched** か **⚠ DLL outdated — redeploy from Proxy Deploy tab (game must be closed)** のどちらかです。一致しない場合は注入された DLL が古いので、[Proxy Deploy](Proxy-Deploy-ja-JP) から配置し直してください（**⚠ DLL pre-dates build-number probe** と表示された場合も、古いものと考えてください）。
- **AOBMaker plugin** — **● Connected**、または **○** に続けて接続できない理由を表示します（例：*AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded*、またはほかのプログラムが唯一の接続を使っている場合の *AOBMaker pipe busy*）。HEX/ASM/SYM ボタン（とアプリ内のほかの AOBMaker への送信機能）が動作するかどうかは、この状態で決まります。AOBMaker アプリの状態は、ツールバー（**UI** の丸印）にだけ表示されます。
- **Run Self-Test** — `KismetMathLibrary` の補助関数を自動で選び、静的ネイティブ関数用の高速経路で呼び出して、戻り値を検証します。これで、**ProcessEvent フック** が vtable の正しいスロットに設定されたことを確認できます（このフックは、あらゆる関数呼び出しの土台です）。緑の行は成功、赤の行は失敗です。失敗した場合は、考えられる原因も表示します。たとえば、vtable のスロットの誤検出（`init-*.log` に `VALIDATION FAILED` がないか確認してください。DLL を配置し直しても直りません）や、ゲームのコンパイル方法によって、ProcessEvent 経由で呼び出しても何もしない補助関数になっている場合などです。

---

## Maintenance

- **Open Log Folder** — アプリケーションのログフォルダー（`%LOCALAPPDATA%\UE5CEDumper\Logs`）をファイルブラウザーで開きます。問題を報告するときに、まず確認する場所です。21 日より古いログは自動で削除されます。
- **Compress Logs** — アーカイブ済みのログファイルを、NTFS 圧縮でその場で圧縮します。ファイル名は変わらず、どのテキストエディターでもそのまま開けます。展開の必要はありません。最近のログや使用中のログは対象外で、ゲームのプレイ中に実行しても問題ありません。NTFS ボリュームの場合にだけ表示されます。
- **Compress logs older than 7 days at startup** — 既定ではオフです。オンにすると、起動のたびに、7 日以上更新されていないログに同じ圧縮をバックグラウンドで実行します。21 日での削除には影響しません。
- **Remove All Snapshot Data**（*試験的な機能。[試験的な機能](#試験的な機能) を有効にしている場合にだけ表示*）— すべてのゲームのスナップショットデータベースの **ファイル**（`%LOCALAPPDATA%\UE5CEDumper\Snapshots` にあるもの）をディスクから完全に削除します（行を消去するのではありません）。実行中のキャプチャが使用しているファイルはスキップし、ブックマークには手を触れません。**元に戻せません**。

---

## Diagnostics — DLL dispatch cost

パイプコマンドがゲーム内でどれだけの処理を発生させているかを表示します。この数には、この UI だけでなく、このゲームの DLL に接続しているすべてのプログラム（AI クライアントの MCP サーバーなど）の分が含まれます。DLL との接続が必要です。

- **Refresh** — 最新の状態を読み取ります。読み取るだけなので、何度クリックしても安全です。
- **Reset counters** — カウンターを消去して時間の計測をやり直します。次の計測で、意図した 1 つの操作だけを測れます。最後のプログラムが DLL から切断したときも、カウンターは消去されます。
- **Auto (5s)** — 5 秒ごとに読み直します。ほかのタブを表示している間は停止します。

概要の行には、ディスパッチの回数と DLL のディスパッチャーの稼働率、ゲームプロセスのメモリ、CPU、スレッド数、ハンドル数、ゲームスレッドの健全性（ProcessEvent フックが呼ばれているかどうか。**responsive** または **STALLED**）が表示されます。メモリ、CPU、スレッド、ハンドルの数値は **ゲームプロセス全体** のものです。DLL はゲームプロセスの中で動いているため、DLL の分だけを切り分けては測れません。純粋にダンパーの負荷だけを示すのは、コマンドごとの表だけです。この表には、パイプコマンドごとに **Count**、**Total ms**、**Avg ms**、**Max ms**、**% busy** が表示されます。

---

## Pipe Activity

この UI 自身とゲームの DLL の間のパイプ通信を、新しいものから順にリアルタイムで表示します。パイプのログファイルの内容を、手軽に見られるように映したものです。同じゲームに接続しているほかのプログラムの通信は表示されません。列は **time · lane**（I = 対話用、B = 大量データ用）**· direction**（→ 送信、← 応答と往復時間（ms）、⚡ イベント）**· command · id** です。大量データ用のレーンで重いスキャンのデータが流れている間も、対話用のコマンドが遅れずに応答していることを確認できます。**Pause** で表示を止め、**Clear** で表示を消去します。

---

## 試験的な機能

タブの最後の行、AOBMaker のリンクの左に、ラベルのない薄い表示のチェックボックスがあります。ツールヒントは **Enable advanced experimental features** です。この選択は、アプリを再起動しても保持されます。

- **チェックを入れた場合**：試験的なタブ（[Call Trace](Call-Trace-ja-JP)、[Detect Stats](Detect-Stats-ja-JP)、[Snapshot](Snapshot-ja-JP)、[SPC Query](SPC-Query-ja-JP)、[Class Pivot](Class-Pivot-ja-JP)）が表示されます。ほかのタブの試験的な部分も表示されます。たとえば [Teleport](Teleport-ja-JP) の Fly、See-through、Stealth、Keep Foreground、Coordinate Library、Standalone Trainer の各カード、[Properties](Properties-ja-JP) の **Force field (hold across instances)**、上の **Remove All Snapshot Data** です。
- **チェックを外した場合**：これらは非表示になり、ゲーム内で動いていたものもオフになります。対象は Fly、See-through、Stealth の保持、Keep Foreground、Live Funcs が Call Trace 用に残したトレースです。チェックを外したときに UI が接続していない場合は、次に接続したときにオフにします。
- **セッション中はロック**：Snapshot、SPC Query、Class Pivot、Call Trace のいずれかのタブを一度開くと、UI を再起動するまでチェックは入ったままになります。チェックボックスは無効になり、ツールヒントに *「Advanced experimental features stay on until the UI restarts, because Snapshot, SPC Query, Class Pivot or Call Trace was opened this session.」* と表示されます。

---

## 関連ページ

- [Options & CE Export Options](Options-and-CE-Export-Options-ja-JP) — このタブのアドレスの表示方法を決める **Address:** 形式の選択です。
- [Teleport](Teleport-ja-JP) — GWorld / GameEngine を、そのまま使える CE のシンボルにする **Global Pointers** カードです。
- [AOBMaker Integration](AOBMaker-Integration-ja-JP) — **HEX / ASM / SYM** ボタンが Cheat Engine に送る内容です。
- [Proxy Deploy](Proxy-Deploy-ja-JP) — ビルド番号が一致しない場合に DLL を配置し直します。
