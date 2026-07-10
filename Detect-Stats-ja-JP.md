🌐 [English](Detect-Stats) · [繁體中文](Detect-Stats-zh-TW) · **日本語**

# Detect Stats

> ⚗ **実験的タブ**（デフォルトでオフ）。Detect Stats は**低精度のヒューリスティック**です — 手作業のスキャンを省くための候補リストであり、答えではありません。

**Detect Stats** タブは、どのプロパティが**プレイヤーのステータス**（HP / MP / Gold / …）を保持しているかを推測しようとします。方法は、ゲームの dump クラスメタデータをスコアリングし、各推測をライブゲームに対して確認することです。各候補を、それを検証できるツールへ橋渡しする出発点です。

> ⚠ **参考のみ — 低精度。** これらは自動検出された推測であり、保証ではありません。使用する前に、必ず [Live Walker](Live-Walker-ja-JP) / [Value Search](Value-Search-ja-JP) でライブ値とアドレスを検証してください。

## 検出を実行する

- **🔎 Detect Player Stats** — 可能性の高いプレイヤーステータスの候補リストを作り、各々をライブゲームに対して確認します（所有クラスのライブインスタンスを見つけ、そのプロパティの現在値を読みます）。
- **Use snapshot signal** *(オプション)* — 最も最近の 2 つの [snapshot](Snapshot-ja-JP) を相互参照し、**値が減少したフィールド**を加点します。ワークフロー：snapshot を **capture** → ゲーム内で**ダメージを受ける／消費する** → もう一度 **capture** → その後 Detect。**使用可能な snapshot が 2 つ以上**必要です。これは「ダメージを受けたときに下がった数値」を強力なシグナルに変えます。
- **Filter** — Property / Class / Category 列に対する大文字小文字を区別しない部分文字列フィルタ。

## 結果の読み方

候補はランク付けされ、**確認済みが先頭**です。列：

| 列 | 意味 |
|----|------|
| **Result** | 推測がライブゲームに対して確認されたか（ライブインスタンスが見つかりその値が読まれたか）。 |
| **Conf** | ヒューリスティックの信頼度スコア。 |
| **Category** | 一致したステータス（HP / MP / Gold / …）。 |
| **Property** | プロパティ名。 |
| **Class** | それを所有するクラス。 |
| **Type** | プロパティの型。 |
| **Offset** | クラス内でのプロパティのオフセット。 |
| **Live / signals** | ゲームから読んだライブ値と、この行をスコアリングしたシグナル。 |
| **Δ snapshot** | 比較した 2 つの snapshot 間での値の変化（**Use snapshot signal** がオンのときのみ）。 |

スコアは dump メタデータに対するヒューリスティックです — プロパティ名と型、GAS attribute の形状、`Current` / `Max` のペアリング、およびプロパティフラグ（SaveGame / BlueprintVisible とマークされたフィールドは高スコア；エディタ専用は低スコア）。意図的に保守的です：高い信頼度でも「これを検証せよ」を意味し、「これで確定」ではありません。

### 行ごとの操作

| ボタン | 動作 |
|--------|------|
| **🌍** | このクラスのライブインスタンスを GWorld オブジェクトグラフで特定します — [Live Walker](Live-Walker-ja-JP) を開き、そこで **Copy CE Field** できます。 |
| **finder** | このクラスのすべてのライブインスタンスを [Instances](Instances-ja-JP) タブで見つけます。 |
| **copy** | プロパティ名をクリップボードにコピー。 |

## 推奨ワークフロー

1. **🔎 Detect Player Stats**（任意で capture → 変化 → capture の snapshot ペアの後、**Use snapshot signal** をオンにして）。
2. 妥当な行を選ぶ（高信頼度、妥当なライブ値、snapshot を使ったなら一致する **Δ snapshot**）。
3. **🌍** または **finder** → ライブインスタンスに到達し、凍結や編集の前に [Live Walker](Live-Walker-ja-JP) または [Value Search](Value-Search-ja-JP) で値を**検証**してください。

## 関連ページ

- [Live Walker](Live-Walker-ja-JP) — 確認された候補の値を検証し **Copy CE Field**。
- [Value Search](Value-Search-ja-JP) — 推測が外れたときのフォールバック：値を直接スキャン。
- [Instances](Instances-ja-JP) — **finder** の着地先；その後 [Related](Related-ja-JP) ▸ Locate を使用。
- [Snapshot](Snapshot-ja-JP) — **Use snapshot signal** に「値が減少した」シグナルを提供。
