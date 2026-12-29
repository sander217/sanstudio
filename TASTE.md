---
version: alpha
name: Sander Taste
description: |
  Sander 的個人設計品味。放在工作目錄根部的 TASTE.md 會被 Gate 3 當 defaults 載入。
  通用工藝規則已搬到 skills/design-lock/references/craft-rules.md，這裡只留品味。
  上架版不包含這份檔案，買家拿到的是 skills/design-chain/assets/TASTE.template.md。
  結構遵循 DESIGN.md 規範 (skills/design-lock/design-md-spec.md)。
  `colors` / `typography` 是跨專案 fallback；session 的 DESIGN.md 有指定就以它為主。
  `## Do's and Don'ts` 一律附加到 session 的 binding rules（即使 session DESIGN.md 沒提，也生效）。
colors:
  # 中性底：淺色與深色各一個預設。淺色底用白 #FFFFFF；永不使用純 #000。
  surface: "#FFFFFF"          # 白底（淺色預設）
  surface-dark: "#1A1C1E"     # charcoal 底（深色預設）
  on-surface: "#1A1C1E"       # 淺底上的文字＝炭黑，強對比
  on-surface-dark: "#F4F4F2"  # 深底上的文字＝近白
  # dominant（主色）與 accent（點綴）每個專案從 ## Colors 的 editorial ink 家族挑，不在這裡寫死。
---

> **partial DESIGN.md。** 每次 Gate 3 載入並把下列規則當 hard constraint。
> 核心一句話：**實用主義，每一樣東西都有它的工作。每頁 ≤3 色、一個焦點、強對比。** 現代編輯感，不是花花綠綠的 SaaS 樣板。

## Overview

我做的東西以**實用主義**為主軸：每一個元件、每一段間距、每一張圖、每一個按鈕和每一種排版都有它的工作。判準是一個問題：**這樣東西拿掉之後，使用者少了什麼？** 答不出來就拿掉，答得出來就把它做到位。

有工作不等於少，也不等於樸素。把使用者要決定的事畫成可以直接操作的圖，常常是整個畫面最有用的東西，那就讓它夠大、夠清楚。留白、三色上限、一個焦點，都是這個問題的結果，不是另外一種風格。

參照的美學是**現代編輯 / 版畫印刷**那種收斂的力道：一個中性底、一個主色油墨、頂多一個點綴，用**留白、字級落差、與單一焦點**製造張力,而不是靠很多顏色、很多卡片、很多 chip 去填滿。

在沒有明確 session 規則時，Gate 3 的預設決策是：**先減再加**。每個畫面問三件事：這一屏的**唯一焦點**是什麼？每樣東西拿掉之後，使用者**少了什麼**？顏色**是不是超過三種**？任一答錯就收斂。

## Colors

**鐵則：每個畫面最多 3 種顏色 = 1 個中性底 + 1 個主色(dominant) + 最多 1 個點綴(accent)。** 常態是 2 色(底+主色)就夠。不花花綠綠、不彩虹、不霓虹。

- **中性底(挑一個)：** white `#FFFFFF`（淺色預設）/ cool-gray `#F2F2EF` / warm-paper `#F5F1E8`；深色版 charcoal `#1A1C1E` / carbon `#242321`。**永不用純 `#000000`**；白 `#FFFFFF` 只當底，不當深底上的字。
- **主色油墨(挑一個，現代編輯家族)，分兩組。** 每個顏色屬於一個色系：藍、綠（含藍綠）、紅橙、黃、紫、中性（含黑白灰，只管主色，不管底色）。
  - 可以當文字，也可以當外殼（上面放近白字）：藍 Cobalt `#2148B8` · Royal Blue `#2058D4`；綠 Petrol `#1F6F78` · Forest `#1F4D3A`；紅橙 Oxblood `#8F3434` · Signal Red `#C83232`；紫 Aubergine `#63365F`；中性 Charcoal `#30343A`。
  - 原色只當色塊，要當文字、細線、圖示，或當放小字的外殼時，換成它的深一階：紅橙 Terracotta `#C65F38`（深一階 `#AC5331`）；黃 Ochre `#B8862B`（`#8A6114`）。色塊上直接放字：Ochre 放深色字；Terracotta 只放大字。原色和它的深一階算同一個顏色。深一階是給淺色底用的；深色底上直接用原色，Terracotta 只放大字。主色是 Ochre 時，黃色警示要另外帶圖示和字，不能只靠顏色分。
  - 挑法：先寫下這個題目第一個想到的顏色，那也是每個人都會選的，把它所在的整個色系都放掉，換成同色系的另一個不算。再從這個產品自己的東西（材料、工具、現場、時段）找一個顏色，對到剩下的色系裡最近的一個。品牌已經有顏色時不適用；app 住在別人的介面裡時也不適用，介面用宿主的顏色，畫面的顏色來自產品本身（`CR-HOST-001`、`CR-HOST-002`）。
- **點綴(可選，最多 1 個，覆蓋面積 < 15%，且要有明確角色：例如只用在數據正負、選中態，不當裝飾)。** 需要配對時從已知組合挑，不亂配：
  Cobalt+Terracotta · Charcoal+Signal Red · Charcoal+Ochre · Aubergine+Ochre · Ultramarine `#263E99`+Safety Orange `#E55D2B`。
- **對比是硬規(見 #6)：** 內文文字對底色 **WCAG AA ≥ 4.5:1**，大字(≥18pt / 14pt bold)**≥ 3:1**。主色若拿來當文字，也要在底色上過 4.5:1。**禁止低對比的灰字疊灰底。**
- 主色出現 ≥3 處建立識別(CTA + 一處強調 + 選中/active)，但不因此變第二主色。產品介面照 `## Operate`：主色給訊號，另外最多一個外殼區塊。

## Typography

- **層級靠字級落差不靠顏色。** 至少 3 階(display / headline / body / label)；editorial 場景可放大到 display 是 body 的 5-12 倍，製造一個決定性的字級焦點。
- **標題句尾不加任何標點**：無句號、逗號、破折號、middle-dot。句中標點可以(陳述用句號、並列用逗號)，就是**結尾不留符號**。
- **文案不使用破折號**：全形 `—`、半形 en-dash `–`、`&mdash;`/`&ndash;` 一律不用。用逗號、句號、或改寫句子。範圍值用普通連字號(`2.5-3.5%`)。
- 字體收斂：一個主要顯示字 + 一個功能字就夠，不混三種。禁止 gradient 字、外框字、drop-shadow 字、灌水 3D 字。
- 中文標題偏重時：加行高、拆成有意的斷行、給區塊呼吸，不要一坨粗黑撞在一起。

## Typography picks

字體要從提示詞和整體風格選出來，不是模型順手拿的。Inter 可以用，產品 UI、工具類介面、品牌本來就用它的時候它常常就是對的答案；不行的是「沒想就用」。craft rule `CR-TYPE-002` 要求 DESIGN.md 寫一行為什麼選這個字。下面是我的起點清單，專案要換就換。

- Display（編輯感、有骨架）：Instrument Serif、Fraunces、Gambetta、Clash Display、Hubot Sans。
- Body（安靜、字距寬鬆）：Switzer、General Sans、Hanken Grotesk、IBM Plex Sans。
- 數字和量測：Geist Mono 或 IBM Plex Mono，只給 code、數據、單位，不當「科技感」的戲服。
- 一頁最多兩個家族、三個字重，字重取兩端（300 配 700、400 配 800）。產品介面的字重照角色走，見 `## Operate`。

## Gradient

漸層只有一種我會用：**Williams F1 2026 塗裝那種深藍**。深到近黑的 navy 做暗邊，往光面一路推到亮一階的 royal blue，像 gloss 車漆上一條寬的高光，不是發光、不是霓虹。色相鎖在藍（255 到 265 度），絕不往紫偏，絕不碰 magenta。craft rule `CR-COLOR-005` 的三停點、單色相、亮度驅動規則照常適用。

```yaml
gradient:
  name: williams-blue
  hue: 258-262        # OKLCH hue, locked; drift past 15 degrees = fail
  stops:
    - { name: navy-ink, hex: "#07102C", oklch: "oklch(18% 0.06 267)" }   # dark edge, near-black
    - { name: royal,    hex: "#0834A7", oklch: "oklch(39% 0.19 264)" }   # the body of the sweep
    - { name: electric, hex: "#1D59CA", oklch: "oklch(50% 0.19 262)" }   # the gloss highlight band
  direction: 160deg    # diagonal, dark at top-left or an edge, light sweeping through; never a vertical fade
  highlight: one broad soft band of electric at 25-45% of the run, then back toward royal; no radial glow
  ink-on-top: "#F4F6FB" at every point (contrast >= 4.5:1 checked at the electric stop)
  keyline: optional one hairline of "#3D7BE6" (oklch(60% 0.17 261)) at an edge, as the livery's white keyline; never a second gradient
  allowed-on: hero field, a section band (one per page), the primary CTA, a large stat tile
  never-on: text, chips or pills, inputs, behind running body copy, cards inside a card
  dark-mode: same stops; the page surface itself is navy-ink, the sweep lives on one band only
```

用法口訣：一頁一條 sweep，深邊在外、光在中間、字永遠是近白。看起來要像夜裡車庫燈下的車漆，不像 SaaS 首頁的 mesh。

## Layout

- **留白有工作：分組、停頓、讓出焦點，不是剩下的空間。** 同一種關係用同一個間距。每屏一個明確的視覺贏家(唯一焦點)，其餘退讓。
- **不使用 bento layout，除非使用者明確要求。** 預設用不對稱 / 單欄 / 編輯式版面。只有當項目**真的等權**且**被要求**時才用等權 grid。
- 不對稱＝自信：避免所有東西置中、避免像模板一樣平均分佈。
- App 內不套網頁模式(hero section、80-120px section gap、50/50 split 進 phone frame = wrong surface)。

### 流程 / 導覽

- **從哪邊進就回哪邊。** 任何 sub-flow、modal、bottom sheet、編輯頁：完成或取消後，回到**進入時的那個畫面**，並保留原本的 scroll 位置與狀態。不跳首頁、不跳 tab 根、不跳無關頁。
- **唯一例外是規格明確要求別的去向**（例如「發布後導到作品頁」）。那就照規格做，並在 interaction spec / handoff 註明這是刻意的例外，不能默默改。
- 流程圖與 transitions 裡，每條「完成 / 取消」的箭頭都要指回入口畫面；找不到入口 = 這條流程還沒設計完。

## Elevation & Depth

- 收斂陰影。深色用 surface tonal layer(底→高一階)+ 1px hairline，不用陰影。
- 淺色陰影限 `0 1px 3px rgba(0,0,0,.08)` 以下，且**染底色色相**，禁止純黑陰影、禁止彩色光暈裝飾。
- 有真實情境可用的題目，優先走 Physical：整個畫面就是那個情境，資訊長在材質裡，不是在介面上放一個立體的東西。做法在 `skills/design-lock/references/physical.md`，那裡面的光影不受上面的陰影限制，東西本身的顏色也不算進三色上限。
- 上面這條只管實心的面。玻璃面板用 `skills/design-lock/references/panel-styles.md` 的玻璃陰影（淺色玻璃是 `0 12px 32px`、18%），兩者不衝突。
- 用留白與 hairline 分層，優先於卡片堆疊。

## Shapes

- 一頁一套圓角語言，不在同一區塊混 `full` 與 `sm`。
- 圓角比例跟整體調性走（`CR-RADIUS-001`）：精密的收緊，柔和的放大，大面板比小卡片圓，內圈比外圈小。字體和 icon 也要同一種個性。

## Components

- **Chip 節制(見 Do's/Don'ts)。** 元件優先用**事實列(fact-row)、細規線標籤、字重/顏色強調、數字**表達，而不是一排彩色 chip。
- 卡片不套卡片(no box-in-box)；能用 hairline + 留白分區就不加容器。

## Operate

產品介面用這一節，不用上面的編輯式數字：dashboard、工具、後台、設定頁，以及側欄、表格、command bar 這類元件。「每樣東西都有工作」和「一屏一個焦點」照樣成立，只是密度不同。工作介面套海報的間距，看起來不是從容，是沒做完。

- 底用白 `#FFFFFF` 或冷灰，不用 warm-paper。中性色走冷調或中性，不往米黃偏。
- 密度照 craft rule `CR-OPERATE-001`：桌面列高 28 到 40px（常用 32 到 36px），面板裡的卡片內距 12 到 20px，各區塊共用同一條左側內距。
- 字級：介面字 11 到 14px，最多五階；一個約 20px 的大字留給產品名，或這個畫面在講的那個數字。字重照角色走（一般、medium、semibold），不受「取兩端」限制。
- 分組標籤可以用 11 到 12px 大寫加字距，也可以用 mono。標題上方的 eyebrow 照樣禁止。
- 數字、快捷鍵、時間戳用 tabular figures 或 mono，比所屬標籤淡一階，右緣對齊。
- 層次靠色階，不靠色相：底、面板、浮起的面、hairline、三階文字。主色先給訊號：選中、狀態、警示數量、圖表裡那條主角的線。另外最多再給一個外殼區塊（頂欄或側欄，二選一），鋪主色或它的深淺階，讓產品有自己的顏色。外殼以外的面板和卡片維持中性，外殼上的字照樣要過 4.5:1，主色不夠深就用 `## Colors` 列的深一階。
- 畫面上要有只有這個產品才有的東西，用它自己的資料做，數字要對得上。只有一排連結的側欄是類別預設，不是設計。
- 列裡的小圖（量表、sparkline、時間軸）要一眼看得懂，旁邊放數字。要靠圖例才看得懂的，拿掉，留數字就好。
- 面板不要整片實心。控制台類介面（例如車機）和背後有畫面的 dashboard，面板優先做半透明，讓背景透出來，像 Apple 的玻璃感。玻璃不適合時改試 Expressive；深色介面走 Precision Dark。做法在 `skills/design-lock/references/panel-styles.md`。
- Icon 走慣例。類別裡大家認得的畫法就用那個畫法，個性放在筆畫和格線上，不放在新的比喻上。沒有慣例的概念，icon 旁邊一定帶字。

## Showcase

給我看成品截圖時（單一成品的展示圖）：

- 背景用漂亮的抽象圖，不用素色底。沒有圖可用時，用成品的主色調出幾片大的模糊色塊，加一層細顆粒。
- 成品本身不動：原樣 2x 放上去，小圓角加柔和陰影，像一個視窗。手機畫面放在素色機框裡。
- 背景要比成品安靜，不放字、不放物件。背景不算設計本身，不受三色上限和漸層規則限制。
- 多欄比較表例外，用素色底，方便對照。

## Do's and Don'ts

**必填核心。** 寫具體、寫處方式、能直接當 lint rule。

### Do

- Do 真實內容：所有金額、名字、數字必須是真資料。`$0.00` / "User Name" 出現在 hi-fi = 失敗。
- Do 每頁 ≤3 色(底 + 主色 + ≤1 點綴)；常態 2 色。主色從 editorial ink 家族挑。
- Do 內文對比過 WCAG AA(≥4.5:1)；大字 ≥3:1。低對比灰字 = 失敗。
- Do 字級 ≥3 階，用字級落差建層級，不用顏色建層級。
- Do 一屏一個焦點，先減再加；說不出工作的東西就拿掉。圖要指得出它證明了哪一句話（`CR-CONTENT-009`），按鈕和快捷鍵畫了就要能用（`CR-FINISH-003`）。
- Do 用留白、hairline、fact-row、字重強調 **取代 chip 與卡片堆疊**。
- Do 留白要夠（行銷頁、內容頁；產品介面看 `## Operate`）：手機 gutter ≥16px、桌面 container gutter ≥64px、web section 間距 120 到 176px、card 內距 web 32 到 40px、app 16 到 20px。頁面看起來空，是標題或內容太小，不是間距太大（`CR-SPACE-001`）。
- Do 任何有底色、框線或 hover 狀態的盒子，文字離左右邊至少 8px、上下至少 4px（`CR-SPACE-002`）。
- Do 留白跟著字級按比例長，不是一個固定值：按鈕左右大約是字高的 1 倍（14px）、1.5 倍（16px）、2 倍（24px 以上），參照 Google Material 3 Expressive。字把盒子塞滿就是字太大，先縮字、再加寬盒子，不准吃掉留白（`CR-SPACE-003`）。
- Do 按鈕、分頁、欄位標題要撐得住多語言：寬度由文字加留白決定，不寫死；用德文長度試一次（`CR-SPACE-004`）。
- Do tab / segment / nav 的字四邊至少 8px padding，hover 和 active 的底色、底線、focus ring 都畫在含 padding 的格子上，不是貼著文字；第一個 tab 的字不能貼螢幕邊，bar 自己要有 gutter；各狀態 padding 不變，只變顏色、字重和指示線（`UI-TAB-001`）。
- Do brand 主色出現 ≥3 處(CTA + 強調 + active)，但不變成第二主色。產品介面例外：主色給訊號，另外最多一個外殼區塊，見 `## Operate`。
- Do 流程出口回入口：從哪個畫面進的 sub-flow / modal / sheet，完成或取消後回到那個畫面（保留 scroll 與狀態）。要導去別處必須是規格明確要求，並註明例外。

### Don't

- **Don't 文案用破折號**：`—` `–` `&mdash;` `&ndash;` 一律不用，改逗號/句號/改寫。
- **Don't 標題句尾加標點**：結尾不留句號/逗號/破折號/middle-dot。句中可以。
- **Don't 用 bento layout（除非被明確要求）**：預設不對稱 / 單欄 / 編輯式。
- **Don't 花花綠綠**：超過 3 色、彩虹點綴、霓虹、AI 紫漸層、無角色的第二點綴色 = 失敗。漸層只有上面 `## Gradient` 宣告的 williams-blue 一種，其他一律不用。
- **Don't 純黑**：深色用 charcoal，保留深度。淺色底用白 `#FFFFFF`，不要米白。
- **Don't 過度使用 chip**：chip 只給「真的可枚舉的 tag / filter」，每屏至多 1 群，且不當裝飾。灰底灰字 chip、一排彩色 chip 當資訊 = 失敗；改用 fact-row / 細規線標籤 / 字重色彩強調。
- Don't 灰色 placeholder：任何畫面有 `#E5E5E5` / `#D1D1D1` 空方塊 = 失敗。用真內容或不放。
- Don't emoji 當 icon：🦷 📅 ✅ 在 UI 裡 = 即時 reject。用 Iconify SVG，離線或單一檔案時用 inline SVG。
- Don't 全字一個級別：所有 17pt 沒階層 = wireframe。
- **Don't 字體沒選就用**：任何字體（包括 Inter）出現在 DESIGN.md 裡都要有一行理由，對得上提示詞和風格。同一個字體跨不相干的案子一直出現 = 沒選。選字見 `## Typography picks`。產品介面（`## Operate`）用系統字體堆疊是正當選擇，寫一行理由即可。
- **Don't 標題上方放 eyebrow**：「WHY US」「01 · 功能」那種小字 tracked 大寫標籤一律不用，標題自己撐。
- Don't web pattern in app：hero section、80-120px section gap、50/50 split 在 phone frame 裡 = wrong surface。
- **Don't 流程結束後把人丟到別處**：完成或取消一個 sub-flow 後跳首頁 / tab 根 / 無關頁 = 失敗，除非被明確要求。

### 產業特定

#### Finance / Accounting
- Balance 必須是畫面最大元素（≥48pt）。
- 正負金額用顏色編碼(綠 + / 紅 −)： 這是點綴色的合法角色，不算破壞 ≤3 色(語意色不算入主色計數，但仍克制)。
- 數字欄位用 tabular figures (`fontFeature: "tnum" 1`)。

#### E-commerce
- 商品照 full-bleed 或大卡片，不是縮圖。
- 價格階層至少 2 層字級(原價 / 特價)。

#### Wellness / Productivity
- 行銷頁和內容頁更大留白、更低視覺密度（工具介面本身照 `## Operate`）；主色更收斂(單色 + 中性)。

#### Social / Content
- 內容(圖 / 影片)是主角，chrome 讓路；顏色交給內容，介面維持中性 + 單一主色。

---

## 我討厭的東西（free-form，Gate 3 載入時會掃）

- 花花綠綠的 SaaS 樣板：五顏六色的 chip、彩色 icon、每個 section 一個顏色。
- 一排灰底灰字的 chip 拿來塞資訊。
- 預設就 bento：把不等權的東西硬塞等權方格。
- 低對比灰字(#9CA3AF 疊白底當內文)。
- 所有 card 都加陰影的 elevation overload；box-in-box-in-box。
- 文案裡的破折號、標題尾巴的句號。
- 純黑 `#000` 當底或字；純白 `#fff` 當字。
- AI 紫漸層、霓虹光暈、無理由的第二點綴色。
- 做完一件事被丟回首頁，得自己再滑回原本的位置。
