🌐 [English](Related) · [繁體中文](Related-zh-TW) · **日本語**

# 関連オブジェクト

**The Related tab** は、シードオブジェクトから直接接続される固定の前方所有関係を通じて接続されたオブジェクトを表示します。その Class、Outer、Controller↔Pawn リンク、および所有されたコンポーネント / GAS AbilitySystemComponent / AttributeSet です。これは **helper feature** であり、網羅的なリファレンスグラフではなく、パネルが明示的に収集する関係のみをたどり、すべての逆参照を見つけることはできません。

## 使用する場合

- アクター/オブジェクトのアドレスを持っている場合（[Instances-ja-JP]、[Value-Search-ja-JP]、[Live-Walker-ja-JP]、または CE から取得）、そのコンポーネント、GAS AttributeSet、または Controller/Pawn の相手方など、関連オブジェクトにすばやくジャンプしたい場合。
- 現在ターゲットにしている敵または NPC を自動検出し、そのクラス名を知らずにその関連オブジェクトを検査したい場合。
- **使用しないケース**: 網羅的な「このオブジェクトを参照しているのは誰か」の検索の場合、[Live-Walker-ja-JP] の **Find Refs** を使用してください。値ベースの発見の場合、[Value-Search-ja-JP] または [Instances-ja-JP] を使用してください。完全なグラフトラバーサルの場合、[Live-Walker-ja-JP] の手動ナビゲーションを使用してください。

## ワークフロー

### 1. シードオブジェクトを指定する

**Address** フィールドに UObject アドレス（16進数、例：`0x7FF6AA000000`）を入力するか、[Instances-ja-JP]、[Value-Search-ja-JP]、または [Live-Walker-ja-JP] の **🔗 Related** ボタンをクリックしてアドレスを自動的にハンドオフします。

**Address Hint:** "UObject / actor address (hex) — or hand off from another tab"

### 2. 関連オブジェクトを読み込む

**Load** をクリックするか、アドレスフィールドで Enter キーを押して、シードオブジェクトの関係をスキャンします。

パネルに表示されるもの：
- 現在のクラス名（ティール色のテキスト、読み込み後は「Self」行から取得）
- スキャン中のプログレスバー
- ステータステキスト（例：「5 related object(s).」）

### 3. （オプション）現在のターゲットを自動検出する

**🎯 Detect target** をクリックして、DLL がプレイヤーが現在ターゲットにしているアクターを推測します。ヒューリスティック：

- プレイヤーチェーン（GWorld → LocalPlayer → PlayerController → Pawn）をたどります
- 候補を正のキーワード（「Enemy」、「Target」、「Creature」）、is-Actor/is-Pawn 構造的ゲート、負のキーワード（「ViewTarget」、「Owner」、「Camera」）でスコア付けします
- スコアが明らかに勝つ場合（ランナーアップより 20 ポイント以上）、最上位の候補を `resolved: true` で返します
- 自動選択が間違っている場合、ユーザーがクリックできるように弱い候補を「グレー表示された推測」として表示します

候補は **Load** ボタンの下のリストボックスに表示されます（最高位優先）。候補をクリックすると、下のグリッドに読み込まれます。

**Tooltip:** "Auto-detect the actor the player is currently targeting (GWorld → PlayerController → Pawn → target field) and load its related objects — no class-name guessing"

## 関連オブジェクトグリッド

テーブルは関連オブジェクトあたり 1 行を表示します：

| Column | Description |
|--------|---|
| **Relation** | 関係のタイプ：`Self`、`Class`、`Outer`、`Controller`、`Pawn`、`AbilitySystem (ASC)`、`AttributeSet`、`Owned Component`、`Owned Object` |
| **Object** | 表示ラベル（Name : ClassName、またはどちらか空でない方） |
| **Field** | 親オブジェクト上のこのポイントへのフィールド/パス（Self/Class/Outer では空、既知の場合はオフセットヒント表示、例：`AbilitySystem @ 0x2A8`） |
| **Address** | このオブジェクトの 16 進数アドレス |
| **Action buttons** (右端) | 行ごとに 5 つのクイックアクセスボタン（下の [Row Actions](#row-actions) を参照） |

### 関係の種類

- **Self** — シードオブジェクト自体（開始点）
- **Class** — オブジェクトの UClass 定義
- **Outer** — オブジェクトの Outer（UE 階層内のコンテナー/所有者）
- **Controller** — Pawn の場合：制御する PlayerController / AIController
- **Pawn** — Controller の場合：制御される Pawn
- **AbilitySystem (ASC)** — 所有される AbilitySystemComponent（GAS ゲームのみ）、深さ 1 で到達
- **AttributeSet** — ASC にアタッチされた属性、深さ 2～3 で到達（ASC が統計コンポーネントの後ろにネストされている場合）
- **Owned Component** — シードによって直接所有される UActorComponent（深さ 1）
- **Owned Object** — 限定ウォークで発見された他の所有されたサブオブジェクト（深さ 1～3）

パネルは **Outer-chain ownership test** を使用して深さ 3 までウォークします。Outer チェーンがシードにトレースバックされるサブオブジェクトのみが含まれます。

## 行アクション

各行には 5 つのボタンがあります（左から右）：

| Button | Tooltip / Action |
|--------|---|
| **🌍** (Locate in GWorld) | GWorld から下へこのオブジェクトまでの最短ポインターパスを見つけ、[Live-Walker-ja-JP] に表示します。ワールドアクター（ポーン、敵、アイテム）に便利です。 |
| **⚙** (Locate in GameEngine) | ライブの UGameEngine からこのオブジェクトまでの最短ポインターパスを見つけます。GWorld グラフが到達できないエンジンレイヤーオブジェクト（GameInstance、LocalPlayer、エンジンサブシステム）に到達します。ワールド以外のオブジェクトの場合、**Locate in GWorld** の代わりにこれを使用してください。 |
| **Live** (Open in Live Walker) | [Live-Walker-ja-JP] タブでこのオブジェクトに直接ジャンプして、フィールドバイフィールドの検査とドリルダウンを実行します。 |
| **finder** (Find Instances) | [Instances-ja-JP] タブを開き、このオブジェクトのクラスのすべてのライブインスタンスを検索します。 |
| **Addr** (Copy Address) | このオブジェクトのアドレスをクリップボードにコピーしてステータスメッセージを表示します。 |

## 列とソート

列ヘッダー（**Relation**、**Object**、**Address**）をクリックしてその列でソートします。もう一度クリックして順序を逆にします。**Field** 列はソート不可（可変長メタデータ）です。

## ハンドオフとワークフロー統合

### 他のタブ → Related

- **[Instances-ja-JP]:** 行を選択して、🔗 **Related** ボタンをクリック → オブジェクトのアドレスが Related タブにハンドオフされ、自動的に読み込まれます。
- **[Value-Search-ja-JP]:** ヒット行で、🔗 **Related** ボタンをクリック → 値のフィールドではなく所有オブジェクトが読み込まれます。
- **[Live-Walker-ja-JP]:** ポインターまたはオブジェクト行を選択して、🔗 **Related** ボタンをクリック → ターゲットオブジェクトが読み込まれます。

### Related → 他のタブ（行ボタン経由）

- **Locate in GWorld / GameEngine:** 結果は [Live-Walker-ja-JP] にパンくずパスとして表示されます（クリック時が最新）。
- **Open in Live Walker:** [Live-Walker-ja-JP] タブに切り替わり、オブジェクトが表示されます。
- **Find Instances:** [Instances-ja-JP] タブに切り替わり、クラス名が事前入力され、検索が実行されます。
- **Copy Address:** アドレスがクリップボードにコピーされ、ステータステキストがアクションを確認します。

## 見つからないもの

このパネルは **intentionally limited** で、前方所有関係のみです：

- **逆参照なし:** シードを指す *すべての* オブジェクトを見つけません。そのために [Live-Walker-ja-JP] の **Find Refs** を使用してください。
- **弱/ソフトポインターなし:** 弱いポインター、ソフトオブジェクトポインター、遅延ポインターはトラバースされません（強い所有リンクのみ）。
- **任意のグラフトラバーサルなし:** 所有されていないフィールド（例：異なるアクターを指すポーンの Target フィールド）にはウォークしません。代わりに [Live-Walker-ja-JP] 手動ドリルダウンを使用してください。
- **シードに依存:** パネルには開始するオブジェクトアドレスが必要です。ゲーム内のすべてのオブジェクトを列挙することはできません。最初に [Instances-ja-JP] または [Value-Search-ja-JP] を使用してシードを発見してください。
- **ヒューリスティックターゲット検出:** 🎯 **Detect target** 機能はキーワードスコアリングと構造ヒューリスティックを使用します。これは間違ったアクターを選ぶ可能性があります（例：真のターゲットとキーワードを共有する NPC）。失敗した場合、[Instances-ja-JP]（クラス名を検索）または [Live-Walker-ja-JP] 手動ナビゲーションにフォールバックしてください。

## 例：AttributeSets を持つ GAS アクター

敵アクター `BP_Enemy_C_0` がアドレス `0x7FF6AA000000` の場合：

1. アドレスを入力して **Load** をクリック
2. 行が表示されます：
   - **Self:** `BP_Enemy_C_0` @ `0x7FF6AA000000`
   - **Class:** `BP_Enemy_C` @ `0x7FF6BB000000`
   - **Outer:** `PersistentLevel`（またはレベル）
   - **Owned Component:** Health component @ `0x7FF6CC000000`
   - **AbilitySystem (ASC):** `AbilitySystem` @ `0x7FF6DD000000`（フィールド @ offset 0x2A8）
   - **AttributeSet:** `HealthAttributeSet` @ `0x7FF6EE000000`（ASC が所有）

3. AttributeSet 行の **Live** ボタンをクリック → [Live-Walker-ja-JP] が開き、そのフィールド（MaxHealth、CurrentHealth など）が表示されます
4. AbilitySystem 行の **⚙** ボタンをクリック → [Live-Walker-ja-JP] が GameEngine から ASC へのパスを見つけます

## 制限事項とエッジケース

- **オフライン / ライブでないオブジェクト:** アドレスがライブ（割り当て済み）の UObject ではない場合、ステータスは「No related objects found (is the address a live UObject?).」を表示します。
- **Corrupt Outer chain:** オブジェクトの Outer ポインターが無効であるか、解放されたメモリを指している場合、ウォークが早期に停止する可能性があります。
- **GAS が使用されない:** GAS を使用していないゲームでは、AbilitySystem / AttributeSet 行は表示されません（ウォークはスキップします）。
- **ディープネスティング（深さ 3 キャップ）:** ゲームがコンポーネントを 3 レベルより深くネストする場合、それらに到達できません。

## 関連項目

- [Live-Walker-ja-JP](Live-Walker-ja-JP) — フィールドバイフィールドの検査、ポインタードリルダウン、パス検索、および **Find Refs**
- [Instances-ja-JP](Instances-ja-JP) — クラスベースのオブジェクト発見（フィルターと検索付き）
- [Value-Search-ja-JP](Value-Search-ja-JP) — 値駆動型検索（グループモードとディープコンテナースキャン付き）
- [Object-Tree-ja-JP](Object-Tree-ja-JP) — 完全なクラス/オブジェクト階層ブラウズ
