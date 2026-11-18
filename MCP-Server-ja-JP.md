🌐 [English](MCP-Server) · [繁體中文](MCP-Server-zh-TW) · **日本語**

# MCP Server（AI クライアント）

`UE5DumpUI.exe --mcp` は、UI の実行ファイルを [Model Context Protocol](https://modelcontextprotocol.io)（MCP）サーバーとして動かします。Claude Code や Claude Desktop などの AI クライアントがこのサーバーを起動し、stdin / stdout を通じてやり取りします。これにより AI は、UI で行うのと同じように実行中のゲームを調べられます。オブジェクトを探し、フィールドやクラスのレイアウトを読み取り、ポインターをたどり、値のスキャンを実行できます。

AI はゲームを変更することもできます。ゲームプレイ機能のオン・オフ、プレイヤーのテレポート、メモリへの書き込み、ゲームの関数の呼び出しです。Claude Code は、変更の前にユーザーに確認します。ほかの AI クライアントは、書き込みを許可しない限り読み取りだけを行います。

`--mcp` を付けて起動すると、実行ファイルはウィンドウを開きません。起動と停止は AI クライアントが行います。

> ℹ **AI が変更できるもの。** ゲームプレイのトグル（God Mode、移動、重力の方向、時間の速さ、Debug Camera、マウスカーソル、および試験的な機能の Fly、Keep Foreground、See-through、force field）、指定した座標へのテレポート、メモリ上のデータ（コードや読み取り専用のメモリは対象外です）、ゲームスレッドでの UFunction の呼び出し（一部の種類の呼び出しは拒否されます）です。詳しくは [AI が変更できるもの](#ai-が変更できるもの) を参照してください。

各リリースには、実行ファイルと同じ場所に `MCP-Setup.html` も入っています。以下のセットアップ手順が記載されています。

---

## 必要なもの

- **UE5Dumper DLL を実行しているゲーム**：[Proxy Deploy](Proxy-Deploy-ja-JP) タブからプロキシ DLL として配置するか、UI から注入するか、付属の Cheat Engine テーブルを使って注入します（[Quick Start](Quick-Start-ja-JP) を参照してください）。
- **DLL と同じリリースの `UE5DumpUI.exe`**：古い DLL は、新しいコマンドに「Unknown command」と応答します。2 つのビルドが異なる場合は、`read_status` ツールがそのことを示します。
- **MCP クライアント**：以下の例は Claude Code と Claude Desktop 用です。ローカル（stdio）のサーバーを起動できるクライアントであれば、同じように設定できます。コマンドは `UE5DumpUI.exe`、引数は `--mcp` です。

---

## サーバーの登録

`UE5DumpUI.exe` はフルパスで指定してください。例では `C:\Tools\UE5CEDumper\` を使っています。

### Claude Code

自分のすべてのプロジェクトで使う場合は `--scope user`、現在のプロジェクトだけで使う場合は `--scope local` を指定します。

```bash
claude mcp add --scope user ue5cedumper -- "C:\Tools\UE5CEDumper\UE5DumpUI.exe" --mcp
```

確認するには、`claude mcp list` を実行します。`ue5cedumper ... ✓ Connected` と表示されれば成功です。セッションの中では、`/mcp` でサーバーのツールを確認できます。サーバーを追加する前に始めたセッションからは見えないので、新しいセッションを始めてください。削除するには `claude mcp remove ue5cedumper -s user` を実行します。

### Claude Desktop

`%APPDATA%\Claude\claude_desktop_config.json` にサーバーを追加し、Claude Desktop を再起動します。

```json
{
  "mcpServers": {
    "ue5cedumper": {
      "command": "C:\\Tools\\UE5CEDumper\\UE5DumpUI.exe",
      "args": ["--mcp"]
    }
  }
}
```

### ほかのクライアントは、指定しない限り読み取りだけを行います

クライアントが使えるツールは、クライアントによって異なります。

| クライアント | ツール |
|---|---|
| Claude Code 2.1.246 以降 | 読み取りツール、`scan_start`、書き込みツール、許可（grant）。許可は Claude Code の確認プロンプトで承認します。 |
| 古い Claude Code、またはサーバーが読み取れるバージョンを送らない Claude Code | 読み取りツール、`scan_start`、書き込みツール。許可はなく、書き込みは呼び出しのたびに確認されます。 |
| Claude Desktop とそのほかのすべてのクライアント | 読み取りツールと `scan_start` だけです。 |

ほかのクライアントにも書き込みを許可するには、そのクライアント自身の登録設定に `--writes=any-host` を追加します。

```json
"args": ["--mcp", "--writes=any-host"]
```

> ⚠ **確認をまったく行わないクライアントや、常に許可するように設定したクライアントでは、AI が自分で自分に許可を与えることになります。** 許可のツールとすべての書き込みが、確認なしで実行されます。`--writes=any-host` は、ツールを呼び出すたびに確認するクライアントでだけ使ってください。Claude Agent SDK で作られたアプリケーションは、Claude Code を名乗り、コードの中でツールを承認できます。そのようなアプリケーションは、確認を行わないクライアントとして扱ってください。

`--writes=off` は、Claude Code を含め、すべての書き込みを無効にします。サーバーが受け付けるのは、1 回の `--mcp` と、最大 1 つの `--writes=` の値だけです。ほかの `--writes=` の値やほかの引数を指定すると、サーバーはすぐに停止し、クライアントはサーバーの起動に失敗したと報告します。

---

## Claude Code の権限設定（任意）

Claude Code は、ツールを呼び出すたびに確認します。読み取りだけを行うツールの名前はすべて `read_` で始まるので、Claude Code の `settings.json` に allow ルールを 1 つ追加すれば、これらのツールをすべて確認なしで実行できます。

```json
{ "permissions": { "allow": ["mcp__ue5cedumper__read_*"] } }
```

既定の権限モード（permission mode）では、`scan_start` は引き続き確認します。自動モード（auto mode）では、Claude Code が自分で判断し、確認せずに `scan_start` を実行することがあります。

許可のツールと `write_memory`、`write_invoke`、`write_force_field` は、どの権限モードでも毎回確認します。allow ルールを追加しても、これらの確認は省略されません。

**許可の対象になっている書き込みの確認を省略する（既定の権限モードのみ）。** 既定のモードでは、すでに許可の対象になっている書き込みでも、Claude Code は実行前に確認します。ルールのないツールを呼び出す前には必ず確認するためです。次のルールを追加すると、この確認がなくなります。

```json
{ "permissions": { "allow": ["mcp__ue5cedumper__read_*", "mcp__ue5cedumper__write_*",
  "mcp__ue5cedumper__revoke_grants"] } }
```

許可の対象になっていない書き込みは、引き続きサーバーが拒否します。また、上で挙げた毎回確認するツールは、引き続き確認します。自動モードでは、今のところこのルールを追加しないでください。自動モードでは、書き込みのたびに自動モード自身がユーザーの依頼内容と照らし合わせるので、それがもう 1 段階の確認として働きます。すべてのモードで書き込みのたびに確認するように戻すには、`"ask": ["mcp__ue5cedumper__write_*"]` を追加します。

### サブエージェントにゲームを変更させない（推奨）

AI が起動したサブエージェント（subagent）やワークフローエージェント（workflow agent）は、同じサーバーを呼び出し、メインの会話に与えた許可をそのまま持ちます。サブエージェントの許可の確認プロンプトは、メインの会話のものとまったく同じに見えます。ユーザー単位の `~/.claude/settings.json` に次のフック（hook）を追加すると、これらのエージェントの書き込みと許可を拒否し、読み取りはそのまま通します。フックは実行ファイル自身（`--mcp-agent-guard`）なので、ほかに何もインストールする必要はありません。パスは自分の環境に合わせてください。

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^mcp__ue5cedumper__(write|grant)_.*$",
        "hooks": [{ "type": "command", "command": "\"C:/Tools/UE5CEDumper/UE5DumpUI.exe\" --mcp-agent-guard" }]
      }
    ]
  }
}
```

拒否された呼び出しでは、サブエージェントに次のメッセージが返されます：`UE5CEDumper: a subagent or workflow agent may not change the game. Only the main conversation may, where the user approves each grant; ask it to make the change.`

Claude Code は、セッションの開始時にフックを読み込みます。実行ファイルがそのパスにないと、フックの実行は失敗し、呼び出しはフックなしでそのまま進みます。実行ファイルを移動したら、必ずパスも更新してください。

---

## 使い方

1. DLL を読み込ませた状態でゲームを起動し、ゲームのワールドに入ります。
2. AI にゲームについて質問します。AI は最初に `read_status` を呼び出します。プロキシ DLL で読み込んだゲームでは、オブジェクトのスキャンが済むまでほかのツールは応答しません。AI は `scan_start` でスキャンを開始できます。
3. DLL を実行しているゲームが複数ある場合、AI はゲームを一覧にし（`read_games`）、呼び出しのたびにゲームの pid を指定します。どのゲームを使うかを AI に伝えることもできます。

### UI と併用する

サーバーと UI は別々のプロセスなので、同時に実行できます。AI セッションは、それぞれ自分専用のサーバーを起動します。

- **接続は別々です。** サーバーはそれぞれゲームへの接続を 1 本使い、UI は 2 本使います。DLL は同時に 6 本の接続を処理できます。
- **値のスキャンは別々です。** 値のスキャンは、それを開始した接続に属します。そのため、AI のスキャンがユーザーのスキャンを終了させたり制限したりすることはなく、その逆もありません。
- **ユーザーのスキャンは速度を保ちます。** AI の重い走査（値のスキャン、Find References、検索）はバックグラウンドで実行され、それぞれ空いているスレッドの半分までしか使いません。その間に UI で開始した値のスキャンやスナップショットは、残りの半分を使えます。これには同じリリースの DLL が必要です。
- **共有の状態は変更しません。** ほかのプログラムが使っている状態を変更するコマンドは、サーバーには用意されていません。サーバーがオブジェクトのスキャンを開始するのは、一度もスキャンしていないゲームだけです。
- **ユーザーが保持している機能はユーザーのものです。** UI や Cheat Engine のレコードでオンにした機能を、AI が置き換えたりオフにしたりすることはありません。
- **AI の作業は UI には表示されません。** AI が読み取った内容は、AI 自身の会話にだけ表示されます。

### Block AI writes

すべての AI をまとめて止めるには、[Teleport](Teleport-ja-JP) タブの一番上にある **Block AI writes** をオンにします。ツールヒントには次のように書かれています。

> While ticked, every AI session using UE5DumpUI's MCP server (UE5DumpUI.exe --mcp) is refused every change to the game, and each tick ends every grant an AI was given. An AI can still turn off or reset what it holds. To take back what an AI holds, tick this first, then use the card's OFF or Reset.

ツールヒントの日本語訳：オンの間は、UE5DumpUI の MCP サーバー（UE5DumpUI.exe --mcp）を使うすべての AI セッションについて、ゲームへの変更がすべて拒否されます。また、オンにするたびに、AI に与えたすべての許可が終了します。AI が保持している機能を AI 自身がオフにしたりリセットしたりすることはできます。AI が保持している機能を取り戻すには、先にこのチェックボックスをオンにしてから、カードの OFF または Reset を使ってください。

オンの間は、チェックボックスの下に `AI writes are blocked: AI sessions can read and clean up, but change nothing until you untick this.` という行が表示されます。変更を試みた AI には、ユーザーがこのスイッチをオンにしたこと、そして作業を止めてユーザーに伝えるべきことが通知されます。

Teleport タブの各ゲームプレイ用カードには、その機能をほかに誰が保持（hold）しているかが表示されます（例：`Held by an AI session (pid 1234)`）。カードの **OFF** または **Reset** を押すと、その機能を引き取って終了します。AI に再びオンにされないように、先に **Block AI writes** をオンにしてください。

このスイッチは Windows のユーザーごとの設定です（`%LOCALAPPDATA%\UE5CEDumper\ai-writes.json`）。別のアカウントで SSH 経由で起動したサーバーからは見えません。このファイルを読み取れない場合も、サーバーはすべての変更を拒否します。ウィンドウがスイッチの状態を保存できなかった場合は、ステータス行に `Block AI writes could not be saved, so AI sessions do not see the change and the box shows the switch as it was. Try again.` と表示されます。

### 管理者権限で実行しているゲーム

ゲームが管理者権限で実行されている場合、Windows は管理者権限のないプログラムがそのゲームの名前付きパイプに接続することを拒否します。AI クライアントも管理者権限で起動するか、ゲームを通常どおり起動してください。この状況になると、サーバーがそのことを伝えます。

---

## AI が変更できるもの

この節では、Claude Code 2.1.246 以降の動作を説明します。`--writes=any-host` で登録したほかのクライアントにも同じ許可が与えられますが、ユーザーに確認するかどうかは、そのクライアント自身の設定によって決まります。

### 2 種類のグループ単位の許可（ゲームの実行ごとに 1 回）

**許可**（grant）があると、AI は毎回確認せずに、ある種類の変更を行えます。許可が有効なのは、ゲームの 1 回の**実行**（game run）の間です。つまり、ゲームを起動してから、終了または再起動するまでです。

| 許可のツール | 対象 |
|---|---|
| `grant_god_mode_camera_cursor_time_see_through_foreground` | God Mode、Debug Camera、マウスカーソル、時間の速さ、See-through、Keep Foreground のオン・オフ。 |
| `grant_movement_fly_teleport_may_kill_or_lose_pawn` | 移動（歩行速度、重力、ジャンプ）、重力の方向、Fly の変更と、プレイヤーのテレポート。ポーンが死亡したり、失われたりする可能性があります。 |

Claude Code は、どの権限モードでも許可のたびにユーザーに確認し、その許可の定型文を表示します。例を次に示します。

> The user asked for this. Until this game run or this session ends, the AI may change movement, gravity direction and Fly, and teleport the player. This may kill or lose the pawn; a teleport is not undone.

AI には、ユーザーがそのような変更を依頼した後にだけ許可を求めること、そして先に会話の中で許可の対象を説明することが指示されています。どの許可の対象にもならない書き込みは拒否され、拒否のメッセージには求めるべき許可が示されます。

### 関数 1 つまたはフィールド 1 つの許可（確認は 1 回）

- **関数 1 つ。** `grant_invoke_one_function_any_object_and_args` は、関数名とクラスのフルパスで UFunction を 1 つ指定します。書き方は `read_functions` の表示と同じです（例：`//Script/Engine/Actor` と `SetActorHiddenInGame`）。承認すると、`write_invoke_granted_function` は、その関数を任意のオブジェクトに対して任意の引数で、確認なしで呼び出せます。Blueprint によるオーバーライドや、別のクラスにある同じ名前の関数には、それぞれ別の許可が必要です。サーバーは、次のものについてはこの許可を拒否します。AI がまったく呼び出せない関数（後述）、引数が名前でほかの関数やプロパティを指す関数（名前で指定するタイマー、デリゲート、latent 呼び出し）、FText を受け取る関数、ネットワーク RPC、Blueprint のイベントグラフです。
- **フィールド 1 つ。** `grant_write_field_one_property_every_instance` は、フィールドを 1 つ、そのクラスのフルパスとともに指定します。書き方は `read_class` の表示と同じです（例：`Health` と `//Script/MyGame/MyCharacter`）。承認すると、`write_field` は、そのクラスまたはサブクラスの生存中の任意のインスタンス（ほかのキャラクターや NPC も含みます）で、そのフィールドに型が許す任意の値を、確認なしで書き込めます。対象になるのは数値、bool、列挙型のフィールドだけです。構造体、文字列、オブジェクト参照、コンテナー、静的配列は拒否されます。書き込みのたびに、まずバイト列を読み取って一緒に送るので、その間にゲームやユーザーが値を変更していた場合は上書きされません。サーバーはテンプレートには書き込みません。ここでのテンプレートとは、クラスのデフォルトオブジェクト（CDO、`Default__…`）、そのサブオブジェクト、Blueprint のコンポーネントテンプレートです。テンプレートの内容は、後から生成されるすべてのインスタンスに引き継がれます。

確認プロンプトには、定型文と、関数またはフィールドとそのクラスが表示されます。どちらの許可も、ゲームの今回の実行か AI セッションが終わるまで有効です。

### 毎回確認するもの

`write_memory`、`write_invoke`、`write_force_field` は許可の対象外です。allow ルールの設定にかかわらず、Claude Code はどの権限モードでも呼び出しのたびに確認します。許可のない関数は `write_invoke` で呼び出し、フィールドの許可の対象外のものは `write_memory` で書き込みます。

### 許可が終了するとき

- ゲームが終了または再起動したとき。
- AI セッションが終了したとき、またはサーバーが再接続したとき（Claude Code の `/mcp`）。
- `revoke_grants` を実行したとき。1 種類の許可、1 つの関数やフィールドの許可、またはすべての許可を終了できます。
- **Block AI writes** をオンにしたとき。

同じゲームへのパイプ接続が切れても、許可は残ります。このとき AI が保持していた機能は解放されますが、AI は確認なしで再びそれらを保持できます。`read_grants` は、許可の一覧と、それぞれの許可で通した書き込みの回数を示します。許可を終了しても、保持している機能は解放されません。

### AI の変更の後に残るもの

- **AI セッションの終了時に解放されるもの。** AI のサーバーが終了すると、AI が保持していた機能はオフになり、ユーザーがオンにした機能はそのまま残ります。その瞬間にゲームが止まっている場合（長いロード、デバッガー）、AI の Debug Camera は、ゲームが再び動き出したときにオフになります。ただし、それより先にユーザーがカメラを引き取った場合は除きます。
- **元に戻らないもの。** Fly の速度、キーのプリセット、noclip の設定、テレポート、そして `write_invoke`、`write_invoke_granted_function`、`write_memory`、`write_field` で変更した内容です。
- **後片付けに許可は不要です。** AI 自身がオンにした機能をオフにしたりリセットしたりするのに許可は要らないので、AI はいつでも後片付けができます。AI がオンにしていない機能（ゲーム自体の無敵状態や、ほかのプログラムによる変更）をオフにするのは変更にあたるので、許可が必要です。設定の変更を伴う OFF（Fly の速度、プリセット、noclip）にも許可が必要です。

### すべての変更に適用されるルール

- **ユーザーの設定を上書きしません。** UI、Cheat Engine のレコード、または別の AI セッションがある機能を保持している場合、AI の変更は拒否され、応答には保持者（holder）が示されます。このルールが縛るのは AI だけです。AI が保持している機能は、ユーザーが UI や Cheat Engine のレコードからいつでも変更または終了でき、その後はユーザーのものになります。
- **UI と同じ範囲を使います。** UI の範囲外の値は、範囲内に丸められるのではなく拒否されます。時間の速さは最大 3（ワールド）と 10（ポーン）、歩行速度と重力は 0.1～10 倍、ジャンプは高さの 10%～30 倍、Fly は 50～20000、See-through は 1～10 です。
- **テレポートのマーカーはユーザーのものです。** `write_teleport` は、指定された座標にだけ移動します。マーカーのスロットを読み取ったり、保存したり、消去したりすることはありません。UI の **Recall last** は、引き続き、ユーザー自身が最後に行ったテレポートの前の位置にユーザーを戻します。
- **試験的な機能は UI のスイッチに従います。** UI の試験的な機能がオフの間、Fly、Keep Foreground、See-through、force field は、オンにすることも変更することも拒否されます。このスイッチは、[System](System-ja-JP) タブの一番下にある、ラベルのない薄い色のチェックボックスです。ツールヒントには **Enable advanced experimental features** と表示されます。AI 自身が保持している機能をオフにすることはできます。
- **メモリへの書き込みはデータだけが対象です。** DLL は、どのプログラムに対しても（UI のフィールド編集も含めて）、コード、読み取り専用、ガード、未コミットのメモリへの書き込みを拒否します。AI は読み取ったバイト列を一緒に送ります。その後にユーザー、ゲーム、ほかのプログラムがその内容を変更していた場合、何も書き込まれません。保持中の機能が維持しているフィールドは、その機能によって元に戻されます。
- **呼び出しは割り込みません。** UI、Cheat Engine のレコード、または別の AI セッションからのゲームスレッドでの呼び出しが待機中または実行中の間は、AI の呼び出しは拒否されます。ゲームスレッドが時間内に実行しなかった呼び出しは、キューに残って後で実行されます。ただし、それより先に AI セッションが終了した場合は破棄されます。AI がその呼び出しを再送することはありません。
- **AI が行えない呼び出し。** DLL は次の呼び出しを拒否します。ネットワーク RPC、コンソールコマンド、ゲームの終了や別のレベルへの移動、アクターの破棄やプレイヤーの削除、セーブスロットへの書き込みや削除、Debug Camera 自体の切り替え（`write_debug_camera` を使います）、名前で指定するタイマーやプロパティ設定関数、Blueprint のイベントグラフの入口、latent 呼び出し、レベルのストリーミング、実績・リーダーボード・アプリ内購入の呼び出しです。この一覧は名前で照合します。同じことを別の名前で行うゲームの関数は検出されないので、その場合は確認プロンプトでユーザー自身が判断してください。
- **十分に新しい DLL が必要です。** 古い DLL では、AI の変更がユーザーの設定を上書きしないようにできません。そのため、書き込みツールは古い DLL を拒否し、DLL を更新するように伝えます。

---

## ツール

アドレスは 16 進数の文字列で受け渡しします（`"0x7FF6A1B2C3D0"`）。一覧は小さなページに分けて返されます。AI にとって長すぎる応答はエントリ単位で切り詰められ、省略した量が注記として示されます。

### 読み取りツール

ここにあるツールは読み取りだけを行い、名前は `read_` で始まります（`scan_start` を除きます）。

| 分類 | ツール |
|---|---|
| 開始 | `read_games`（DLL を実行しているゲーム：pid、exe、ウィンドウのタイトル）· `read_status`（エンジンのグローバル変数、UE のバージョン、オブジェクト数、DLL のビルド、スキャンが済んだかどうか。最初に呼び出します）· `scan_start`（まだスキャンしていないゲームでオブジェクトのスキャンを開始します。事前に確認します） |
| オブジェクトの検索 | `read_search_objects` · `read_find_object` · `read_find_instances` · `read_find_live_instance` · `read_object` · `read_find_by_address` · `read_list_classes` |
| レイアウトと値 | `read_class` · `read_functions` · `read_instance` · `read_array` · `read_memory`（最大 4 KB）· `read_datatable_rows` · `read_list_enums` · `read_list_functions` |
| ワールドと関連 | `read_world` · `read_find_refs` · `read_path_from_root` · `read_related` · `read_current_target` |
| 相互参照 | `read_search_properties` · `read_property_xrefs` · `read_function_props` · `read_function_code` · `read_functions_by_class` |
| Cheat Engine | `read_ce_pointer`（オブジェクトやフィールドへの「モジュール + オフセット」のポインター） |
| 値のスキャン | `read_value_scan_begin` · `read_value_scan_refine` · `read_value_scan_results` · `read_value_scan_end`（UPROPERTY のフィールドを対象にした Cheat Engine 風のスキャン） |
| ゲームプレイの状態 | `read_holds`（保持中の各機能：有効かどうかと保持者）· `read_pose` · `read_movement` · `read_time_dilation` · `read_forced_fields` |
| 診断 | `read_pipe_clients`（ゲームのパイプに接続しているプログラム）· `read_offsets` |
| 許可 | `read_grants` |

### 変更するツール

| ツール | 動作 |
|---|---|
| `write_god_mode` | God Mode をオンまたはオフにします。 |
| `write_movement` | 歩行速度、重力スケール、ジャンプを「基準値 × 倍率」に保持するか、リセットします。 |
| `write_gravity_direction` | 重力の方向をあるベクトルに保持するか（UE 5.3 以降）、リセットします。 |
| `write_time_dilation` | ワールドまたはポーンの時間の速さをある値に保持するか、リセットします。 |
| `write_debug_camera` | エンジンの Debug Camera をオンまたはオフにします（CheatManager が必要です）。 |
| `write_mouse_cursor` | ゲームのマウスカーソルを 1 回だけ表示または非表示にします。保持はしません。 |
| `write_fly` | 試験的な機能。Fly のオン・オフと、速度、キーのプリセット、noclip を設定します。 |
| `write_foreground_lock` | 試験的な機能。Keep Foreground をオンまたはオフにします。 |
| `write_see_through` | 試験的な機能。See-through をオンまたはオフにします。 |
| `write_force_field` | 試験的な機能。クラスの生存中のすべてのインスタンスで、bool または数値のフィールドを保持します。毎回確認します。 |
| `write_force_field_reset` | 試験的な機能。AI が保持している force field のジョブを 1 つ解放します。 |
| `write_teleport` | プレイヤーを指定した座標に移動し、移動前のポーズを返します。 |
| `write_memory` | あるアドレスに最大 4 KB のデータを書き込みます。AI が読み取ったときのバイト列がまだそこにある場合だけです。毎回確認します。 |
| `write_invoke` | 生存中のオブジェクトの UFunction をゲームスレッドで呼び出します。引数は名前で指定します。毎回確認します。 |
| `write_invoke_granted_function` | 関数の許可で指定した UFunction を、確認なしで呼び出します。 |
| `write_field` | 生存中のインスタンスの、フィールドの許可で指定したフィールドに、確認なしで書き込みます。 |
| `grant_…`（4 つのツール） | ユーザーに許可を求めます。[AI が変更できるもの](#ai-が変更できるもの) を参照してください。 |
| `revoke_grants` | 許可を終了します。保持している機能は解放しません。 |

---

## SSH 経由で別のコンピューターから使う

MCP クライアントは、ゲームを実行しているコンピューター上のサーバーを、SSH 経由で起動できます。サーバーはそのコンピューター上で動き、ローカルのパイプに接続するので、パイプがネットワークに公開されることはありません。クライアントのコマンドとして次のように登録します（Claude Code の例）。

```bash
claude mcp add --scope user ue5cedumper -- ssh -T user@game-pc "C:\Tools\UE5CEDumper\UE5DumpUI.exe" --mcp
```

- `-T`（端末を割り当てない）は必須です。端末があると、プロトコルのバイト列が変わってしまいます。
- **鍵認証を使ってください。** stdin はプロトコルのやり取りに使うので、SSH はパスワードを尋ねられません。また、SSH は Windows Hello の PIN を受け付けません。Administrators グループのアカウントの場合、Windows OpenSSH の既定の設定では、公開鍵を `C:\ProgramData\ssh\administrators_authorized_keys` から読み取ります。このファイルに書き込めるのは、Administrators と SYSTEM だけにしておく必要があります。
- 管理者の SSH セッションは管理者権限で実行されます。そのため、この方法で起動したサーバーは、管理者権限で実行しているゲームにも接続できます。
- **Block AI writes** は Windows のユーザーごとの設定です。別のアカウントで起動したサーバーからは、このスイッチは見えません。

### ゲームのコンピューターに SSH サーバーを設定する（参考）

> ⚠ **参考情報です。** 以下のコマンドは、Windows 11 に付属する OpenSSH サーバーを有効にする方法の一例です。お使いのコンピューターでは動作しない場合があり、コンピューターごとに調整が必要です（Windows のエディションやポリシーの違い、ファイアウォール、サードパーティ製の SSH サーバーを使う場合など）。SSH サーバーの設定は、このプロジェクトの範囲外です。

管理者として実行したターミナルで、次を実行します。

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

最後の行は、SSH サーバーを Windows と一緒に起動する設定です。必要なときだけ手動で起動する場合は、この行を実行しないでください。

---

## トラブルシューティング

| AI の報告 | 対処 |
|---|---|
| 「No game is running the UE5Dumper DLL」 | プロキシを配置した状態でゲームを起動するか、DLL を注入します。 |
| 「The game is not scanned yet」 | ゲームのワールドに入ります。その後、AI が `scan_start` を呼び出せます。 |
| 「The game's object scan is still running」 | 待ってください。スキャンがオフセットを検証し終えるまで、オブジェクト関連のツールは応答しません。 |
| 「The game's scan finished without finding the object pool (GObjects)」 | UE5DumpUI のウィンドウで **Extra Scan** を実行します。AI からもう一度スキャンしても、それ以上は見つかりません。 |
| 「Several games run the UE5Dumper DLL: pass pid on every call」 | AI が `read_games` から 1 つを選び、呼び出しのたびに指定します。どのゲームかを AI に伝えることもできます。 |
| 「Only an old UE5Dumper DLL's pipe (...) is up」 | ゲームを終了し、[Proxy Deploy](Proxy-Deploy-ja-JP) タブで **Update All** を実行してから、ゲームを再び起動します。 |
| 「Every connection to game N's pipe is taken」 | 接続を使っているプログラムを 1 つ終了します。DLL のログに記録がある場合は、メッセージにそのプログラムが示されます。 |
| 「Windows refused the connection to game N: the game runs as administrator」 | AI クライアントも管理者権限で起動するか、ゲームを通常どおり起動します。管理者アカウントで SSH 経由で起動したサーバーは、管理者権限で実行されます。 |
| 「Windows refused the connection to game N although this server runs elevated」 | 別のプロセスが、そのゲームのパイプ名を先に作成した可能性があります。そのプロセスを終了するか、ゲームを再起動します。 |
| 「... did not answer within N s」 | ゲームが一時停止中かロード中であるか、ゲームの規模が非常に大きいためです。次の呼び出しで再接続します。 |
| 「Not changed: no grant covers this for this game. Call grant_...」 | AI がまずユーザーにその許可を求めます。Claude Code が許可の対象を表示します。 |
| 「... the user turned on "Block AI writes" in the UE5DumpUI window ...」 | ユーザーが AI の書き込みをブロックしています。AI に再びゲームを変更させたいときは、Teleport タブの **Block AI writes** をオフにします。 |
| 「UE5CEDumper: a subagent or workflow agent may not change the game.」 | agent-guard のフックが、サブエージェントの変更を拒否しました。その変更はメインの会話に依頼してください。 |
| 「Not sent: the connection now reaches another game run ...」 | AI の確認から書き込みまでの間に、ゲームが再起動しました。前回の実行で与えた許可は引き継がれません。 |
| 「'...' must be from X to Y」 | 値が、その項目に対する UI の範囲から外れています。 |
| AI に `write_*` ツールがない | 登録設定で `--writes=off` を渡している場合は削除します。そうでない場合、そのクライアントは Claude Code ではありません。そのクライアントの登録設定に `--writes=any-host` を追加します（先に上の警告を読んでください）。古い Claude Code には書き込みツールがありますが許可はなく、書き込みのたびに確認します。許可を使うには Claude Code を更新します。 |
| 「Not changed: ... is held by ...」 | ユーザー（またはメッセージに示されたプログラム）がその機能を保持しています。AI に引き取らせたい場合は、設定した場所で解放します。 |
| 「... is an experimental feature, and the UE5DumpUI window's experimental features are off」 | AI に試験的な機能を使わせたい場合は、UI の試験的な機能をオンにします（System タブの一番下にあるチェックボックス）。 |
| 「The game's DLL is build N, older than M」 | Proxy Deploy タブで **Update All** を実行してゲームを再起動するか、新しい DLL を注入します。 |
| 「Not written: the memory at ... changed since it was read」 | AI が読み取った後に、ユーザー、ゲーム、またはほかのプログラムがそのメモリを変更しました。応答には現在の内容が示されます。 |
| 「Not invoked: ... has a game-thread call still queued or running」 | ユーザーまたはほかのプログラムの呼び出しがまだ実行されていません。それが実行された後なら、AI は再び呼び出せます（`read_holds` に未完了の呼び出しが表示されます）。 |
| 「Not invoked: a game-thread call this server made is still queued or running」 | ゲームスレッドが、AI の前回の呼び出しをまだ実行していません。ゲームが応答するようになると実行され、先に AI セッションが終了した場合は破棄されます。 |
| クライアントにサーバーの起動失敗と表示される | `UE5DumpUI.exe` のパスと、ウイルス対策ソフトがファイルをブロックしていないことを確認します。また、登録設定で `--mcp` と 1 つの `--writes=` の値以外の引数を渡していないことも確認します。 |

サーバーのログは `%LOCALAPPDATA%\UE5CEDumper\Logs\UE5DumpUI\mcp-<date>-<time>-<pid>.log` に書き込まれます。サーバーごとに 1 ファイルです。21 日より古いファイルは削除されます。

---

## 新しいリリースへの更新

AI セッションは、開いている間サーバーを実行し続けます。また、Windows では実行中の exe を置き換えられません。新しい `UE5DumpUI.exe` を古いファイルの上にコピーする前に、AI セッション（または Claude Desktop）を閉じてください。ゲームの DLL も更新します。プロキシの場合は、[Proxy Deploy](Proxy-Deploy-ja-JP) タブで **Update All** を実行し、ゲームを再起動します。実行ファイルを移動した場合は、クライアントの登録設定と agent-guard のフックにあるパスも更新してください。

---

## 関連ページ

- [Teleport](Teleport-ja-JP) — **Block AI writes** のスイッチと、カードの「Held by …」ラベルです。
- [Quick Start](Quick-Start-ja-JP) — DLL をゲームに読み込ませる方法です。
- [Proxy Deploy](Proxy-Deploy-ja-JP) — プロキシ DLL の配置と、更新後の **Update All** です。
- [System](System-ja-JP) — AI の試験的なツールが従う、試験的な機能のスイッチです。
