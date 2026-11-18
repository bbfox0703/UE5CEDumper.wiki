🌐 [English](Class-Struct) · [繁體中文](Class-Struct-zh-TW) · **日本語**

# Class Struct

**UClass** を指定すると、その静的な構造全体（すべての **UPROPERTY** のオフセット、型、サイズ）を表示します。生存中のインスタンスは必要ありません。SDK のような形式で、クラスの定義をプロパティグリッドとして表示するビューです。

## 使う場面

次のような場合に **Class Struct** タブを開きます。
- Cheat Engine で値を割り当てる前に、**クラスの構成を把握する**。
- SDK のダンプやヘッダーファイルにあるクラスの定義と、**フィールドのオフセットを突き合わせる**。
- **クラスがどのスーパークラスから派生しているかを確認する** — ヘッダーには直接の親クラスが表示されます。
- **別のタブから移動してくる** — [Object-Tree](Object-Tree-ja-JP) でオブジェクトをクリックした場合、[Classes](Classes-ja-JP) で **Walk Class** をクリックした場合、または [Interesting Funcs / Props](Interesting-Funcs-and-Props-ja-JP)、[Live Funcs](Live-Funcs-ja-JP)、[Console](Console-ja-JP) から、たどれる生存中のインスタンスがないクラスに移動した場合です。

## 基本的な使い方

### 1. オブジェクトを選択してクラスを表示する
[Object-Tree](Object-Tree-ja-JP) パネルで任意のオブジェクトをクリックします。Class Struct パネルがそのクラスを自動で読み込むので、クラス名を入力する必要はありません。クラスに相当するオブジェクト自体（**UClass**、**UScriptStruct**、**UEnum**、**UFunction**）をクリックした場合、Class Struct はそのオブジェクトを直接たどります。

### 2. クラスのヘッダーを読む
上部には次の内容が表示されます。
- **クラス名**：大きな青緑色の文字で表示されます。
- **完全なパス**：小さな灰色の文字で表示されます（例：`/Script/Engine/Class`）。
- **Super Class**：直接の親クラスです。
- **Properties Size**：インスタンスのすべてのフィールドの合計サイズ（バイト数）です。
- **🔎 Find Class Funcs** ボタン（任意）：このクラス全体を引数や戻り値に持つ UFunction を探します。ネイティブの関数も含めてリフレクション情報をスキャンする機能で、下のグリッドにあるフィールド単位の **Find Funcs** とは別のものです。対象になるのは本当の引数だけです。クラスをローカル変数に入れているだけの Blueprint の関数（キャストの結果など）は表示されません。

クラスの読み込みに失敗した場合は、パネルの上部に理由が赤字で表示され、その下にはクラスが何も表示されません。

### 3. フィールドを絞り込む（任意）
**Filter:** ボックスで、フィールドの名前や型を検索します（UI 側だけで処理し、DLL との通信は発生しません）。大文字と小文字は区別しません。スペースで区切った複数のキーワードを入力すると、**すべて** に一致するものだけを表示します。ボックスは、一致するものがあったキーワードを記憶し、候補として再び表示します。

入力中も、グリッドで見ていた位置は変わりません。編集しても表示される行が同じなら、グリッドは動きません。絞り込んだときは、選択していた行が選択されたまま残り、その最初の行が画面に表示されます。キーワードを消去すると、選択していた最初の行が先頭に表示されます。何も選択していない場合は、先頭にあった行がそのまま先頭に残ります。入力ミスで隠れた選択は、キーワードを直すと元に戻ります。

### 4. プロパティグリッドを閲覧する
DataGrid には、インスタンスのすべてのフィールドが次の列で表示されます（列見出しをクリックすると並べ替えます）。

| 列 | 意味 |
|--------|---------|
| **Offset** | インスタンス内のバイトオフセット（16 進）です（例：`0x100`）。 |
| **Name** | プロパティの名前です（例：`CharacterName`、`Health`）。 |
| **Type** | 型の完全な文字列です（例：`FString`、`int32`、`TArray<FVector>`、`AActor*`）。 |
| **Size** | フィールドのサイズ（バイト数）です（例：`float` なら `4`）。 |
| **Address** | FProperty* のメタデータのメモリアドレスです（デバッグ時の参照用）。 |
| （ボタン） | **Find Funcs** ボタンです。クリックすると、このフィールドを参照する UFunction をスキャンします（ダイアログが開きます）。 |

### 5. フィールドの相互参照を調べる（任意）
フィールドの行を右クリックして **Find functions using this field** を選ぶか、行の **Find Funcs** ボタンをクリックすると、**Functions using field** ダイアログが開きます。このダイアログには、Kismet バイトコードの相互参照で見つけた **このフィールドをバイトコードで使っている UFUNCTION** がすべて表示されます。バイトコードを持つのは Blueprint やスクリプトの関数だけです。ネイティブ（C++）の関数はここでは検出できないため、エンジンのフィールドで結果が空になるのは想定どおりです。ゲームがフィールドを読み書きする処理を追跡するのに役立ちます。

ダイアログの **Game only**（既定ではオン）は、スキャンの対象をゲームのクラスに限定します。**Refresh** を押すと、スキャンをもう一度実行します。行を選択すると、**Copy function path** で関数のパスをコピーできます。**🌍 Locate class** では、関数を所有するクラスの生存中のインスタンスを探し、GWorld からの経路を [Live-Walker](Live-Walker-ja-JP) に表示できます。**⚙ Disassemble in CE** も使えます（ネイティブの関数だけが対象で、[AOBMaker](AOBMaker-Integration-ja-JP) プラグインが必要です）。

**🔎 Find Class Funcs** は、同じダイアログをクラスモード（**Functions taking class**）で開きます。

## 空のクラスのヒント

クラスに **インスタンスのフィールドが 1 つもない** 場合は、濃い灰色の帯にオレンジ色の文字で、次のメッセージが表示されます。
> This class has no instance fields  
> Likely a BlueprintFunctionLibrary or utility class — its content is static methods, not data. Use the Interesting Funcs tab to invoke its functions; LiveWalker has nothing to walk because there is no instance.

**BlueprintFunctionLibrary** のサブクラス（例：`GameplayLib`）では、これは通常の状態です。関数を呼び出すには、[Interesting Funcs](Interesting-Funcs-and-Props-ja-JP) タブを使ってください。インスタンスがないので、[Live-Walker](Live-Walker-ja-JP) でたどれるものはありません。

## 読み込みの状態

- **Loading...**（青緑色）：DLL がクラスのメタデータを取得しています。
- **Select an object to view its class structure**（灰色）：まだクラスを読み込んでいません。

## レベルを切り替えた後

レベルを切り替えると、前のレベルだけが使っていたクラス（そのレベルの Blueprint など）が解放されることがあります。ただし [Object-Tree](Object-Tree-ja-JP) では、そこで **Reload** をクリックするまで、そのクラスが一覧に残っている場合があります。そのようなクラスを選ぶと、クラスの代わりに次のエラーが表示されます。

`DLL error: Not a live class at 0x… -- freed (a level travel?) or never a UObject`

そのアドレスを別の種類のオブジェクトが使うようになった場合は、エラーが `DLL error: Not a class or struct at 0x… -- it holds …` になります。同じアドレスに別のクラスが読み込まれた場合は、Class Struct がそのクラスを改めて読み取ります。解放されたクラスのフィールドは表示しません。新しいレベルが読み込むクラスは、通常は新しいアドレスにあります。Object Tree で **Reload** をクリックすると、一覧に表示されます。失敗した行をもう一度試すには、いったん別の行を選んでから、同じ行を選び直してください。

## 静的な定義と実行中の値

| 項目 | Class Struct | Live-Walker | Instances |
|--------|---------|---------|---------|
| **表示する内容** | クラスの *定義*（メモリ上の構成。静的なオフセットと型） | 生存中のインスタンス（その時点での実際のフィールドの値） | あるクラスの生存中のオブジェクトすべて |
| **インスタンスが必要か** | 不要です。メタデータはすべてリフレクション情報から取得します | 必要です。メモリをリアルタイムで読み取ります | 必要です。生成済みのオブジェクトを列挙します |
| **答える問い** | 「このクラスは *何* か？」 | 「このクラスには、今 *何が* 入っているか？」 | 「インスタンスはいくつあるか？」 |

## エクスポートとほかのタブへの引き継ぎ

Class Struct のプロパティグリッドから **Find Funcs** を使うと、相互参照のダイアログが開きます。ここには、CE に直接コピーするボタンはありません。一般的なエクスポートの手順は次のとおりです。
1. [Live-Walker](Live-Walker-ja-JP) でオブジェクトを開きます（[Value-Search](Value-Search-ja-JP) や [Instances](Instances-ja-JP) の検索結果をクリックするか、アドレスを貼り付けます）。
2. Live Walker の **Copy CE XML** / **Copy CE Field** / **Export CSX** / **Export .h** ボタン、またはオブジェクト名の横にある **AA** ボタンを使います。

実際のオブジェクトを通じてクラスをエクスポートするには、[Instances](Instances-ja-JP) タブでオブジェクトを 1 つ見つけ、Live Walker で開いてからエクスポートします。[Related](Related-ja-JP) タブでインスタンスを見つける方法もあります。

## 関連タブ

- [Object-Tree](Object-Tree-ja-JP) — オブジェクトの階層全体を閲覧します。オブジェクトをクリックすると、そのクラスがこのタブに読み込まれます。
- [Classes](Classes-ja-JP) — すべてのクラスを閲覧します。**Walk Class** でクラスをこのタブに開きます。
- [Live-Walker](Live-Walker-ja-JP) — 生存中のインスタンスのフィールドの値をリアルタイムで調べます。
- [Instances](Instances-ja-JP) — あるクラスの生成済みのオブジェクトをすべて探します。
- [Properties](Properties-ja-JP) — すべてのクラスを対象に、プロパティ名で検索します。
- [Interesting Funcs](Interesting-Funcs-and-Props-ja-JP) — スコアによる推定で、チートに役立つ関数を見つけます。
- [Interesting Props](Interesting-Funcs-and-Props-ja-JP) — スコアによる推定で、チートに役立つプロパティを見つけます。
- [Value-Search](Value-Search-ja-JP) — 値でオブジェクトを探します（例：Health = 100）。

---

**関連項目：**[Quick-Start](Quick-Start-ja-JP) · [Home](Home-ja-JP) · [Proxy-Deploy](Proxy-Deploy-ja-JP) · [Related](Related-ja-JP)
