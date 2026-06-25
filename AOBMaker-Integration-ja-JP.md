🌐 [English](AOBMaker-Integration) · [繁體中文](AOBMaker-Integration-zh-TW) · **日本語**

# AOBMaker統合

[AOBMaker](https://opencheattables.com/viewtopic.php?t=1788)はCheat Engineの**オプション**DLLプラグインです。ロードされると、UE5CEDumperはCheat Engineを直接制御できます。メモリビューアをアドレスにジャンプさせたり、型付きアドレスリストレコードを追加したり、シンボルを登録したり、Auto Assembler/ヘルパースクリプトをオープンテーブルに注入したりできます。コピペに頼る必要がなくなります。

これは**純粋な機能拡張**です。UE5CEDumperのすべてのコア機能はこのプラグインなしで動作します。一部の機能は、AOBMakerがない場合に*クリップボードにフォールバック*するだけですが、少数の機能は*AOBMaker専用*で、自動的に無効になります。

> これはメインのゲームリンクとは**独立した**接続です。UE5CEDumperはゲームの注入DLLと`\\.\pipe\UE5DumpBfx`経由で通信し、AOBMakerプラグインと`\\.\pipe\AOBMakerCEBridge`経由で通信します。ツールバーの「接続」はゲームDLLを指します。AOBMakerチップ（下記）は独立しています。

## AOBMakerの接続

1. AOBMakerをダウンロード（登録が必要）: https://opencheattables.com/viewtopic.php?t=1788
2. （オプション）DLLをCheat Engineの`autorun/`フォルダにコピーしてCheat Engineを再起動します。
3. CEプラグイン設定でDLLをCEプラグインとして追加します。
4. Cheat Engineをアタッチした状態でゲームを実行します。UE5CEDumperはブリッジを自動プローブします。

トップツールバーのステータスチップは**AOBMaker · Connected**（プラグインに到達可能）または**AOBMaker · Offline**を表示し、**⟳**ボタンで再プローブできます。ナビゲーション/レコードボタンは使用するたびに再プローブするため、チップはひとめで確認するための指標に過ぎません。手動でリフレッシュする必要はありません。

---

## フォールバック付きの機能

これらはAOBMakerが接続されているかどうかに関わらず動作します。**接続時 → Cheat Engineに直接注入。オフライン時 → クリップボードにコピーして貼り付け**できます。これらはすべてCheat Engine **Auto Assembler (AA)** スクリプトを生成します。

| ページ | 機能 | AOBMaker使用時 | なし（フォールバック） |
|------|---------|---------------|--------------------|
| [Live Walker](Live-Walker-ja-JP) | **Copy CE AA Script**（オブジェクト情報ヘッダーの**AA**ボタン） | 現在のオブジェクトアドレスを登録するAAスクリプトはCEのテーブルに注入されます | クリップボードにコピーされます |
| [Console](Console-ja-JP) | execコマンドの**Copy AA Script (Baked)**（**AA(B)**）とDebug Cameraの**Copy CE Script** | 完全自己完結型のAAスクリプトはCEに注入されます | クリップボードにコピーされます |
| [Interesting Functions & Properties](Interesting-Funcs-and-Props-ja-JP) | 関数の**Copy AA Script (Baked)**（**AA(B)**）（Baked Invoke） | invoke AAスクリプトはCEに注入されます | クリップボードにコピーされます。*「AOBMakerプラグインが見つかりません — AAスクリプトエクスポートはクリップボードにフォールバックします」*というバナーが表示されます |

---

## AOBMaker専用機能（フォールバックなし）

これらは**AOBMakerを必須**とします。「Cheat Engine UIを駆動する」に対するクリップボード相当物はありません。プラグインがなければボタンは無効になるか、アクション実行時に*「AOBMakerが接続されていません — プラグインをロードしたCEを開いてください」*と報告されます。AOBMaker以外の代替案がある場合は、注記されます。

### [Live Walker](Live-Walker-ja-JP)

| 機能 | AOBMakerが必要な理由… | なし |
|---------|--------------------|-----------|
| **HEX**（フィールド、ポインタターゲット、現在のオブジェクト、または**Outer**） | Cheat Engineの**Memory Viewer** hexペインをそのアドレスにジャンプさせます | ボタンは何もしない/無効化 |
| **+CE**（フィールド、マルチセレクトバッチ、またはポインタターゲット） | アドレスを1クリックでCEの**address list**に型付きメモリレコードとして追加します | ステータスが「AOBMaker not connected」と表示されます。何も追加されません。（代わりに**Copy CE XML**/**Copy CE Field**を使用して同じデータをクリップボードに取得できます） |

### System タブ

**System**タブ（グローバルポインタ）はエンジングローバルをCEダイレクトナビゲーション露出します。

| 機能 | AOBMakerが必要な理由… |
|---------|--------------------|
| **HEX**（GObjects / GNames / GWorld） | Memory Viewerをそのグローバルのアドレスにジャンプさせます |
| **ASM**（GObjects / GNames / GWorld） | **disassembler**をAOBスキャンヒット命令にジャンプさせます。そのグローバルを参照します |
| **SYM**（GWorld） | GWorldをAOBスキャン経由の永続CEシンボルとして登録するAAスクリプトを生成します（再起動時も有効） |

### [Properties](Properties-ja-JP)

| 機能 | AOBMakerが必要な理由… | なし |
|---------|--------------------|-----------|
| **Freeze** | プロパティをそのクラスの**すべてのライブインスタンス**全体でロックし、オープンCEテーブルに注入するAAスクリプトを構築します | ボタンは**無効化**されます。ツールチップはプラグインのインストール方法を説明しています |

### Tools メニュー

| 機能 | AOBMakerが必要な理由… | なし |
|---------|--------------------|-----------|
| **Inject Helper into Current CE Table** | `ue5_invoke_helper.lua`をオープン`.CT`に埋め込み、Baked Invokeスクリプトが実行可能にします | **Export … Helper Lua File**を使用してヘルパーをディスクに保存し、手動でCEに追加します |
| **Inject Freeze Helper into Current CE Table** | `ue5_freeze_helper.lua`をオープン`.CT`に埋め込み、Freezeレコードを機能させます | 対応する**Export … Freeze Helper**を使用して保存し、手動で追加します |

### Teleport タブ

| 機能 | AOBMakerが必要な理由… | なし |
|---------|--------------------|-----------|
| **Add action records to CE** | すべてのテレポートアクションスクリプト（Save/Recall pose、BugItGo、To cursor、TP facing、TP to coords、Cursor ON/OFF、Clear markers、…）をCEのaddress listに直接プッシュします | **Save .CT**を使用して同じアクションを`.CT`ファイルに書き込み、CEで開きます |

---

## 仕組み（簡潔に）

ブリッジはnewline不要のJSONメッセージ（長さプレフィックス付き）をプラグインに送信します: `NavigateHexView`（HEX）、`NavigateDisassembler`（ASM）、`CreateAAScript`（AA / SYM / Freeze / Teleport）、および`CreateSymbolScript`。テーブルファイルはヘルパーLuaメニュー項目を注入します。リクエストごとに再接続し、使用時に可用性を再チェックするため、Cheat Engineをクローズまたは再度開くことはグレースフルに処理されます。ツールバーチップはボタンが押される次回、または**⟳**をクリックすると更新されるだけです。

---

## 関連

- [Live Walker](Live-Walker-ja-JP) — **AA** / **HEX** / **+CE**ボタン
- [Properties](Properties-ja-JP) — **Freeze**ボタン
- [Console](Console-ja-JP) — Baked Invoke **AA(B)** + Debug Camera
- [Interesting Functions & Properties](Interesting-Funcs-and-Props-ja-JP) — Baked Invoke **AA(B)**
- [Quick Start](Quick-Start-ja-JP)
