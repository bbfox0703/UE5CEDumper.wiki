🌐 [English](Home) · [繁體中文](Home-zh-TW) · **日本語**

# UE5CEDumper Wiki

**UE5CEDumper** は、C++ の DLL と Cheat Engine の Lua ブリッジで構成された **Unreal Engine のダンパー** で、**UE4（4.11 以降）** と **UE5（5.0～5.8）** に対応しています。エンジンのグローバルポインター（GObjects / GNames / GWorld）を見つけ、実行中の `UObject` / `UStruct` の階層をたどり、すべてのデータを Avalonia の GUI に送って、閲覧、インスタンスの検索、Cheat Engine へのエクスポートに使えるようにします。オフセットは **動的に** 検出する（ハードコードは一切しない）ので、新しいゲームやエンジンのマイナーバージョンでも、たいていは変更なしで動作します。

> 📌 **この Wiki は、ビルド 3572 の時点の内容を説明しています。** それ以降のビルドでは機能が追加または変更される場合がありますが、このドキュメントが追従しているとは限りません。

---

## 📖 ページ

**使い始める**

| ページ | 内容 |
|------|----------------|
| **[Quick Start: Install & Run](Quick-Start-ja-JP)** | UE5CEDumper をゲームに読み込ませ、実行中のゲームのデータを確認する方法です。**プロキシ DLL**（Cheat Engine は不要。推奨）、**Cheat Engine による DLL インジェクション**、すでに実行中のゲームへの注入（Cheat Engine も再起動も不要）のどれかを使います。 |
| **[Proxy Deploy](Proxy-Deploy-ja-JP)** | **Scan Steam**（Steam 以外のゲームには **Scan Drives**）でゲームを検出し、4 種類のプロキシ DLL のどれかを配置します。更新、再配置、削除もできます。まず `version.dll` を試し、読み込まれない場合やゲームがクラッシュする場合は、別のプロキシ（または **Inject into running game…** や CE によるインジェクション）に切り替えます。 |

**オブジェクトグラフの閲覧**

| ページ | 内容 |
|------|----------------|
| **[Object Tree](Object-Tree-ja-JP)** | 名前を持つすべての UObject を表示する、左側の階層です。キーワードで絞り込み、クラスを **Instances** タブに引き継げます。 |
| **[Classes](Classes-ja-JP)** | クラスの一覧のブラウザーです。**Load** でゲームの UClass を読み込み、名前、親クラス、パッケージで絞り込んでから、クラスごとに **inst** / **Walk Class** / **Find Func** に移動します。 |
| **[Class Struct](Class-Struct-ja-JP)** | 1 つのクラスの静的な構造全体です。すべての UPROPERTY のオフセット、型、サイズと、継承のチェーンを表示します。生存中のインスタンスは必要ありません。 |
| **[Instances](Instances-ja-JP)** | クラス名やオブジェクト名でインスタンスを探し、アドレスを貼り付けてオブジェクトを逆引きし、**Locate in GWorld** で実行中のワールドからたどり着けるかを確認します。 |
| **[Live Walker](Live-Walker-ja-JP)** | 中心となるオブジェクトブラウザーです。**Start from GWorld**（または **GameEngine**）から始めてフィールドやポインターをドリルダウンし、値を編集します。動作を変える Options と、Cheat Engine 用のデータの生成方法（**Copy CE XML** と **Copy CE Field** の違い）も説明します。 |
| **[Options & CE Export Options](Options-and-CE-Export-Options-ja-JP)** | ツールバーの **⚙ Options** フライアウト（配列やプレビューの上限、ドリルダウンの深さ、CE の文字列長、検索の深さ）と、Live Walker の **Options** メニュー（*CE Export Options*。説明文の形式、チェーンの折りたたみ、構造体の平坦化、重複の排除）について、各項目の働きを項目ごとに解説します。 |
| **[Related](Related-ja-JP)** | 1 つの起点のオブジェクトから、直接所有している関係（Class / Outer、Controller↔Pawn、コンポーネント、GAS の ASC / AttributeSet）を表示する *補助的な機能* で、🎯 によるターゲットの検出もあります。補助的な機能としての制限も明記しています。 |
| **[Dump Explorer](Dump-Explorer-ja-JP)** | 「Dump All」でエクスポートした `.jsonl` を閲覧する **オフラインのブラウザー** です。1 つのキーワード検索ですべてのクラス、プロパティ、関数、構造体、列挙型を探し、**現在のゲームで生存している** もの（🡒 Jump / 🔍 Instances）とそうでないものに分けて表示します。**Compare…** は、同じゲームの 2 つのダンプの違いを HTML のレポートに書き出します。ゲームに接続していなくても使えます。 |

**検索と分析**

| ページ | 内容 |
|------|----------------|
| **[Value Search](Value-Search-ja-JP)** | 単一の値と複数の値（グループ）のスキャン、条件、**Locate in GWorld** を説明します。さらに、**Native-C** のデータとは何か、なぜゲームにそうしたデータがあるのか、通常のスキャンではなぜ見つからないのかも説明します。 |
| **[Properties](Properties-ja-JP)** | すべてのクラスを対象に、UPROPERTY フィールドを **名前で** 検索します（必要に応じて、構造体やコンテナーの中まで深く探せます）。フィールドの名前が「Health」だとわかっていても、どのクラスが持っているかがわからない場合に使います。 |
| **[Interesting Functions & Properties](Interesting-Funcs-and-Props-ja-JP)** | スコアを付けた候補の一覧がある理由を説明します。何千もの項目を手作業で調べる代わりに、テレポート、ダメージ、所持金に関する関数や、HP、ゴールド、ステータスのプロパティに直接たどり着けます。**Props** ダイアログでは、関数が使うフィールドと、ネイティブ関数の場合は各フィールドへの書き込み箇所を確認できます。 |
| **[Console](Console-ja-JP)** | **UFUNCTION(exec)** のコマンド（開発者が選んで用意したチート機能の入り口）を見つけ出し、ワンクリックで呼び出します。エンジンの `UCheatManager` のチートの多くが Shipping ビルドでは何もしない理由（チートを実行するための、実体のある CheatManager をゲームが作らないため）も説明します。一方、ゲーム固有のコマンドは、それでも動作することがよくあります。 |
| **[Live Funcs](Live-Funcs-ja-JP)** | **動作に基づいて** 関数を見つけます。操作（ショップを開く、ダッシュする）を行ったときにゲームが実際に呼び出した UFunction を記録し、原因となった入り口を上位に順位付けします。何もしない間の記録で、**周期的なタイマー** のコールバックに印を付けることもできます。名前から推測できない場合に使う、Interesting Functions と対になる機能です。試験的な機能を有効にすると、同じ記録で **Call Trace** タブ用の呼び出しトレースも残せます。 |

**実行中のゲームで使うツール**

| ページ | 内容 |
|------|----------------|
| **[Teleport](Teleport-ja-JP)** | 実行中のゲームで使うプレイヤー用ツールキットです。ポーンやカメラのポーズを読み取り、あちこちへ移動し（マーカー、カーソル、座標、向いている方向、保存した **Coordinate Library**）、よく使われるチート（God Mode、Move Speed、Gravity、Super Jump、Gravity Direction、Time Dilation、Debug Camera）を強制できます。Global Pointers → CE symbols と、CE へのエクスポートもあります。一部のカード（Coordinate Library、Fly、See-through など）は試験的な機能です。タブ上部の **Block AI writes** で、すべての AI クライアントによる変更を止められます。各カードには、その機能をほかに誰が保持しているかも表示されます。 |

**Cheat Engine との連携**

| ページ | 内容 |
|------|----------------|
| **[System](System-ja-JP)** | 状態をまとめたダッシュボードです。見つけた **GObjects / GNames / GWorld** のポインター（HEX / ASM / SYM で CE に送れます）、UE のバージョンのバッジと上書き、オブジェクト数、ビルドの一致、AOBMaker の状態、ProcessEvent のセルフテスト、パイプ通信のライブログ、ログフォルダーのメンテナンスを表示します。試験的な機能を有効にするスイッチもここにあります。 |
| **[AOBMaker Integration](AOBMaker-Integration-ja-JP)** | 任意で使う AOBMaker の CE プラグインについてのページです。どの機能が Cheat Engine に直接送り、どの機能が **クリップボードへのコピーに切り替わる** か、どの機能が **AOBMaker 専用** か（HEX / +CE / ASM / SYM、Freeze、補助 Lua の注入、Auto Structure Dissect、Push to CE Structure Dissect、書き込み箇所、Teleport → CE）を説明します。 |

**AI クライアント**

| ページ | 内容 |
|------|----------------|
| **[MCP Server (AI clients)](MCP-Server-ja-JP)** | `UE5DumpUI.exe --mcp` を使って、Claude Code などの AI クライアントが実行中のゲームを読み取れるようにします。UI と並べて使っても、UI の邪魔にはなりません。AI がゲームを変更するのは、ユーザーが承認した場合だけです。登録方法、Claude Code が変更の前に確認する内容、**Block AI writes** で AI を止める方法を説明します。 |

**高度な機能（試験的）**

> これらのタブは試験的な機能で、既定では非表示です。表示するには、**System** タブの一番下にある薄い表示のチェックボックス（ツールヒントは **Enable advanced experimental features**）をオンにします。

| ページ | 内容 |
|------|----------------|
| **[Call Trace](Call-Trace-ja-JP)** | Live Funcs の記録で残した呼び出しトレースを表示します。すべての UFunction の呼び出しを順番に、どの呼び出しがどれを、どのオブジェクトに対して呼び出したかという呼び出しツリーとして示し、選んだ関数の引数とネイティブのコールスタックも表示します。 |
| **[Detect Stats](Detect-Stats-ja-JP)** | ダンプしたメタデータをスコアリングして（必要に応じて、スナップショットの「値が減った」という手がかりでスコアを引き上げて）、プレイヤーの HP / MP / Gold のプロパティを自動で検出し、それぞれを実行中のゲームで確認します。精度の低い候補の一覧です。 |
| **[Snapshot](Snapshot-ja-JP)** | すべてのオブジェクトのすべての数値プロパティをディスクにキャプチャし、2 つのスナップショットの **差分** を取ったり、複数の値を **グループで照合** したりします（「HP↓、MaxHP は変化なし」を探すための、以前のスナップショットと比べる *Compare-with* もあります）。容量の設定（Scope / Type / クォータ / 最大サイズ / 見積もり / 空き容量の安全策）で大規模なゲームでもサイズを抑えられ、**Auto snapshot** でタイマーによるキャプチャもできます。 |
| **[SPC Query](SPC-Query-ja-JP)** | Cheat Engine の「Unknown Initial Value + Increased/Decreased」を、*N* 個のスナップショットに対して行います。一連のスナップショットを通して、値が **方向の連鎖**（Increased / Decreased / Unchanged / Changed）をたどったフィールド（またはフィールドのグループ）を、ゲームの再起動をまたいでも見つけられます。 |
| **[Class Pivot](Class-Pivot-ja-JP)** | 1 つのクラスのインスタンスをキー（`ItemID`、同一性、複合キーの `Team·Slot`）でピボットし、グループごとにフィールドを射影します。キャプチャしたスナップショットや、実行中のゲームの DataTable に対する表計算のような機能です。**🔍 Discover** は、操作の前後で変化した (class, property) を順位付けするので、クラスを推測する必要はありません。 |

> この Wiki は、**Home** を目次として使っています。上の各トピックは、それぞれ独立したページです。

---

## 🔗 その他

- **[Repository README](https://github.com/bbfox0703/UE5CEDumper#readme)** — すべての機能の一覧、スクリーンショット、動作確認済みのゲームの一覧です。
- **[Releases](https://github.com/bbfox0703/UE5CEDumper/releases)** — ビルド済みの Windows x64 版のバイナリです。
- リポジトリ内の **`docs/`** — ロードマップ、ヒント、パイプのプロトコル、エクスポートの形式、技術的なメモです。
