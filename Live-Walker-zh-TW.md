🌐 [English](Live-Walker) · **繁體中文** · [日本語](Live-Walker-ja-JP)


# Live Walker

**Live Walker** 分頁是 UE5CEDumper 的核心物件瀏覽器。它讓您從遊戲世界（GWorld 或 GameEngine）導覽至個別的 UObjects，檢查其欄位、即時編輯數值，並將指標鏈匯出至 Cheat Engine 進行進一步的分析。

## 開始探索

**Live Walker** 分頁初始時為空。若要開始瀏覽：

1. 按一下 **Start from GWorld** 以載入遊戲世界中的頂層 Actor，或按一下 **Start from GameEngine** 以存取引擎單例和 GameInstance 階層。
2. 載入後，頂端的 **Breadcrumb** 列會顯示您目前的路徑。按一下任何麵包屑連結可跳回該層級。
3. 下方的 **Field Grid** 顯示目前物件的所有屬性：位移、名稱、類型、目前數值、十六進制表示法和位址。

### 位址方塊

若要直接跳至某個物件，請在 **Address** 文字方塊中輸入或貼上位址，並按 **Go**（或 Enter）。位址可以是：
- 十六進制格式（例如 `0x7FFF1234`）  
- 模組相對記號法（例如 `game.exe+0x12345678`）

### Outer / 父物件導覽

如果目前物件具有 **Outer**（UE 中父容器的概念），主物件資訊標頭下方會出現 **Outer:** 區段。按一下 Outer 連結或 **Parent ↑** 按鈕即可導覽至它。

若要尋找執行時期產生物件的邏輯擁有者（其 Outer 是 /Engine/Transient），請按一下 **Find Refs**。這會掃描所有指向您目前物件的 UObjects，並在 **References** 面板中列出它們，讓您導覽至真正的遊戲所有者。

## 導覽至欄位

每個欄位都可以：
- 透過指標 **Drill**：按一下 **→** 按鈕以追蹤 ObjectProperty（指標）並檢查目標物件。
- 內聯結構 **Expand**：按一下 **{}** 按鈕以內聯 StructProperty 的子欄位。
- 陣列／容器 **Listed**：按一下 **[]** 按鈕以檢視 TArray、TMap 或 TSet 的所有元素。

鑽入欄位後，會新增一個麵包屑項目，以便您可以導覽回上層。

## 搜尋欄位

**Search fields…** 方塊根據名稱或類型（不區分大小寫的子字串比對）篩選目前物件的欄位清單。搜尋結果會在網格中 **highlighted**，且 **▲** / **▼** 按鈕可在匹配項之間跳躍。

## 欄位層級操作

每個欄位列都包括快速操作按鈕：

| 按鈕 | 操作 |
|--------|--------|
| **Addr** | 將欄位的記憶體位址複製到剪貼簿 |
| **HEX** | 跳至 CE 的十六進制檢視中的該位址（透過 AOBMaker 外掛） |
| **+CE** | 將欄位新增至 CE 的位址清單作為帶型態的記憶體記錄（透過 AOBMaker） |
| **Name** | 將欄位名稱複製到剪貼簿 |
| **inst** | 在 Instance Finder 分頁中開啟指向物件的類別（僅適用於指標欄位） |
| **Ptr** | 複製指標目標位址（僅適用於指標欄位） |

## 自動重新整理

切換 **Auto** 以按可設定的間隔（預設 10 秒）從遊戲記憶體中定期重新讀取目前物件的欄位。現場倒計時會顯示下一次重新整理時間。適用於在遊戲期間即時觀看數值變化。

## 書籤

將導覽位置儲存至 8 個編號插槽其中之一，以便稍後跳回。按一下 **★** 按鈕以進入書籤儲存模式，然後按一下插槽 (1–8) 以儲存目前物件、選定列和捲動位置。重新連線至遊戲時會自動重新載入書籤。

## 匯出至 Cheat Engine

Live Walker 以多種格式將您的欄位路徑匯出至 Cheat Engine：

### Copy CE XML

按一下 **Copy CE XML** 以將整個指標鏈從您的根（GWorld 或 GameEngine）複製到目前物件的所有欄位作為階層式 Cheat Engine XML 結構。這會在 CE 的位址清單中建立巢狀項目，以便您可以以視覺方式組織走查並觀看巢狀結構。透過右鍵按一下位址清單並選取 **Paste from Clipboard** 貼至 CE。

### Copy CE Field

當您選取一個或多個個別欄位（使用 Ctrl/Shift 點擊進行多選）時，**Copy CE Field**（或多選時的 **Copy CE Fields**）會匯出僅具有自動指標鑽孔的欄位。單個欄位匯出包括：
- 從您的走查根至該欄位的完整指標鏈位址記錄
- 欄位本身作為葉項目
- 最多 **Drill Depth** 層級的子欄位（如果欄位是指向物件或內聯結構的指標）

這比 **Copy CE XML** 更針對性：您可以取得一個數值的聚焦結構，而不是整個物件。多欄位匯出會在同一層級為每個選定欄位建立一個項目，適用於批次匯出相關欄位。

### AA Script (Auto Assembler)

按一下物件資訊標頭中的 **AA** 以產生 Cheat Engine AA (Auto Assembler) 指令碼，該指令碼會註冊目前物件的位址。如果已連線 AOBMaker CE 外掛，指令碼會直接推送至 CE 的指令碼視窗；否則會複製到剪貼簿。

對於底部 **Functions** 網格中的函式，**INV** 按鈕會產生呼叫指令碼，您可以在 CE 中執行該指令碼以在執行時期呼叫該函式。

## 選項：控制匯出行為

所有匯出選項均可透過工具列上的 **Options** 下拉式清單存取。它們控制：

| 選項 | 對 CE XML / CE Field 匯出的效果 |
|--------|-------|
| **Append +Offset** | 在其說明中納入每個項目的欄位位移（十六進制）— 例如「AbilitySystemComponent (7E0)」。協助您在 CE 位址樹中定位。關閉 = 僅名稱。 |
| **Append +Type** | 在其說明中納入每個項目的類別／結構／元素類型 — 例如「AbilitySystemComponent (LSAbilitySystemComponent)」或「[0] (ShieldAttributeSet)」。澄清每個項目代表的結構或物件類型。 |
| **Collapse chain** | 將 GWorld→…→目標的多跳指標路徑摺疊為單一 CE 多層級指標項目（基礎 + 位移清單）。保持目標欄位及其鑽孔不變；僅主要路徑摺疊。產生更平坦且易讀的 CE 結構。 |
| **Flatten GAS attributes** | GameplayAttributeData 結構的特殊處理：其 BaseValue 和 CurrentValue 子項會提升為同層級葉項目（例如「HealthPoint ▸ BaseValue」），而不是巢狀於結構下。減少重遊戲的巢狀。 |
| **Dedup shared objects** | 共用物件（一個多個欄位指向的物件，或反向參考）會展開一次，且在後續參考中顯示為「(shared)」。防止在鑽孔密集物件圖時呈指數增長（例如 World）。關閉 = 完全展開每個參考（在高 Drill Depth 時可能很大）。 |
| **Skip system components** | 從遞迴鑽孔中排除系統／引擎資產欄位（Widgets、Sounds、Textures、Materials、Particles、Niagara、AnimInstances）— 您選取的頂層欄位始終保持。產生更精簡的匯出，著重於遊戲數據。 |
| **AOB** | 使用 AOB（Array of Bytes / 模式掃描）符號來錨定匯出的根位址，而非硬編碼十六進制值。僅在根為 GWorld 時可用（不是 GameEngine）。如果 AOB 模式保持，匯出可在遊戲重新啟動後存活。 |
| **Guess?** | 使用啟發式猜測填補已知 UPROPERTY 欄位之間的間隙以找出可能的原生（非反射）C++ 成員。適用於尋找未註冊的欄位，但可能有雜訊。預設關閉。 |

## 主要選項：Walk 行為

主工具列包括影響 Live Walker 如何擷取和顯示資料的其他選項。透過頂部工具列中的 **⚙ Options** 按鈕存取它們：

| 選項 | 效果 |
|--------|--------|
| **Array Limit** | 內聯 TArray 預覽的元素上限 (2^N，預設 2^7 = 128)。較大的陣列會列出但不讀入記憶體。針對巨大陣列增加，但要注意記憶體使用情況。 |
| **Collapse Pointer Nodes** | 啟用時，CE XML 匯出中的指標／陣列／容器群組資料夾會顯示「隱藏子項」選項，以便 CE 預設摺疊它們。不影響 Live Walker 本身中的鑽孔。 |
| **Drill Depth** | CSX 匯出和 Copy CE XML/Field 的最大指標鑽孔深度 (0 = 平坦／虛擬，1–4 正常，5–6 具有指數輸出增長的深層)。每個額外層級都會乘以匯出大小，因為每個 ObjectProperty 命中都會扇出到自己的欄位樹。滑桿顏色在 5–6 時轉移至琥珀色／紅色以標記大小影響。 |
| **Locate in GWorld depth** | 廣度優先搜尋深度限制（預設 5 跳）。較大的值可找到更深的目標，但速度較慢。當 GWorld 不可用時呈灰色。 |

## 在 GWorld / GameEngine 中定位（向前搜尋）

當您已透過 [Value-Search-zh-TW]、[Instances-zh-TW] 或其他工具找到物件，並想了解其在遊戲階層中的位置時，請使用 **Locate** 按鈕以從 GWorld（或 GameEngine）中尋找最短指標路徑：

- **Locate in GWorld**：從 GWorld 進行廣度優先搜尋，具有可設定的深度限制（預設 5 跳）。尋找大多數世界 Actor、元件及其擁有的子物件。尊重 **Locate in GWorld depth** 選項（在主工具列的選項功能表中拖動滑桿以增加搜尋深度，如果找不到深度物件）。
- **Locate in GameEngine**：從即時 UGameEngine 單例進行搜尋。達到引擎單例、GameInstance、LocalPlayer 和 GWorld 無法達到的引擎子系統。對於引擎層物件使用此項，以及當 GWorld 定位失敗時的備選。

## 函式網格（可摺疊）

在欄位網格下方，**Functions** 區段列出目前物件類別上的每個 UFunction（方法）。按一下以展開並查看函式名稱、傳回類型、參數計數和位址。

每個函式列提供：
- **INV**：產生內聯 CE AA 指令碼，透過遊戲的 ProcessEvent 鉤子在執行時期呼叫此函式。適用於從 CE 觸發遊戲事件。
- **PIPE**：透過 AOBMaker 管道（如果已連線）立即呼叫函式，適用於偵錯期間的一次性遠端呼叫。
- **AA(Baked)**：複製完整的 AA 指令碼，該指令碼預先烤入函式的參數和呼叫位置至指令碼 — 一個自包含程式碼片段，您可以貼至 CE 中並執行，而無需即時 AOBMaker 連線。

網格由 **Filter by name…** 方塊篩選（子字串比對，不區分大小寫）。

## 主要差異：Copy CE XML vs. Copy CE Field

| 方面 | Copy CE XML | Copy CE Field |
|--------|-----------|----------------|
| **範圍** | 整個物件來自 walk 根 | 僅選定欄位 |
| **鑽孔** | 所有巢狀子項（尊重 Drill Depth） | 僅子欄位中最多 Drill Depth 層級 |
| **CE 結構** | 階層式樹狀（根 → 麵包屑 → 欄位） | 平坦或著重於選定欄位路徑 |
| **使用案例** | CE 中的探索／導覽 | 監視特定數值的針對性匯出 |

## 相關頁面

- [Instances-zh-TW](Instances-zh-TW) — 尋找給定類別的所有物件
- [Value-Search-zh-TW](Value-Search-zh-TW) — 在記憶體中搜尋數值
- [Export-Formats (technical)](https://github.com/bbfox0703/UE5CEDumper#readme) — 完整 CE XML 規格和格式詳細資料
