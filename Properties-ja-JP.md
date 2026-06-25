🌐 [English](Properties) · [繁體中文](Properties-zh-TW) · **日本語**

# Properties (Property Search)

## 概要

**Properties** タブは、ロードされている全ての UClasses にわたって、特定の UPROPERTY フィールドを名前で検索します。「Health」「Gold」「Ammo」といったプロパティ名は知っているが、どのクラスが所有しているか不明な場合に使用します。スコアリング/ランキング方式の [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-ja-JP) タブとは異なり、これは大文字小文字を区別しないリテラル名の部分文字列検索で、オプションでタイプフィルタリングができます。

## 基本的なワークフロー

1. **Property name** 入力フィールドにプロパティ名を入力します（例：「Health」「Mana」「Gold」）。部分文字列マッチングは大文字小文字を区別しません。

2. *（オプション）* **Type filter** フィールドでタイプを絞り込みます。プロパティタイプキーワード（例：opt → OptionalProperty、weak → WeakObjectProperty、del → DelegateProperty）の入力を開始します。複数のタイプはコンマで区切ってOR ロジックを使用できます。オートコンプリートは全ての FProperty タイプを提案します。

3. *（オプション）* **Game classes only** をトグルしてエンジンクラス（/Script/Engine/*）を除外し、結果をゲーム固有クラスに限定します。デフォルトではオンです。

4. *（オプション）* **Deep (structs/containers)** をトグルして、ネストされた構造体メンバーと構造体型コンテナ（TArray<FStruct>、TSet<FStruct>、TMap<K,FStruct>）の中を降下します。デフォルトではオフです（高速化）。オンの場合、SaveSlotList[].MsTuneData.GP のように埋もれたフィールドはそのリーフ名で検索可能になります。

5. **Search** をクリックするか、どちらかの入力フィールドで Enter キーを押して、DLL に対してクエリを実行します。ステータスメッセージに結果数とスキャンメトリクスが表示されます。

6. グリッドの結果を参照します。列ヘッダーをクリックしてソートできます。

## クライアント側の結果フィルタ

検索バーの下には **Filter results** フィールドがあります。これは既に取得した結果を DLL ラウンドトリップなしで絞り込みます。高速です。クラス名、プロパティ名、タイプ、またはプレビュー値でも、大文字小文字を区別しない部分文字列マッチで Class / Property / Type / Super / Preview 列を絞り込みるのに最適です。

## 結果グリッドの列

| 列 | 注釈 |
|--------|-------|
| **Class** | このプロパティを宣言または継承するクラス。 |
| **Scope** | 継承バッジ。このクラスに固有の場合は空、子クラスで共有される場合は「+1 inheritor」「+N inheritors」。ホバーで詳細表示（定義クラスパス、エンジン固有またはゲーム固有かどうか）。 |
| **Super** | 親クラス（直接のスーパークラス）。 |
| **Property** | フィールド名。ディープ（ネスト）マッチの場合、ドット記法のパスです（例：`SaveSlotList[].MsTuneData.GP`）。ツールチップで説明されます。単一のクラス絶対オフセットが存在しないため、これらの行では Copy Offset / Freeze が非表示です。 |
| **Type** | FProperty タイプ。コンテナ/構造体の場合、`ArrayProperty [ObjectProperty]` または `StructProperty (FVector)` として表示されます。 |
| **Offset** | 16進数オフセット（ソート可能）。ネストされたパスの場合は非表示です。 |
| **Size** | プロパティのバイトサイズ。 |
| **Preview** | クラスデフォルトオブジェクト（CDO）からのライブ値サンプル。 |
| **Funcs** | バッチ「Find Funcs」結果：このプロパティを参照する UFunction の簡潔な `N · func1, func2` サマリー。**Batch Funcs** ボタンまたは行ごとのインライン **Find Funcs** で入力されるまで空です。 |
| **Actions** | 行ごとのインラインボタン（下記参照）。 |

## 行ごとのアクション

各結果行にボタンバー（右側）があります。

- **Find Funcs**：Xref 参照検索。このフィールドを読み書きする全ての UFunction をリストアップするダイアログを開きます。静的 Kismet バイトコード分析を使用します。遅い（プロパティごとに全ゲーム範囲スキャン）。複数の行に対しては下記のバッチボタンがより効率的です。

- **finder**（Find Instances）：[Instances](Instances-ja-JP) タブに切り替えて、クラス名を事前入力することで、そのクラスの全てのライブオブジェクトを即座にリストアップできます。手動でクラス名をコピーする手間が省けます。

- **Copy Offset** *（ネストされたマッチでは非表示）*：プロパティオフセットを 16進数形式（例：`0x123`）でクリップボードにコピーします。

- **Freeze** *（ネストされたマッチでは非表示、AOBMaker CE プラグインが利用不可の場合は無効）*：所有クラスの**全てのライブインスタンス**にわたってこのプロパティを定数値にロックする CE Auto Assembler スクリプトを生成します（5秒の再スキャンタイマーによってスポーン/デスポーンを自動処理）。数値プリミティブと bool のみサポート。**AOBMaker CE プラグイン**が必要です。利用不可の場合、ツールチップでインストール方法を案内します（DLL を Cheat Engine の `autorun/` フォルダにコピー）。スクリプトはオープンな CE テーブルに挿入されます。それ以上のセットアップは不要です。

## コンテキストメニュー（右クリック）

- **Find functions using this field**：インライン Find Funcs ボタンと同じ。

## バッチ Find Funcs（検索後のオプション）

各行を個別にクリックすることなく、複数の行に対して **Funcs** 列を一度に入力するには：

1. オプションで特定の行を選択します（Ctrl+クリック / Shift+クリック）。選択がない場合、全ての行がスキャンされます。

2. **Batch Funcs** ボタンをクリックします。

3. 行数が 25 を超える場合、各行が全ゲーム範囲バイトコードスイープ（それぞれ数百 ms）をトリガーするため、合計時間が大幅になる可能性があることを警告するダイアログが表示されます。ヒント：最初に少ない行を選択してこれを高速化します。

4. スキャンが進捗指標（**Find Funcs: N/Total scanned...**）と共に実行されます。**Cancel Batch** ボタン（実行中に表示）でいつでもキャンセルできます。

5. 各行の **Funcs** セルが簡潔なサマリーで入力されます。キャッシュされた結果はフィルタ変更後も保持されるため、再フィルタリングで再スキャンはされません。

## オプション永続化

検索設定は `%LOCALAPPDATA%\UE5CEDumper\ui-options.json` に保存されます。

- **GameClassesOnly**：**Game classes only** のトグル状態。
- **DeepSearch**：**Deep (structs/containers)** のトグル状態。

アプリの再起動後も保持されますが、実際の検索テキスト、フィルタテキスト、結果は保持されません（セッションのみ）。

## 重複排除

結果は（定義クラス、プロパティ名、オフセット）でデデュープされます。`AActor` で宣言され数千のサブクラスに継承されるフィールドは、数千の重複ではなく `AActor`（定義クラス）を鍵とした 1 行を発行します。**Scope** バッジは、フィールドを共有するサブクラスの数をヒントします。

## ディープサーチの説明

**Deep (structs/containers)** がオンの場合、検索は次のようにウォークします。

- ネストされた構造体メンバー（例：`FCharacterStats` 構造体フィールド内の `HP`）。
- 構造体型コンテナ要素（例：`TArray<FCharacterStats>` の個々の項目）。
- 構造体型マップ値（例：`TMap<FName, FWeaponStats>` の値側）。

マッチは **Property** 列にドット記法パスで表示されます（例：`WeaponList[].Stats.Damage`）。これらの行には単一のクラス絶対オフセットがないため：
- Copy Offset と Freeze ボタンは非表示です（直接アドレスがありません）。
- **finder** を使用して所有クラスのインスタンスを検索し、[Live-Walker](Live-Walker-ja-JP) または [Value-Search](Value-Search-ja-JP) で掘り下げてネストされた値に到達します。

ディープサーチは高速な浅いサーチより遅いため、デフォルトではオフです。

## 他のタブへのハンドオフ

- **finder ボタン** → [Instances](Instances-ja-JP) タブ（クラス名事前入力）。
- **Find Funcs** → PropertyXrefDialog（モーダル；このタブに留まる）。
- **Batch Funcs** → インライン **Funcs** 列を更新。

## Interesting Funcs and Props との違い

| 側面 | Properties | [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-ja-JP) |
|--------|-----------|-----------|
| **検索方法** | リテラル部分文字列（名前とオプションでタイプ） | スコアリングエンジン：ヒューリスティック（クラスタイプ、フィールドフラグ、名前パターン）でランク |
| **使用事例** | 「プロパティ名は知っているが、どこにある？」 | 「最も可能性の高いプレイヤーstat、インベントリ、移動フィールドを表示してほしい」 |
| **結果フィルタリング** | クライアント側部分文字列のみ | スコアリング駆動カテゴリ（Stats、Inventory、Movement、Combat、Utility） |
| **速度** | 高速（直接名前マッチ） | 遅い（全クラスの全フィールドをスコアリング） |

---

## 関連ページ

- [Home](Home-ja-JP) — 概要と始め方。
- [Instances](Instances-ja-JP) — 特定クラスのライブオブジェクトを検索してリストアップ。
- [Live-Walker](Live-Walker-ja-JP) — リアルタイムでメモリを検査してオブジェクトレイアウトをナビゲート。
- [Value-Search](Value-Search-ja-JP) — コンテンツ（数値、文字列、ベクトルスキャン）で値を検索。
- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-ja-JP) — チート関連関数とプロパティのスコアリング発見。
- [Class-Struct](Class-Struct-ja-JP) — フルフィールドレイアウト付きクラス定義を参照。
- [Object-Tree](Object-Tree-ja-JP) — UObject 階層をナビゲート。

[Quick-Start](Quick-Start-ja-JP) で初回ワークフローも参照、[Proxy-Deploy](Proxy-Deploy-ja-JP) で DLL インジェクションセットアップ、[main README](https://github.com/bbfox0703/UE5CEDumper#readme) も参照してください。
