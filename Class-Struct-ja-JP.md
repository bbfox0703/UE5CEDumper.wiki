🌐 [English](Class-Struct) · [繁體中文](Class-Struct-zh-TW) · **日本語**

# Class Struct

**UClass** 名を指定して、ライブインスタンスなしにそのクラスの完全な静的構造を表示します。すべての **UPROPERTY** がオフセット、型、サイズ、継承チェーンとともに表示されます。これはクラス定義の SDK スタイルのプロパティグリッドビューです。

## 使用するタイミング

**Class Struct** タブを開いて以下の操作を行います：
- **クラスレイアウトを理解する** - Cheat Engine で値をバインドする前にクラスの構造を確認する
- **フィールドオフセットを相互参照する** - SDK ダンプまたはヘッダーファイルのクラス定義と照合する
- **継承チェーンを探索する** - 探しているプロパティを定義するスーパークラスを確認する
- **Object Tree または Interesting Funcs** からハンドオフされたクラス名を確認する

## メインワークフロー

### 1. オブジェクトを選択してクラスを表示する

[Object-Tree](Object-Tree-ja-JP) タブから任意のオブジェクトをクリックします。Class Struct パネルがそのクラスを自動的に読み込みます。クラス名を手動で入力する必要はありません。（あるいは、Object Tree で **UClass** オブジェクト自体をクリックした場合、Class Struct がそのクラスを直接処理します。）

### 2. クラスヘッダーを読む

上部に以下が表示されます：
- **Class name**（大型、ティール色）
- **Full path**（灰色、小型 - 例：`/Script/Engine/Class`）
- **Super Class** - 直接の親クラス
- **Properties Size** - すべてのインスタンスフィールドの合計バイトサイズ
- **🔎 Find Class Funcs** ボタン（オプション）- このクラス全体をパラメータとして取るまたは戻り値として返す UFunctions を検索します。すべてのネイティブ関数全体のリフレクションスキャンで、グリッド下の フィールドごとの **Find Funcs** とは異なります

### 3. フィールドをフィルタリングする（オプション）

**Filter:** テキストボックス（クライアント側、DLL ラウンドトリップなし）を使用して、フィールド名または型をサブストリング検索します。マッチングは大文字と小文字を区別しません。

### 4. プロパティグリッドを参照する

DataGrid にはこれらの列とともにすべてのインスタンスフィールドが表示されます：

| Column | Meaning |
|--------|---------|
| **Offset** | インスタンス内のヘックスバイトオフセット（例：`0x100`） |
| **Name** | プロパティ名（例：`CharacterName`、`Health`） |
| **Type** | 完全な型文字列（例：`FString`、`int32`、`TArray<FVector>`、`AActor*`） |
| **Size** | フィールドのバイトサイズ（例：FVector の場合は `16`） |
| **Address** | FProperty* メタデータのメモリアドレス（デバッグ参照用） |
| Find Funcs | **Find Funcs** ボタン - このフィールドを参照する UFunctions をスキャンするをクリックします（ダイアログが開きます） |

### 5. フィールドの相互参照を検査する（オプション）

フィールド行を右クリックするか **Find Funcs** ボタンをクリックして **Property Xref** ダイアログを開きます。これにより、**このフィールドを使用するすべての UFUNCTION** が表示されます。Kismet バイトコード相互参照により、すべてのコーラーが表示されます。ゲームのフィールド読み取り/書き込みロジックをトレースするのに役立ちます。

## 空のクラスのヒント

クラスに **ゼロインスタンスフィールド** がある場合、濃い灰色のバナーがオレンジ色のテキストで表示されます：
> This class has no instance fields  
> Likely a BlueprintFunctionLibrary or utility class — its content is static methods, not data. Use the Interesting Funcs tab to invoke its functions; LiveWalker has nothing to walk because there is no instance.

これは **BlueprintFunctionLibrary** のサブクラス（例：`GameplayLib`）では正常です。[Interesting Funcs](Interesting-Funcs-and-Props-ja-JP) または [Interesting Props](Interesting-Funcs-and-Props-ja-JP) タブを使用してその関数を呼び出します。[Live-Walker](Live-Walker-ja-JP) で歩くインスタンスはありません。

## ロード状態

- **Loading…**（ティール色）- DLL がクラスメタデータを取得しています。
- **Select an object to view its class structure**（灰色）- まだクラスが読み込まれていません。

## 静的対ライブ

| Aspect | Class Struct | Live-Walker | Instances |
|--------|---------|---------|---------|
| **What you see** | クラス *定義*（テンプレート、静的オフセット/型） | ライブインスタンス（この時点での実際のフィールド値） | クラスのすべてのライブオブジェクト |
| **Instance needed?** | いいえ - リフレクションからのすべてのメタデータ | はい - リアルタイムでメモリを読み取ります | はい - スポーンされたオブジェクトを列挙します |
| **Answers** | 「このクラスは何ですか？」 | 「このクラスは現在何を含んでいますか？」 | 「いくつのインスタンスが存在しますか？」 |

## エクスポートと引き渡し

Class Struct プロパティグリッドから、**Find Funcs** ワークフローは相互参照ダイアログを開きます。ここに直接 Copy-to-CE ボタンはありません。典型的なエクスポートパスは以下の通りです：
1. [Live-Walker](Live-Walker-ja-JP) でフィールドまたはオブジェクトを開きます（[Value-Search](Value-Search-ja-JP) または [Instances](Instances-ja-JP) でヒットをクリックするか、アドレスを貼り付けます）。
2. Live Walker のエクスポートメニューから **CE XML** / **CE Field** / **CSX** / **SDK Header** / **CE AA Script** をコピーします。

クラスの *定義*（ライブインスタンスではなく）をエクスポートするには、[Instances](Instances-ja-JP) タブを使用 → 見つけたものを Live Walker で開く → エクスポートします。または [Related](Related-ja-JP) タブを使用してインスタンスを検索します。

## 関連タブ

- [Object-Tree](Object-Tree-ja-JP) - オブジェクト階層全体を参照；任意のオブジェクトをクリックしてそのクラスをここに読み込む
- [Live-Walker](Live-Walker-ja-JP) - ライブインスタンスのフィールド値をリアルタイムで検査する
- [Instances](Instances-ja-JP) - クラスのすべてのスポーンされたオブジェクトを検索する
- [Properties](Properties-ja-JP) - すべてのクラスのプロパティ名を検索する
- [Interesting Funcs](Interesting-Funcs-and-Props-ja-JP) - ヒューリスティックスコアリングによってチート関連の関数を発見する
- [Interesting Props](Interesting-Funcs-and-Props-ja-JP) - ヒューリスティックスコアリングによってチート関連のプロパティを発見する
- [Value-Search](Value-Search-ja-JP) - 値でオブジェクトを検索する（例：Health = 100）

---

**参照：** [Quick-Start](Quick-Start-ja-JP) · [Home](Home-ja-JP) · [Proxy-Deploy](Proxy-Deploy-ja-JP) · [Related](Related-ja-JP)
