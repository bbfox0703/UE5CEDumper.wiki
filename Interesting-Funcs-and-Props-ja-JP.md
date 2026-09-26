🌐 [English](Interesting-Funcs-and-Props) · [繁體中文](Interesting-Funcs-and-Props-zh-TW) · **日本語**

# Interesting Funcs and Props

何千もの UFunction や UPROPERTY フィールドを手作業で調べる代わりに、**Interesting Funcs** タブと **Interesting Props** タブは、キーワードによるスコアリングと構造に基づく推定で、価値の高いものを浮かび上がらせます。これにより、Cheat Engine のテーブルを作る人は、テレポート、ダメージ、所持金に関する関数や、一般的ではない場所にある HP、ゴールド、ステータスのプロパティといった候補に、直接たどり着けます。

## Interesting Funcs タブ

### 概要

**Interesting Funcs** パネルは、読み込まれている UClass のすべての UFunction をスキャンし、それぞれにスコアを付けます。スコアの要素は、関数名とクラス名に対するキーワードの一致（例：「Teleport」「GiveMoney」「Kill」）、リフレクションのフラグ（BlueprintCallable、BlueprintEvent など）、クラス名によるボーナスです。そのうえで、合計のスコアの高い順に並べます。スコアがしきい値の 5 **未満** の関数は、既定では非表示です。含めるには、**Show All (incl. low-score)** にチェックを入れます。

### 使い方

1. **Load** をクリックすると、すべての UFunction をスキャンします（オブジェクトが 100 万個以上ある大規模なゲームでは、2～10 秒かかります）。スコアリングは UI で行います。ステータス行には `N functions from M of T classes (K above threshold 5, scanned N objects)` と表示されます。一覧の上限は 10 万個の関数で、上限に達した場合は、ステータス行にその旨が表示されます。
2. 次の方法で結果を絞り込みます。
   - **Game Only**：/Script/Engine などのエンジンのパッケージを飛ばします（一般的なゲームでは、結果が約 5 分の 1 になります）。次に **Load** したときに反映されます。
   - **Filter** ボックス：関数名またはクラス名に一致するものを探します（大文字と小文字は区別しません。例：「Money」で AddMoney と PlayerInventory::AddMoney の両方が見つかります）。複数の語をスペースで区切ると、すべてに一致するもの（AND）だけが残ります。ボックスは、一致するものがあったキーワードを記憶します。
   - **Category** ドロップダウン：All / Stats / Inventory / Movement / Combat / Utility / Gameplay / Other（カテゴリは、関数ごとに最もスコアの高いキーワードグループで決まります）。
   - **Show All (incl. low-score)**：しきい値未満のものも含めて、すべての関数を表示します（関数があることはわかっているのに、スコアリングで上位に来なかった場合に便利です）。
   - **Gameplay Actions**：キャラクターの操作、ワールドとのやり取り、ショップに関する動詞（Dash / Dodge / Roll / Climb / Interact / Use / Open / Buy / Sell / Shop / Vendor / Trade など）の追加のキーワードパックで、必要な場合にだけオンにします。これにより、単純な `OpenShop()` や `Dash()` もしきい値を超えます。読み込んだ一覧をその場でスコアリングし直すので、読み込み直す必要はありません。その性質上、ノイズは多くなります。
   - **BP/Exec only**：BlueprintCallable か Exec のフラグを持つ関数だけを表示します（ゲームプレイの入り口は、ほぼ必ずどちらかです）。ネイティブのゲッターやエンジンの内部処理は非表示になります。表示を絞り込むだけのフィルターです。
   - **Class filter**：クリックすると、クラスの選択画面が開きます。ノイズになるクラス（UI のウィジェット、システムのコンポーネント）にチェックを入れると、非表示になります。**Auto-detect** は、明らかなエンジンやシステムのノイズにあらかじめチェックを入れます。
3. 1 つ以上の行を選択して（Ctrl キーや Shift キーを押しながらクリックします）、チートテーブルを一括で生成したり、個々の関数を調べたりします。

### 主な切り替えと操作

| 項目 | 目的 |
|---------|---------|
| **Game Only** | エンジンのパッケージ（/Script/Engine、/Script/CoreUObject など）を除外します。反映するには、もう一度 **Load** します。 |
| **Filter** | 関数名またはクラス名で絞り込みます。大文字と小文字は区別せず、スペース区切りの AND 検索（すべてのキーワードに一致）です。 |
| **Category** | All、Stats、Inventory、Movement、Combat、Utility、Gameplay、Other。 |
| **Show All (incl. low-score)** | スコアのしきい値（5）を無視して、すべての関数を表示します。 |
| **Gameplay Actions** | ゲームプレイの操作のキーワードパックを、スコアリングに加えます（その場でスコアリングし直します）。 |
| **BP/Exec only** | BlueprintCallable か Exec の関数だけを表示します。 |
| **Clear** | Filter、Category、Show All、BP/Exec only をリセットします（Gameplay Actions はスコアリングのモードなので、そのままです）。 |
| **Class filter** | クラスの選択画面を開きます。チェックを入れたクラスを非表示にします。 |

**Game Only** と **Show All** は、セッションをまたいで記憶されます。

### 結果の列

- **Score**：順位付けに使う数値のスコアです。マウスポインターを重ねると、内訳（キーワードの一致、クラスのボーナス、フラグのボーナス）が表示されます。
- **Cat**：カテゴリのラベルと色です。
- **Class**：所有する UClass の名前です。
- **Function**：UFunction の名前です。
- **Flags**：リフレクションのフラグの略称です。BC（BlueprintCallable）、BE（BlueprintEvent）、BP（BlueprintPure）、Const、Exec、Native、Event、Static があります。
- **Params**：引数の数と合計サイズです（例：`2 (16B)`）。
- **Uses**：この関数が読み書きするクラスのフィールドです（**⤋ Props** の一括実行で値が入ります。例：「2 · Health, Mana」や「0」。`n/a` は関数を解析できなかったことを、` ⚠ partial` は解析が途中で止まったことを示します）。

### 行ごとの操作

| ボタン | 動作 |
|--------|--------|
| **inst** | この関数のクラスを [Instances](Instances-ja-JP) タブで開きます（クラス名を入力して、検索を実行します）。 |
| **Props** | この関数が読み書きするプロパティを、ダイアログに一覧表示します。Blueprint の関数はバイトコードから解析し、ネイティブの C++ 関数はマシンコードから推定で解析します（**Conf** 列に確信度が表示されるので、そうしたヒットは CE で確認してください）。**Class fields only**（既定ではオン）は、関数のローカル変数を非表示にします。 |
| **Live** | Live Walker で開きます。クラスのデフォルトオブジェクト（CDO）以外の、生存中のインスタンスがない場合は、代わりに Class Struct で開きます。Functions セクションを自動で展開し、その行を選択します。 |
| **🌍** | Locate in GWorld：この関数のクラスの生存中のインスタンスを探し、GWorld からそのインスタンスまでのポインター経路を表示します（対象を指している親の位置で止まります）。 |
| **⚙** | Locate in GameEngine：この関数のクラスの生存中のインスタンスを探し、実行中の UGameEngine からそのインスタンスまでのポインター経路を表示します。GWorld からは届かない、エンジン層のオブジェクトに届きます。ワールドのアクターの大半では、🌍 を使ってください。 |
| **AA(B)** | Copy AA Script (Baked)：この関数の Baked Invoke ダイアログを開きます。スクリプトを使うには、CE のテーブルに `ue5_invoke_helper.lua` が必要です（**Tools → Inject Helper into Current CE Table** を使うか、**Tools → Export CE Helper Lua File...** で保存して、手動で追加します）。 |
| **Name** | 関数名だけをクリップボードにコピーします（クラス名の接頭辞が付かないので、CE のスクリプトにそのまま貼り付けられます）。 |

### 一括操作

- **⤋ Props**：選択した行（選択していない場合は、表示されているすべての行）の Uses 列に値を入れます。行ごとにダイアログを開かなくても、フィールドの参照を確認できます。1 回の呼び出しで解析する関数は 1 つだけなので、高速です。100 行を超える場合は、確認のメッセージが表示されます。進行状況が表示され、**✕ Cancel** でキャンセルできます。結果はフィルターを変更しても保持されます（もう一度実行すると、処理済みの行は飛ばします。partial の行は除きます）。
- **📦 Generate CT**：選択したすべての行（先に Ctrl キーや Shift キーを押しながらクリックして、複数選択します）について、引数の値を埋め込んだ呼び出し（Baked Invoke）のエントリを含む .CT ファイルを生成し、カテゴリ別にまとめて保存します。引数のある関数では、補助スクリプトが PARAMS バッファーをゼロで埋めます。有効にする前に、Cheat Engine で、埋め込まれた PARAMS テーブルを編集してください。行には、正しいクラス名と関数名が必要です。

### ステータスと表示

- **プログレスバー**：Load の実行中に表示されます。ステータスには「Loading all UFunctions (this can take 2-10s on large games)...」と表示されます。
- **ステータスのテキスト**：最終的な件数、関数が見つかったクラスの数とスキャンしたクラスの数、しきい値を超えた行数、スキャンしたオブジェクトの数です。**Gameplay Actions** でスコアリングし直すと、計算し直されます。
- **Class filter の注記**：`N hidden by class filter`（グリッドが空の場合に、古いフィルターが原因なのか、本当に見つからなかったのかを区別するのに役立ちます）。
- **AOBMaker の注記**：Cheat Engine の AOBMaker プラグインに接続できない場合に表示されます。理由（例：「AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded」）のあとに、「— AA Script export will fall back to clipboard」が続きます。この場合も、AA(B) はクリップボードを通じて使えます。

---

## Interesting Props タブ

### 概要

**Interesting Props** パネルは、キーワードを手がかりにして、価値の高いプロパティを探します。起点のキーワードの一覧（HP、Damage、Gold、Speed など）で検索を 1 回にまとめて実行し、結果をキーワードの一致と構造に基づく推定でスコアリングし、重複を除いて、スコアの順に表示します。特に目立つ機能が **⚠ Unusual** バッジです。所有するクラスが、一般的な Character / Pawn / PlayerState の階層の外（LocalPlayer、HUD、GameViewportClient、CheatManager）にあるプロパティを強調表示します。CE でテーブルを作る人が見落としかねない一方で、チートに使える値が隠れていることの多い場所です。

### 使い方

1. **Load** をクリックすると、起点のキーワードで検索し、結果をスコアリングします。ステータスのテキストには、検索の段階、次にスコアリングの段階（`Scoring + dedup (N raw hits across M classes)...`）が表示され、最後に、たとえば `523 unique properties (threshold 4+: 108, ⚠ unusual: 12)` と表示されます。キーワードごとに返すのは最大 200 行です。この上限に達したキーワードがある場合は、ステータス行にそのキーワードが一覧表示されます。
2. 次の方法で結果を絞り込みます。
   - **Game Only**：エンジンのパッケージを飛ばします（オンを推奨します。チートテーブルの対象になるのは、ゲーム固有のプロパティです）。次に **Load** したときに反映されます。
   - **Filter** ボックス：プロパティ名またはクラス名に一致するものを探します。大文字と小文字は区別せず、スペース区切りの AND 検索（すべてのキーワードに一致）です。一致するものがあったキーワードを記憶します。
   - **Category** ドロップダウン：All / Stats / Combat / Resources / Movement / Utility / Timing / Other。
   - **⚠ Unusual Only**：所有するクラスが Unusual Location の一覧（LocalPlayer / GameViewportClient / HUD / CheatManager）にあるプロパティだけを表示します。通常の Property Search との一番の違いで、隠れた掘り出し物を見つけ出します。
   - **Show All (incl. low-score)**：しきい値未満のものも含めて、すべてのプロパティを表示します（しきい値は 4 です）。
   - **Class filter**：ノイズになるクラスを非表示にします。
3. 行を選択して（Ctrl キーや Shift キーを押しながらクリックします）、それらを参照する関数を一括で探したり、Freeze 方式のチートテーブルを生成したりします。

### 主な切り替えと操作

| 項目 | 目的 |
|---------|---------|
| **Game Only** | エンジンのパッケージを除外します。オンを推奨します。反映するには、もう一度 **Load** します。 |
| **Filter** | プロパティ名またはクラス名で絞り込みます。大文字と小文字は区別せず、スペース区切りの AND 検索（すべてのキーワードに一致）です。 |
| **Category** | All、Stats、Combat、Resources、Movement、Utility、Timing、Other。 |
| **⚠ Unusual Only** | 一般的ではない場所（LocalPlayer、HUD、GameViewportClient、CheatManager）にあるプロパティ **だけ** を表示します。 |
| **Show All (incl. low-score)** | スコアのしきい値（4）を無視して、すべてのプロパティを表示します。 |
| **Clear** | Filter、Category、Unusual Only、Show All を既定値に戻します。 |
| **Class filter** | クラスの選択画面を開きます。チェックを入れたクラスを非表示にします。 |

**Game Only**、**⚠ Unusual Only**、**Show All** は、セッションをまたいで記憶されます。

### 結果の列

- **Score**：順位付けに使う数値のスコアです。マウスポインターを重ねると、内訳が表示されます。
- **Cat**：カテゴリのラベルと色です。
- **⚠ Location**：プロパティが Unusual Location にある場合に、**⚠ Unusual** と表示します。並べ替えできます。マウスポインターを重ねると、スコアの詳細が表示されます。
- **Class**：所有するクラスの名前です。
- **Property**：UPROPERTY の名前です。
- **Type**：UE の型です（BoolProperty、IntProperty、`StructProperty (GameplayAttributeData)` など）。
- **Offset**：クラスのインスタンスの中での 16 進のオフセットです。
- **Funcs**：このプロパティを参照する関数です（**⤋ Funcs** の一括実行で値が入ります。例：「2 · AddHealth, TakeDamage」。`N+` は上限に達したこと、` ⚠ partial` は時間切れになったことを示します）。

### 行ごとの操作

| ボタン | 動作 |
|--------|--------|
| **inst** | このプロパティのクラスを [Instances](Instances-ja-JP) タブで開きます（クラス名を入力して、検索を実行します）。 |
| **Find Funcs** | このプロパティを読み書きする Blueprint やスクリプトの UFunction を一覧表示します（バイトコードの静的な相互参照スキャンです。ネイティブの C++ コードは対象外です）。[Properties](Properties-ja-JP) タブと同じダイアログを開きます。時間がかかります（行ごとに、ゲーム全体のバイトコードを一通りスキャンします）。 |
| **Live** | このプロパティのクラスを、Live Walker で開きます（生存中のインスタンスを探します）。生存中のインスタンスがない場合は、代わりに Class Struct で開きます。 |
| **Name** | プロパティ名だけをクリップボードにコピーします。 |
| **🌍** | Locate in GWorld：このプロパティのクラスの生存中のインスタンスを探し、GWorld からそのインスタンスまでのポインター経路を表示します（対象を指している親の位置で止まります）。 |
| **⚙** | Locate in GameEngine：このプロパティのクラスの生存中のインスタンスを探し、実行中の UGameEngine からそのインスタンスまでのポインター経路を表示します。エンジン層のオブジェクトに届きます。ワールドのアクターの大半では、🌍 を使ってください。 |

### 右クリックメニュー（グリッド）

- **Find functions using this field**：行ごとの **Find Funcs** ボタンと同じです。
- **Pivot this property…**（*試験的な機能*）：このフィールドを **射影値**（projected value）として [Class Pivot](Class-Pivot-ja-JP) タブに送り、所有するクラスのインスタンス全体で調べます（Class Pivot がグループ化に使うのは、このフィールドではなく、同一性か、別に選んだキーフィールドです）。試験的な機能の Class Pivot タブを使える場合にだけ表示されます。

### 一括操作

- **⤋ Funcs**：選択した行（選択していない場合は、表示されているすべての行）を参照する関数を探します。呼び出しのたびにゲーム全体のバイトコードを一通りスキャンする（1 回あたり数百ミリ秒）ため、25 行を超える場合は、確認のメッセージが表示されます。Funcs 列にその場で値が入ります。**✕ Cancel** でキャンセルできます。結果はフィルターを変更しても保持されます。
- **📦 Generate CT**：選択したすべての行（先に Ctrl キーや Shift キーを押しながらクリックして、複数選択します）について、Freeze のエントリを含む .CT ファイルを生成し、カテゴリ別にまとめて保存します。含まれるのは、Freeze に対応した型（数値、列挙型、bool）だけです。構造体、配列、文字列など、スカラーではない行は飛ばします。ビットの位置を特定できなかったビットフィールドの bool も同様です。飛ばした件数は、ステータス行に表示されます。各エントリは `ue5_freeze_helper.lua` を使います。**Tools → Inject Freeze Helper into Current CE Table** でテーブルに埋め込み、有効にする前に、CE で `CFG.value` を編集してください。

### ステータスと表示

- **プログレスバー**：Load の実行中に表示されます。
- **ステータスのテキスト**：最終的な一意のプロパティの数、しきい値を超えた数、一般的ではない場所にある数です（例：「523 unique properties (threshold 4+: 108, ⚠ unusual: 12)」）。該当する場合は、上限に達したキーワードの注記も表示されます。
- **Class filter の注記**：`N hidden by class filter`。

---

## スコアの計算

どちらのパネルも、組み込みの固定の表を使って、UI でスコアを付けます。キーワードは名前のトークン単位で照合する（例：`MaxHP` → `Max` + `HP`）ので、「HP」のような短いキーワードが、無関係な語の途中で一致することはありません。スコアの要素は次のとおりです。

- **キーワードの一致**：カテゴリごとに選別したキーワードの一覧（例：「Teleport」「Health」「Gold」）との一致です。一致するキーワードが多いほど、スコアが高くなります。Funcs では関数名 *と* クラス名を、Props ではプロパティ名を照合します。
- **クラスのボーナス**：所有するクラスの名前もスコアの対象です（例：Character、PlayerController、PlayerState、GameMode は加点、アニメーション、サウンド、パーティクルのクラスは減点）。キーワードごとではなく、関数やプロパティごとに 1 回だけ適用します。
- **フラグのボーナス**（Funcs だけ）：BlueprintCallable は +2、BlueprintEvent は +1、引数が 1 つ以下の pure / const のゲッターは +1、64 バイトを超える引数ブロックは −1 です。
- **構造のボーナス**（Props だけ）：GAS の `GameplayAttributeData` のフィールドは大きく加点されます（それだけで表示されるのに十分な量です）。時間を表す構造体は Timing として数えます。SaveGame / BlueprintVisible のフィールドは少し加点され、エディター専用のフィールドは減点されます。値を表すキーワードが、コンテナーやポインターの型のフィールドに一致した場合は、少し減点されます。
- **ステータスのペアのボーナス**（Props だけ）：同じクラスで Current / Max の組（Health と MaxHealth）になるフィールドは、それぞれ +2 です。
- **一般的ではない場所のボーナス**（Props だけ）：LocalPlayer / HUD / GameViewportClient / CheatManager にあるプロパティは加点され、⚠ バッジが付きます。

しきい値は、Funcs が 5、Props が 4 です。すべてを見るには、**Show All** をオンにします。

---

## 引き継ぎとタブ間の移動

| 操作 | 移動先 | 事前に入力される内容 |
|--------|-------------|-----------|
| **inst** ボタン | [Instances](Instances-ja-JP) タブ | クラス名（検索を実行） |
| **Live** ボタン | Live Walker または Class Struct | クラスのインスタンスまたはメタデータ（Funcs では、Functions セクションを展開して行を選択） |
| **🌍** ボタン | Live Walker | GWorld から生存中のインスタンスまでのポインター経路（親の位置で止める形式） |
| **⚙** ボタン | Live Walker | GameEngine から生存中のインスタンスまでのポインター経路 |
| **Props**（Funcs）/ **Find Funcs**（Props） | ダイアログ | フィールドの相互参照の結果（タブは切り替わらない） |
| **📦 Generate CT** | 保存ダイアログ | 生成した .CT ファイル（Baked Invoke 形式または Freeze 形式） |
| **Pivot this property…**（Props、右クリック。*試験的な機能*） | [Class Pivot](Class-Pivot-ja-JP) タブ | そのフィールド。クラスのインスタンス全体にわたる値として射影される（Class Pivot を使える場合にだけ表示） |

---

## ヒントと注意点

- **キーワードから漏れる場合**：キーワードの一覧は有限です（HP、Damage、Gold、Speed など）。一覧にないプロパティや関数は、ゲームにとって重要でも、高いスコアになりません。回避策としては、Filter ボックスを使う、**Show All** にチェックを入れる、動作を表す動詞には **Gameplay Actions** をオンにする、または [Properties](Properties-ja-JP) タブで名前を直接検索する方法があります。
- **Props でのネイティブ関数**：Blueprint の関数は、バイトコードから正確に解析します。ネイティブ（C++）の関数は、マシンコードから推定で解析するだけで、まったく解析できないもの（`n/a`）もあります。プロパティから関数を探す **Find Funcs**（Props タブ）で見つかるのは、Blueprint やスクリプトの呼び出し元だけです。
- **一般的ではない場所での絞り込みは強力**：チートの対象を探すときは、**⚠ Unusual Only** をオンにすると、開発者が LocalPlayer、GameViewportClient、HUD にしまい込んだプロパティが目立ちます。クラスの階層をそのまま検索するだけでは見逃す場所です。
- **⤋ Funcs の一括実行は遅い**：プロパティごとに、ゲーム全体のバイトコードのスキャン（1 回あたり数百ミリ秒程度）が実行されます。確度の高い行を 5～10 個選んでから実行するか、時間がかかりすぎる場合はキャンセルしてください。
- **Freeze スクリプトの生成では複雑な型を飛ばす**：構造体、配列、文字列など、スカラーではないプロパティは、チートテーブルに含まれません（件数はステータス行に表示されます）。手作業で詳しく調べるには、[Properties](Properties-ja-JP) タブか Class Struct を使います。

---

## 関連ページ

- [Live-Funcs](Live-Funcs-ja-JP) — **動作に基づいて** 探す、このページと対になる機能です。関数名を推測するのではなく、実際にその操作を *行って*、どの関数が実行されたかを確認します。
- [Properties](Properties-ja-JP) — プロパティを名前で検索します。Freeze と Force field も使えます。
- [Live-Walker](Live-Walker-ja-JP) — GWorld のグラフにある生存中のオブジェクトをたどって調べます。ここで見つけた関数やプロパティの対象に、ドリルダウンするのに使います。
- [Value-Search](Value-Search-ja-JP) — リフレクションで公開されたプロパティの値をスキャンします（オプションの Native-C モードでは生のバイトも読みます）。値はわかっているのにプロパティ名がわからない場合に見つけられるので、Interesting Props を補います。
- [Instances](Instances-ja-JP) — インスタンスを探します。行ごとの **inst** による引き継ぎで、クラス名を入力して生存中のオブジェクトを検索するのに使います。
- [Quick-Start](Quick-Start-ja-JP) — 全体の流れを説明します。
- [UE5CEDumper README](https://github.com/bbfox0703/UE5CEDumper#readme) — プロジェクトの概要と機能のまとめです。
