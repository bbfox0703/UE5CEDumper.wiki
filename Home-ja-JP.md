🌐 [English](Home) · [繁體中文](Home-zh-TW) · **日本語**

# UE5CEDumper Wiki

**UE5CEDumper** は、C++ DLL + Cheat Engine Lua ブリッジの **Unreal Engine ダンパー** です。**UE4 (4.18+)** および **UE5 (5.0 – 5.8)** に対応しており、グローバルエンジンポインタ（GObjects / GNames / GWorld）を特定し、ライブの `UObject` / `UStruct` 階層を歩行してから、Avalonia GUI にすべてをストリーミングして、ブラウジング、インスタンス検索、および Cheat Engine エクスポートに対応しています。オフセットは **動的に** 発見されます（ハードコードされることはなく）ため、新しいゲームやエンジンマイナーバージョンは通常、変更なしで動作します。

> 📌 **この Wiki は build 1720 時点のドキュメントです。** 以降のビルドで追加・変更される機能には必ずしも追従しません。

---

## 📖 ページ一覧

**始める**

| ページ | 内容 |
|------|----------------|
| **[クイックスタート: インストール & 実行](Quick-Start-ja-JP)** | UE5CEDumper をゲームに導入し、ライブデータを確認します。**Proxy DLL** 経由（Cheat Engine なし、推奨）または **Cheat Engine DLL インジェクション** 経由。 |
| **[Proxy Deploy](Proxy-Deploy-ja-JP)** | **Scan Steam** を使用してゲームを検出し、プロキシ DLL をデプロイします。更新/再デプロイ；まず `version.dll` を試し、読み込まれない場合またはゲームがクラッシュした場合は別のプロキシまたは CE インジェクションにフォールバック。 |

**オブジェクトグラフの閲覧**

| ページ | 内容 |
|------|----------------|
| **[Object Tree](Object-Tree-ja-JP)** | 名前付きの全 UObject の左側階層；キーワードフィルター；クラスを **Instances** タブに渡します。 |
| **[Classes](Classes-ja-JP)** | クラスリストブラウザー — ゲームの UClass を **Load** してから、名前/スーパー/パッケージでフィルタリングして、クラスごとに **inst** / **Walk Class** / **Find Func** にジャンプ。 |
| **[Class Struct](Class-Struct-ja-JP)** | 1 つのクラスの完全な静的レイアウト — 各 UPROPERTY のオフセット、タイプ、サイズ、および継承チェーン — ライブインスタンス不要。 |
| **[Instances](Instances-ja-JP)** | クラス/オブジェクト名でクラスを検索、アドレスを貼り付けてオブジェクトを逆ルックアップ、**Locate in GWorld** でライブワールドで到達可能かどうかを確認。 |
| **[Live Walker](Live-Walker-ja-JP)** | コアブラウザー — **Start from GWorld**、フィールド/ポインタにドリルダウン、動作を変更するオプション、および Cheat Engine データの生成方法（**Copy CE XML** vs **Copy CE Field**）。 |
| **[Related](Related-ja-JP)** | 1 つのシードオブジェクトからその直接所有関係（クラス/アウター、Controller↔Pawn、コンポーネント、GAS ASC/AttributeSet）+ 🎯 ターゲット検出を表示するヘルパー — その補助的な制限も明示。 |

**検索 & 分析**

| ページ | 内容 |
|------|----------------|
| **[Value Search](Value-Search-ja-JP)** | 単一および複数値（グループ）スキャン、条件、**Locate in GWorld** — さらに **Native-C** データとは何か、ゲームが持つ理由、通常のスキャンで見つけられない理由。 |
| **[Properties](Properties-ja-JP)** | すべてのクラス全体で UPROPERTY フィールドを **名前で** 検索（オプションで深いスタラクト/コンテナ下降付き） — "Health" という名前のフィールドは知っているが、どのクラスが所有しているかわからない場合。 |
| **[興味深い関数とプロパティ](Interesting-Funcs-and-Props-ja-JP)** | スコア付き候補リストが存在する理由 — 数千のクラスを手動でスキャンする代わりに、テレポート/ダメージ/お金関数と HP/ゴールド/ステータスプロパティに直接ジャンプ。 |
| **[Console](Console-ja-JP)** | **UFUNCTION(exec)** コマンド（開発キュレーティングされたチートサーフェス）を発見してワンクリック実行 — および、ほとんどのエンジン `UCheatManager` チートがシッピングビルドで何もしない理由（本文がコンパイルアウト）は、ゲーム固有のチートはしばしば機能する。 |

**Cheat Engine 統合**

| ページ | 内容 |
|------|----------------|
| **[AOBMaker Integration](AOBMaker-Integration-ja-JP)** | オプションの AOBMaker CE プラグイン — どの機能が Cheat Engine に直接プッシュされるか対 **クリップボードにフォールバック**、および、どの機能が **AOBMaker のみ** （HEX/+CE/ASM/SYM、Freeze、ヘルパー Lua インジェクト、Teleport→CE）。 |

> この Wiki は **Home** をインデックスとして使用しています。上記の各トピックは独自のページです。

---

## 🔗 詳細

- **[リポジトリ README](https://github.com/bbfox0703/UE5CEDumper#readme)** — 完全な機能リスト、スクリーンショット、テスト済みゲーム一覧。
- **[Releases](https://github.com/bbfox0703/UE5CEDumper/releases)** — プリビルド Windows x64 バイナリ。
- リポジトリ内 **`docs/`** — ロードマップ、ヒント、パイププロトコル、エクスポート形式、技術的ノート。
