🌐 [English](Related) · [繁體中文](Related-zh-TW) · **日本語**

# Related

**Related タブ** は、起点のオブジェクトから、決まった種類の前方向の関係（起点から指している関係で、起点を指している関係は含みません）で直接つながっているオブジェクトを表示します。対象は、そのオブジェクトの Class、Outer、Controller↔Pawn のつながり、所有しているコンポーネント / GAS の AbilitySystemComponent / AttributeSet です。これは **補助的な機能** で、すべての参照を網羅したグラフではありません。パネルが明示的に集める関係だけをたどり、逆方向の参照をすべて見つけることは **しません**。

## 使う場面

- アクターやオブジェクトのアドレス（[Instances](Instances-ja-JP)、[Value-Search](Value-Search-ja-JP)、[Live-Walker](Live-Walker-ja-JP)、[Object-Tree](Object-Tree-ja-JP)、CE で得たもの）があり、そのコンポーネント、GAS の AttributeSet、対になる Controller / Pawn などの関連するオブジェクトにすぐ移動したい場合。
- 現在狙っている敵や NPC を自動で検出し、クラス名を知らなくても、その関連オブジェクトを調べたい場合。
- **使わない場面**：「このオブジェクトを参照しているのはどれか」を網羅的に調べるには、[Live-Walker](Live-Walker-ja-JP) の **Find Refs** を使います。値から探すには [Value-Search](Value-Search-ja-JP) か [Instances](Instances-ja-JP) を、グラフ全体をたどるには [Live-Walker](Live-Walker-ja-JP) での手動の移動を使います。

## 使い方

### 1. 起点のオブジェクトを指定する

アドレス欄に UObject のアドレス（16 進。例：`0x7FF6AA000000`）を入力するか、ほかのタブからアドレスを引き渡します（[引き渡し](#ほかのタブから-related-へ) を参照）。引き渡した場合は、Related タブが開いて自動で読み込みます。

**アドレス欄のヒント**：「UObject / actor address (hex) — or hand off from another tab」

### 2. 関連するオブジェクトを読み込む

**Load** をクリックする（またはアドレス欄で Enter キーを押す）と、起点のオブジェクトの関係をスキャンします。

パネルには次の内容が表示されます。
- 現在のクラス名（青緑色の文字。読み込み後に「Self」の行から取得します）。
- スキャン中の進行状況バー。
- ステータスの文字列（例：「5 related object(s).」）。

途中で処理を打ち切った場合は、そのことと理由がステータスに表示されます。たとえば「⚠ Not the whole graph: it ran out of its 8 s time budget, so owned objects past that point were not examined.」です。ほかの原因には、一覧の 128 行の上限、所有するサブオブジェクトの 128 個の上限、非常に大きなコンテナー（たどったポインターが 20 万個）、キャンセルがあります。

### 3. （任意）現在の標的を自動で検出する

**🎯 Detect target** をクリックすると、プレイヤーが現在狙っているアクターを DLL が推測します。推測の方法は次のとおりです。

- プレイヤーのチェーン（GWorld → PlayerController → Pawn）をたどります。
- PlayerController、Pawn、それらのコンポーネントが持つオブジェクトポインターを調べます（プレイヤー自身の Controller と Pawn は候補に含めません）。Actor ではないものを指すポインターは、大きく減点します。
- 各候補を、それを指している **フィールドの名前** で採点します。「Target」「Focus」「LockOn」「Enemy」「Hostile」「CurrentTarget」のようなキーワードは加点し、「ViewTarget」「Owner」「Camera」「Controller」のようなキーワードは減点します。さらに、構造上の条件（Pawn かどうか、Actor かどうか）も加味します。
- 最上位の候補がはっきり勝っている場合（2 位より 20 点以上高いか、候補が 1 つだけの場合）に限り、その候補を自動で選んでグリッドに読み込みます。
- そうでない場合は、有力な候補を一覧表示するだけで（「No clear current target (multiple / weak candidates). Showing best guesses — click one to inspect; verify before trusting.」）、どれも読み込みません。

候補（最大 8 個）は、ステータス行の下の **Target candidates (best first — click one to inspect):** という見出しの一覧に、スコアとともに表示されます。候補をクリックすると、下のグリッドに読み込みます。検出に失敗した場合は、どこで検出が止まったか（ワールドがない、PlayerController がない、Pawn がない、標的らしい参照がない）もステータス行に表示されます。

**ツールヒント**：「Auto-detect the actor the player is currently targeting (GWorld → PlayerController → Pawn → target field) and load its related objects — no class-name guessing」

## 関連オブジェクトのグリッド

表には、関連するオブジェクトが 1 行に 1 つずつ表示されます。

| 列 | 説明 |
|--------|---|
| **Relation** | 関係の種類です。`Self`、`Class`、`Outer`、`Controller`、`Pawn`、`AbilitySystem (ASC)`、`AttributeSet`、`Owned Component`、`Owned Object` のどれかです。 |
| **Object** | 表示用のラベルです（Name : ClassName。どちらかが空の場合は、空でない方）。 |
| **Field** | 親のオブジェクトでこのオブジェクトを指しているフィールドや経路です。Self / Class / Outer では空です。オフセットがわかっている場合はその手がかりを表示し（例：`AbilitySystem @ 0x2A8`）、コンテナーの要素では代わりにインデックスを表示します（例：`SpawnedAttributes[0]`）。 |
| **Address** | このオブジェクトのアドレス（16 進）です。 |
| **操作ボタン**（右端） | 行ごとに 6 つのクイックアクセス用のボタンがあります（後述の [行ごとの操作](#行ごとの操作) を参照）。 |

### 関係の種類

- **Self** — 起点のオブジェクト自体（出発点）です。
- **Class** — オブジェクトの UClass の定義です。
- **Outer** — オブジェクトの Outer（UE の階層でのコンテナーや所有者）です。
- **Controller** — Pawn の場合に、それを操作している PlayerController / AIController です（リフレクション情報にある `Controller` フィールドから読み取ります）。
- **Pawn** — Controller の場合に、それが操作している Pawn です（`AcknowledgedPawn` フィールド、または `Pawn` フィールド）。
- **AbilitySystem (ASC)** — 所有している AbilitySystemComponent です（GAS を使うゲームだけ）。
- **AttributeSet** — ASC に付属する属性です。深さ 2～3 でたどり着きます（ASC がステータス用のコンポーネントの奥にある場合に備えています）。
- **Owned Component** — 所有しているサブオブジェクトのうち、クラス名に「Component」を含むものです。
- **Owned Object** — 所有しているその他のサブオブジェクトです。

所有関係の行は、深さ 3 までに制限した探索で得たものです。この探索は、オブジェクトポインター（直接のフィールドと、オブジェクトの配列 / セット / マップ）をたどり、**Outer チェーンによる所有関係のテスト**（Outer のチェーンをたどると起点に戻ること）に合格したサブオブジェクトだけを残します。上のラベルはクラス名をもとに付けたもので、探索自体は構造だけに基づいて行います。

## 行ごとの操作

各行には、6 つのボタンが左から順に並んでいます。

| ボタン | ツールヒント / 動作 |
|--------|---|
| **🌍**（Locate in GWorld） | GWorld からこのオブジェクトまでの最短のポインター経路を探し、[Live-Walker](Live-Walker-ja-JP) に表示します。ワールドにあるアクター（Pawn、敵、アイテム）に便利です。 |
| **⚙**（Locate in GameEngine） | 実行中の UGameEngine からこのオブジェクトまでの最短のポインター経路を探します。GWorld のグラフからは届かないエンジン層のオブジェクト（GameInstance、LocalPlayer、エンジンのサブシステム）に届きますが、ワールドにあるアクターの大半には届きません。ワールドに属さないオブジェクトには、Locate in GWorld の代わりにこちらを使います。 |
| **Live**（Open in Live Walker） | [Live-Walker](Live-Walker-ja-JP) タブでこのオブジェクトに直接移動し、フィールドを 1 つずつ調べたり、ドリルダウンしたりできるようにします。 |
| **finder**（Find Instances） | [Instances](Instances-ja-JP) タブを開き、このオブジェクトのクラスの生存中のインスタンスをすべて検索します。 |
| **Addr**（Copy Address） | このオブジェクトのアドレスをクリップボードにコピーし、ステータスにメッセージを表示します。 |
| **HEX** | このオブジェクトを Cheat Engine の 16 進表示に表示します。Cheat Engine の表示がどこに移動したか、または移動しなかった理由がステータスに表示されます。[AOBMaker](AOBMaker-Integration-ja-JP) の Cheat Engine プラグインが必要です。プラグインがない場合、ボタンは無効になります。 |

## 列と並べ替え

列見出し（**Relation**、**Object**、**Address**）をクリックするとその列で並べ替え、もう一度クリックすると逆順になります。**Field** 列は、可変長のメタデータなので並べ替えられません。

## 引き渡しとほかの機能との連携

### ほかのタブから Related へ

- **[Instances](Instances-ja-JP)**：行を選択し、フィールドの上にある **🔗 Related** ボタンをクリックします。オブジェクトのアドレスが Related タブに引き渡され、自動で読み込まれます。
- **[Value-Search](Value-Search-ja-JP)**：検索結果の行の **🔗** ボタンをクリックします。値のフィールドではなく、そのフィールドを所有するオブジェクトが読み込まれます。
- **[Live-Walker](Live-Walker-ja-JP)**：ツールバーの **🔗 Related** をクリックします。現在表示しているオブジェクトが読み込まれます。
- **[Object-Tree](Object-Tree-ja-JP)**：行を右クリックして **Show Related Objects** を選びます。

### Related からほかのタブへ（行のボタンを使用）

- **Locate in GWorld / GameEngine**：結果は [Live-Walker](Live-Walker-ja-JP) に、パンくずリストの経路として表示されます（最後にクリックしたものの結果が表示されます）。
- **Open in Live Walker**：[Live-Walker](Live-Walker-ja-JP) タブに切り替えて、オブジェクトを表示します。
- **Find Instances**：クラス名を入力した状態で [Instances](Instances-ja-JP) タブに切り替え、検索を実行します。
- **Copy Address**：アドレスをクリップボードにコピーし、ステータスの文字列でそのことを知らせます。
- **HEX**：Cheat Engine の 16 進表示が、そのオブジェクトに移動します（[AOBMaker Integration](AOBMaker-Integration-ja-JP) を参照）。

## 見つけられないもの

このパネルの対象は、**意図的に** 前方向の関係だけに限定しています。

- **逆方向の参照は見つけません**：起点を *指している* オブジェクトをすべて見つけることは **しません**。その目的には、[Live-Walker](Live-Walker-ja-JP) の **Find Refs** を使います。
- **所有していないものは対象外です**：Weak / Soft / Lazy のポインターは、読み込み済みのオブジェクトに解決できる場合にだけたどります。その場合も、ほかのポインターと同じく所有関係のテストに合格する必要があります。
- **任意のグラフはたどりません**：所有していないフィールド（例：別のアクターを指している Pawn の Target フィールド）の中までは **たどりません**。その場合は、[Live-Walker](Live-Walker-ja-JP) で手動でドリルダウンします。
- **起点が必要です**：このパネルは、起点となるオブジェクトのアドレスがないと始められません。ゲーム内のすべてのオブジェクトを列挙することはできません。起点を見つけるには、先に [Instances](Instances-ja-JP) か [Value-Search](Value-Search-ja-JP) を使います。
- **標的の検出は推測です**：🎯 **Detect target** は、フィールド名のキーワードによる採点と、構造に基づく推測を使います。間違ったアクター（例：本当の標的とキーワードが共通する NPC）を選ぶ場合があります。うまくいかない場合は、[Instances](Instances-ja-JP)（クラス名で検索）か、[Live-Walker](Live-Walker-ja-JP) での手動の移動に切り替えてください。

## 例：AttributeSet を持つ GAS のアクター

アドレス `0x7FF6AA000000` に敵のアクター `BP_Enemy_C_0` があるとします。

1. アドレスを入力し、**Load** をクリックします。
2. 次の行が表示されます。
   - **Self**：`BP_Enemy_C_0` @ `0x7FF6AA000000`。
   - **Class**：`BP_Enemy_C` @ `0x7FF6BB000000`。
   - **Outer**：`PersistentLevel`（またはそのレベル）。
   - **Owned Component**：Health のコンポーネント @ `0x7FF6CC000000`。
   - **AbilitySystem (ASC)**：`AbilitySystem` @ `0x7FF6DD000000`（フィールドのオフセットは 0x2A8）。
   - **AttributeSet**：`HealthAttributeSet` @ `0x7FF6EE000000`（ASC が所有）。

3. AttributeSet の行の **Live** ボタンをクリックします。[Live-Walker](Live-Walker-ja-JP) が開き、そのフィールド（MaxHealth、CurrentHealth など）が表示されます。
4. AbilitySystem の行の **⚙** ボタンをクリックします。[Live-Walker](Live-Walker-ja-JP) が、GameEngine から ASC までの経路を見つけます。

## 制限事項と特殊なケース

- **オフライン、または生存していないオブジェクト**：アドレスが生存中の（確保済みの）UObject でない場合、ステータスには「No related objects found (is the address a live UObject?)」と表示されます。
- **壊れた Outer チェーン**：オブジェクトの Outer ポインターが無効な場合や、解放済みのメモリを指している場合は、探索が途中で止まることがあります。
- **GAS を使っていない場合**：GAS を使っていないゲームでは、AbilitySystem / AttributeSet の行は表示されません（探索で飛ばします）。
- **深い入れ子（深さ 3 の上限）**：ゲームがコンポーネントを 4 階層以上の深さに入れ子にしている場合、その部分にはたどり着けません。
- **探索の上限**：行は最大 128 行、所有するサブオブジェクトは最大 128 個、制限時間は 8 秒、たどるポインターは最大 20 万個です。どれかに達した場合は、ステータス行に表示されます。

## 関連項目

- [Live-Walker](Live-Walker-ja-JP) — フィールドを 1 つずつ調べたり、ポインターをドリルダウンしたり、経路を探したりできます。**Find Refs** もあります。
- [Instances](Instances-ja-JP) — クラスをもとにオブジェクトを探します。フィルターと逆引きもできます。
- [Value-Search](Value-Search-ja-JP) — 値をもとに探します。グループモードと、コンテナーの奥までの深いスキャンがあります。
- [Object-Tree](Object-Tree-ja-JP) — クラスとオブジェクトの階層全体を閲覧します。
