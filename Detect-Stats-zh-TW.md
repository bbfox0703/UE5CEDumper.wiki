🌐 [English](Detect-Stats) · **繁體中文** · [日本語](Detect-Stats-ja-JP)

# Detect Stats

> ⚗ **實驗性分頁**（預設關閉）。Detect Stats 是**準確度不高的推測方法**：它給您一份候選清單，省去手動一個個找的工夫，但不是答案。要顯示這個分頁，請勾選 [System](System-zh-TW#實驗性功能) 分頁最下方那個淡色的核取方塊；它的工具提示是 **Enable advanced experimental features**。

**Detect Stats** 分頁會替遊戲傾印出來的類別資訊評分，猜測哪些屬性存放**玩家的能力值**（HP / MP / 金錢…），再逐一到執行中的遊戲確認。它只是一個起點，每個候選都可以交給其他能驗證它的工具。

> ⚠ **僅供參考，準確度低。** 這些都是自動推測的結果，不保證正確。使用前請務必透過 [Live Walker](Live-Walker-zh-TW) / [Value Search](Value-Search-zh-TW) 確認即時數值和位址。

## 執行偵測

- **🔎 Detect Player Stats**：列出可能是玩家能力值的屬性，並逐一在執行中的遊戲確認（找出它所屬類別或其子類別的一個存在中物件，絕不會挑範本，也就是類別預設物件；再讀取屬性目前的值）。清單最多保留分數最高的 80 個欄位，而且只會實際檢查前 30 個類別；如果某個關鍵字的搜尋達到 200 列的上限，或有類別沒有檢查到，狀態列會提示。
- **Use snapshot signal (capture → take damage / spend → capture again)**（選用）：比對最近的兩份[快照](Snapshot-zh-TW)，替**數值減少的欄位加分**。流程：**擷取**快照 → 在遊戲中**受到傷害或花錢** → **再擷取一次** → 然後執行偵測。需要**至少 2 份可用的快照**（在 Snapshot 分頁的清單中標有 **⚠** 的快照不算）。欄位只依名稱比對，所以別的類別裡同名的欄位如果減少了，也會算進去。這樣一來，「受傷時減少的數字」就成了很有力的線索。
- **Filter by property / class / category…**：篩選 Property / Class / Category 欄，不分大小寫；空格代表 AND，欄位會記住曾經找到結果的關鍵字。輸入關鍵字時，清單會保持在原本的位置：編輯後列出的列如果沒有變，清單就不會移動；選取的列也會保持選取，並留在畫面上。

## 看懂結果

候選依分數排序，**已確認的排在最前面**。各欄說明：

| 欄位 | 說明 |
|------|------|
| **Result** | **✓ confirmed**：找到存在中的實例，數值看起來合理，信心分數也達到門檻。**· guess**：有實際檢查，但沒有確認。**? not checked**：它的類別超過 30 個類別的檢查上限，所以完全沒有量測。 |
| **Conf** | 推測的信心分數。 |
| **Category** | 對應到的能力值類型（HP / MP / 金錢…）。 |
| **Property** | 屬性名稱。 |
| **Class** | 這個屬性所屬的類別。 |
| **Type** | 屬性的型別。 |
| **Offset** | 屬性在類別中的位移。 |
| **Live / signals** | 從遊戲讀到的即時數值，以及這一列得分的依據。 |
| **Δ snapshot** | 數值減少的欄位，在兩份比較的快照之間的變化（只有開啟 **Use snapshot signal** 時才會顯示）。 |

分數是依傾印的類別資訊推測的，依據包括屬性名稱和型別、是否為 GAS 屬性的結構、`Current` / `Max` 是否成對，以及屬性旗標（標記為 SaveGame / BlueprintVisible 的欄位加分，只在編輯器使用的欄位扣分）。這個評分刻意保守：信心分數高，仍然只代表「請確認這個」，不代表「就是它」。

### 每一列的按鈕

| 按鈕 | 作用 |
|------|------|
| **🌍** | 在 GWorld 物件關係中找到這個類別（或其子類別，絕不會是範本）的一個存在中實例，並開啟 [Live Walker](Live-Walker-zh-TW)，可以在那裡用 **Copy CE Field**。找不到時，Live Walker 的狀態列會顯示「No live instance of … or of a subclass to locate in GWorld.」。 |
| **finder** | 在 [Instances](Instances-zh-TW) 分頁找出這個類別所有存在中的實例。 |
| **copy** | 把屬性名稱複製到剪貼簿。 |

## 建議的操作流程

1. 按 **🔎 Detect Player Stats**（也可以先依「擷取 → 改變數值 → 再擷取」取得兩份快照，並開啟 **Use snapshot signal**）。
2. 挑一列看起來合理的（信心分數高、即時數值合理，有用快照的話 **Δ snapshot** 也要對得上）。
3. 用 **🌍** 或 **finder** 找到存在中的實例，然後在 [Live Walker](Live-Walker-zh-TW) 或 [Value Search](Value-Search-zh-TW) **確認**數值，再進行鎖定或修改。

## 相關頁面

- [Live Walker](Live-Walker-zh-TW)：確認數值，並對確認過的候選使用 **Copy CE Field**。
- [Value Search](Value-Search-zh-TW)：推測錯誤時的備案，直接掃描數值。
- [Instances](Instances-zh-TW)：**finder** 跳過去的地方；接著可以用 [Related](Related-zh-TW) ▸ Locate。
- [Snapshot](Snapshot-zh-TW)：提供 **Use snapshot signal** 所需的「數值減少」訊號。
