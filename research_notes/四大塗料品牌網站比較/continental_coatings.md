# Continental Coatings 網站分析（https://continentalcoatings.com/zh-TW）

> **研究方式與限制（2026-11-30 實際瀏覽）**
> - 本次以 `curl` 下載 HTML（伺服器端渲染，Next.js），並以 Playwright（Chromium，桌機 1440×900 與 iPhone 13 視窗）實際渲染頁面、讀取表單欄位、測試行動版選單與水平溢出。共瀏覽約 50 個網址（zh-TW 全站 sitemap 所列頁面、部分 en／zh-CN 頁面）。
> - **更正前次筆記**：前一版筆記因無法連線，依搜尋結果推測本站即 continentalyca.com（美國加州工業塗料廠）。**實際瀏覽後確認此推測錯誤**：continentalcoatings.com 是台灣的「Continental Art Coatings 康耐特藝術塗料」室內藝術塗料／乳膠漆品牌網站，聯絡資訊為高雄永記造漆（虹牌）網域與地址。前一版關於卷材、重防蝕、防火工業塗料的內容不適用於本站，已刪除。
> - 無法驗證的部分：`media.continentalcoatings.com`（型錄與認證 PDF）、`api.continentalcoatings.com`（會員／表單 API）、Google reCAPTCHA 與 dynacw 字型服務在本環境被代理擋下，因此**未能開啟任何 PDF、未能送出表單、未能測試會員登入**。
> - 站內有多處跡象顯示內容可能仍是示範／種子資料（見各節「Inferences」），引用時應保守。

## 1. 公司是誰、賣什麼（依網站自述）

### Takeaway
網站自稱「Continental Art Coatings 康耐特藝術塗料」，標語「寰宇視野・藝於言表／Expressing Art Through a Global Vision」，定位為**室內牆面藝術塗料與高階乳膠漆品牌**，並結合「預約諮詢→到府丈量→施工→驗收」的施工服務；共列出 9 個系列。聯絡電話、Email 與「總公司暨工廠」地址均指向高雄小港的永記造漆（虹牌 rainbowpaint.com.tw）。

### Cited Findings
- 網站標題為「Continental Art Coatings 康耐特藝術塗料」；首頁主標「寰宇視野 藝於言表」，副標「將全球頂尖的藝術塗料技術與美學帶入生活，讓每一面牆，成為空間的故事」 — [首頁](https://continentalcoatings.com/zh-TW)
- 頁尾聯絡：電話 07-8713181、Email info@mail.rainbowpaint.com.tw、「總公司暨工廠：812 高雄市小港區沿海三路 26、28 號」 — [首頁頁尾](https://continentalcoatings.com/zh-TW)、[聯絡諮詢](https://continentalcoatings.com/zh-TW/inquiry)
- 品牌故事：「嚴選全球頂尖原料與職人工藝」「結合台灣在地的氣候條件與生活習慣，研發出兼具美感、性能與環保的藝術塗料產品」；核心價值為安全健康（「即刷即住」）、美學靈魂（「獨創美式藝術色系」）、性能 DNA（抗黴、抗汙、耐候，「針對台灣高溫氣候優化」）、專業承諾（施工團隊與標準化流程） — [關於我們](https://continentalcoatings.com/zh-TW/about)
- 產品頁顯示 9 個系列 — [產品系列](https://continentalcoatings.com/zh-TW/products)：
  - **藝術漆**：LIMECRAFT 萊姆源石塗材（土質顆粒堆疊出斑駁仿舊、沙岩、洞石等效果，25 色，成分「天然萊姆石轉化成分」，含矽藻土等原料）— [LIMECRAFT](https://continentalcoatings.com/zh-TW/products/limecraft)；LUCCA 麂皮藝術塗料（麂皮質感霧面，列示 LU01–LU05 加「還有 75 色」）— [LUCCA](https://continentalcoatings.com/zh-TW/products/lucca)；AURORA 絲絨藝術塗料（雲母礦物結晶、珠光，56 色，雙桶系統：底色漆＋面漆）— [AURORA](https://continentalcoatings.com/zh-TW/products/aurora)；LUMI 水性鍍鈦漆（金、銀、銅、鈦色 20 色，如 LM01 曙光金；使用前加水 5–10% 稀釋並過濾）— [LUMI](https://continentalcoatings.com/zh-TW/products/lumi)
  - **功能／一般漆**：CLEAR FINISH 潤彩鍍膜漆（半光／霧光／平光，抗刮抗指紋透明鍍膜）— [CLEAR FINISH](https://continentalcoatings.com/zh-TW/products/clear-finish)；ALL-PURPOSE PRIMER 多功能底漆（4 色灰階）— [底漆](https://continentalcoatings.com/zh-TW/products/all-purpose-primer)；SCUFF ULTRA 康潔麗耐磨乳膠漆（水性耐磨專利樹脂，霧光／蛋殼光，指觸 1 小時、堅結 3 小時，電腦調色 2232 色）— [SCUFF ULTRA](https://continentalcoatings.com/zh-TW/products/scuff-ultra)；MULTI-PURPOSE 康捷明水性多功能漆（快乾、底面合一、多底材，2232 色）— [MULTI-PURPOSE](https://continentalcoatings.com/zh-TW/products/multi-purpose)；MINERAL PAINT 淨彩礦物塗料（奈米級天然礦石、I-O Hybrid 抗病毒、「趨近於零 VOC」、無甲醛與重金屬、平光，適用兒童房）— [MINERAL PAINT](https://continentalcoatings.com/zh-TW/products/mineral-paint)
- 所有系列「適用範圍」皆為室內（牆面、天花板、住宅／商業／辦公／旅宿空間）；未見外牆、地坪、工業塗料 — 同上各產品頁
- 網站未提及 continentalyca.com 或美國工廠 — 全站瀏覽未見（[sitemap](https://continentalcoatings.com/sitemap.xml)）

### Inferences
- Email 網域 rainbowpaint.com.tw 與高雄小港沿海三路地址，顯示本站由永記造漆（虹牌油漆）經營或關聯；但網站本身**沒有一句話明說**「康耐特是永記／虹牌的品牌」，母公司關係需另行確認。（背景：前次搜尋摘要指出永記造漆 2014 年收購美國 Continental Coatings, Inc.，品牌名稱可能沿用於此；**未在本站驗證**，來源為 [continentalyca.com/about 搜尋摘要](https://www.continentalyca.com/about/)。）
- 定位屬「高階室內裝飾／藝術塗料＋施工服務」，主要客群為居家業主與室內設計師，而非營建 B2B 大宗採購。

### Gaps
- 公司登記名稱、品牌成立時間、產地（「全球頂尖原料」實際來源國）網站未說明。
- LUCCA 色數：產品列表寫「LU01–LU05 +75 色」（約 80 色），未逐一核對產品頁實際色卡數。

## 2. 網站結構、導覽、語言、搜尋與行動版

### Takeaway
架構清楚（首頁／產品系列／案例分享／施工服務／關於我們 五大項），有繁中、簡中、英文三語與自動語言建議、AI guide、會員系統；但**無站內搜尋**，且**簡中與英文版產品內容為空**（產品頁顯示 0 個系列），多語系僅具外殼。行動版無水平捲動，但浮動元件會遮擋內容。

### Cited Findings
- 主選單：首頁、產品系列、案例分享、施工服務（下拉：建議施工程序、線上預約諮詢、常見問題）、關於我們；右上為語言切換與會員圖示；頁尾另有設計師與合作夥伴、環保認證、聯絡諮詢、最新動態、隱私政策、服務條款、電子報訂閱 — [首頁](https://continentalcoatings.com/zh-TW)（Playwright 桌機截圖）
- 技術：Next.js（`/_next/static/` 資源）、PWA manifest（name「Continental Art Coatings 康耐特藝術塗料」、display standalone）— [manifest](https://continentalcoatings.com/manifest.webmanifest)
- sitemap 宣告 zh-TW／zh-CN／en 三語 hreflang；robots.txt 封鎖 auth、account、preview — [sitemap.xml](https://continentalcoatings.com/sitemap.xml)、[robots.txt](https://continentalcoatings.com/robots.txt)
- 英文版產品頁顯示「Showing 0 series」；簡中產品頁「显示 0 个系列」；簡中 LUCCA 頁顯示「这篇文章没有简体中文版本，请选择下方语言前往其他语言文章：繁體中文」 — [en/products](https://continentalcoatings.com/en/products)、[zh-CN/products](https://continentalcoatings.com/zh-CN/products)、[zh-CN/products/lucca](https://continentalcoatings.com/zh-CN/products/lucca)
- 英文版案例頁只列 3 個案例（繁中 6 個） — [en/cases](https://continentalcoatings.com/en/cases)、[zh-TW/cases](https://continentalcoatings.com/zh-TW/cases)
- 英文首頁的「Featured series」區塊沒有產品卡（伺服器端 HTML 中無系列名稱） — [en](https://continentalcoatings.com/en)
- 依瀏覽器語言自動跳出「偵測到您的瀏覽器使用 English，是否切換網站語言為 English？」提示 — [環保認證頁截圖](https://continentalcoatings.com/zh-TW/certifications)
- 全站未見站內搜尋框；僅產品頁有「網格檢視／清單檢視」切換與系列數顯示，案例頁有空間類型（住宅／商業／旅宿／辦公）、風格（現代簡約、自然侘寂、精品奢華、工業理性、溫潤日式、藝術實驗）篩選及排序 — [產品系列](https://continentalcoatings.com/zh-TW/products)、[案例分享](https://continentalcoatings.com/zh-TW/cases)
- 右下有浮動「AI guide」按鈕（未測試其回答內容） — [首頁](https://continentalcoatings.com/zh-TW)
- 行動版（iPhone 13，390px）：首頁、產品、AURORA、案例、施工程序頁 `scrollWidth = 390`，無頁面水平捲動；漢堡選單「開啟選單」可展開，列出五大項＋電話／Email／地址；施工程序頁的驗收標準表格寬於螢幕（`min-w-3xl`），需在表格內橫向捲動 — [首頁](https://continentalcoatings.com/zh-TW)、[建議施工程序](https://continentalcoatings.com/zh-TW/process)
- 行動版首屏：浮動「AI guide」按鈕與輪播「下一張」箭頭重疊，語言切換建議卡片同時覆蓋首屏下緣（截圖觀察） — [首頁](https://continentalcoatings.com/zh-TW)
- 品牌字型由外部服務 dfo.dynacw.com.tw（華康雲字型）載入（本環境被擋，未確認正式環境載入速度） — Playwright 請求記錄

### Inferences
- 多語架構已建好但內容未翻譯／未上架，對英文或簡中使用者幾乎無法取得產品資訊。
- 無搜尋功能在 9 個系列的規模尚可接受，但色號（如 SCUFF ULTRA 2232 色）無法以色號搜尋。

### Gaps
- 未量測頁面載入時間、Lighthouse 分數與無障礙檢測。
- AI guide 實際功能與回答品質未測試。

## 3. 專業資源（TDS/SDS、規格、BIM/CAD、認證、案例、樣品、B2B）

### Takeaway
有「環保認證」專頁（GREENGUARD Gold、EU Ecolabel、法國 A+、LEED v4.1、ISO 9001、碳足跡）與 6 份可下載文件、9 份系列型錄、6 個附坪數／設計公司的案例、施工驗收標準表，以及含「樣品索取」「合作洽詢」選項的詢問表單；但**沒有 TDS／SDS、BIM／CAD、規範書文字、價格**，且認證文件每份僅標示 4 KB、存放於 `/seed/` 路徑，真實性存疑。

### Cited Findings
- 環保認證頁列出：GREENGUARD 綠衛士金級（UL 2818）、歐盟生態標章（ISO 14024）、法國室內空氣等級 A+（ISO 16000 系列）、LEED 材料認證（LEED v4.1 BPDO）、ISO 9001:2015、低碳產品碳足跡標章（ISO 14067，頒發機構寫「國際碳足跡標準組織」） — [環保認證](https://continentalcoatings.com/zh-TW/certifications)
- 「認證與報告下載」：GREENGUARD 證書、環境聲明書（EPD）、第三方檢測報告彙整（VOC、重金屬、耐久性）、LEED 材料聲明、ISO 9001 證書、產品碳足跡報告，每份標示「PDF · 4 KB」；文件頁連到 `media.continentalcoatings.com/seed/document-eu-ecolabel-environmental-declaration.pdf` — [環保認證](https://continentalcoatings.com/zh-TW/certifications)、[EPD 文件頁](https://continentalcoatings.com/zh-TW/documents/eu-ecolabel-environmental-declaration)
- 認證頁沒有說明**哪一個產品**取得哪一項認證（認證以品牌層級呈現） — [環保認證](https://continentalcoatings.com/zh-TW/certifications)
- MINERAL PAINT 頁提及 ISO 21702、JIS Z 2801、JIS Z 2911 等檢測標準名稱 — [MINERAL PAINT](https://continentalcoatings.com/zh-TW/products/mineral-paint)
- 每個系列有「下載型錄」連到 `/documents/{系列}-brochure`（共 9 份，例如 LIMECRAFT 型錄指向 media 主機的 PDF） — [sitemap](https://continentalcoatings.com/sitemap.xml)、[LIMECRAFT 型錄](https://continentalcoatings.com/zh-TW/documents/limecraft-brochure)
- 產品規格欄位僅有成分、光澤、乾燥時間、包裝、適用範圍（各系列不一）；未見塗布率、膜厚、VOC 數值、耐擦洗次數、SDS 等 — 例：[SCUFF ULTRA](https://continentalcoatings.com/zh-TW/products/scuff-ultra)、[AURORA](https://continentalcoatings.com/zh-TW/products/aurora)
- 全站 HTML 搜尋「TDS／SDS／安全資料表／BIM／CAD」無結果 — 本次下載之全站頁面
- FAQ 自述：「本資料集所列系列以低氣味、低 VOC 方向規劃；實際檢測與使用限制仍以正式產品技術文件為準」 — [FAQ](https://continentalcoatings.com/zh-TW/faq)
- 施工程序頁提供驗收標準：基面平整度誤差 ≤ 2mm／2M、含水率 ≤ 8%、施工溫度 10–30℃、濕度 ≤ 85%，以及材料批號可追溯等 — [建議施工程序](https://continentalcoatings.com/zh-TW/process)
- 案例頁每案列出空間類型、風格、室內坪數、設計公司、設計師、完工時間、地點，例如「自然序曲・旅宿美學：旅宿空間、62 坪、矩作設計／陳柏旭、2024.05、台中市」 — [飯店大廳案例](https://continentalcoatings.com/zh-TW/cases/hotel-lobby-curve)
- 案例頁未標示使用了哪個產品系列或色號（本案頁文字只提到「天然石灰的斑駁層次」） — [飯店大廳案例](https://continentalcoatings.com/zh-TW/cases/hotel-lobby-curve)
- 聯絡諮詢表單欄位：姓名、電話、Email、需求類型（產品系列選擇／施工諮詢／**樣品索取**／**合作洽詢**）、產品系列（9 選 1）、空間類型、需求說明、同意隱私政策、reCAPTCHA；皆為必填（需求說明除外） — [聯絡諮詢](https://continentalcoatings.com/zh-TW/inquiry)（Playwright 讀取）
- 「關於我們」服務據點分「營業據點／經銷商／彩虹屋」分頁，列台北（南京東路五段 188 號 7 樓）、台中（台灣大道三段 251 號 5 樓）、高雄（中山二路 412 號 9 樓）營業所，電話 02-2765-4321 — [關於我們](https://continentalcoatings.com/zh-TW/about)

### Inferences
- 認證文件每份僅 4 KB、檔案放在 `/seed/` 路徑、案例與設計師照片亦在 `/seed/` 下，FAQ 出現「本資料集」字樣，顯示網站部分內容可能仍是**開發階段的示範資料**；認證是否真實取得、營業所地址與 02-2765-4321 電話是否為實際資訊，**均未驗證**，不宜直接引用為事實。
- 對建築師與營造業者而言，缺乏 TDS／SDS 與逐產品的 VOC 數據，是規格寫入（spec-in）的主要障礙。

### Gaps
- 未能下載任何 PDF（media 主機被擋），無法確認型錄與認證文件內容。
- 認證標章是否能在 UL SPOT、EU Ecolabel 資料庫查到本品牌：未查證。

## 4. 消費者資源（色彩工具、靈感、價格、購買通路、指南、FAQ）

### Takeaway
有色卡分色系瀏覽、6 個案例靈感、11 題 FAQ、施工五步驟與線上預約（可選展示中心、到府丈量、線上諮詢），對想「找人來做」的屋主友善；但**無價格、無線上購買、無調色／模擬工具、無 DIY 指南**，「經銷商／彩虹屋」通路資訊不完整。

### Cited Findings
- 產品頁色卡分色系篩選，例如 LIMECRAFT 全部 25（白色系 2、中性 8、大地 5、冷色 5、灰色 2、重點色 3）；SCUFF ULTRA 分灰白 264、紅／橙／黃／綠／藍／紫各 184、莫蘭迪 528、強調色 336 — [LIMECRAFT](https://continentalcoatings.com/zh-TW/products/limecraft)、[SCUFF ULTRA](https://continentalcoatings.com/zh-TW/products/scuff-ultra)
- 產品頁有「整頁快照」按鈕（未測試輸出） — [LIMECRAFT](https://continentalcoatings.com/zh-TW/products/limecraft)
- 預約表單：姓名、電話、Email、諮詢類型（展示中心諮詢／到府丈量評估／線上諮詢）、期望日期、時段（上午／下午／晚間 18:00–21:00）、需求說明；頁面註明「期望日期與時段尚待確認，並非已保留的時段」 — [線上預約諮詢](https://continentalcoatings.com/zh-TW/booking)
- 在本環境 reCAPTCHA 無法載入時，頁面顯示「人機驗證目前無法載入，請重新整理頁面或稍後再試」（有錯誤提示） — [線上預約諮詢](https://continentalcoatings.com/zh-TW/booking)
- FAQ 分類（系列選擇／施工流程／保養維護／預約諮詢），共 11 題；施工時間「整體工程約 3–7 個工作天」、完工後「一般可在 24–48 小時後使用」；保固「依報價與施工合約為準」；外縣市服務「依規模、工期與檔期評估」 — [FAQ](https://continentalcoatings.com/zh-TW/faq)
- 施工程序頁宣稱「全台服務：提供全台到府丈量與施工服務」與「透明保價、無隱藏費用」，但與 FAQ「外縣市需評估」說法並陳 — [建議施工程序](https://continentalcoatings.com/zh-TW/process)、[FAQ](https://continentalcoatings.com/zh-TW/faq)
- 全站未見任何價格、每坪報價或線上購物車；「最新動態」頁顯示「目前還沒有動態，敬請期待」 — [產品系列](https://continentalcoatings.com/zh-TW/products)、[最新動態](https://continentalcoatings.com/zh-TW/news)
- 會員註冊：Email＋密碼（8–128 位）＋信箱驗證碼 — [建立會員帳號](https://continentalcoatings.com/zh-TW/auth/register)

### Inferences
- 消費者旅程以「預約顧問→到府施工」為主，而非自行購買 DIY；適合預算較高、想要藝術牆效果的屋主。
- 「透明保價」卻無任何價格參考，消費者仍需等報價才能評估預算。

### Gaps
- 會員登入後有何功能（收藏色卡、追蹤預約等）未能測試（API 被擋）。
- 經銷商與「彩虹屋」分頁的內容未展開檢視。

## 5. 設計師資源（質感、色彩系列、趨勢）

### Takeaway
藝術漆系列（萊姆石、麂皮、絲絨珠光、鍍鈦金屬）質感描述與色彩分系清楚，案例可依風格篩選並附設計師資訊，另有「設計師與合作夥伴」頁；但**無年度色彩趨勢、無可下載高解析材質貼圖、無實體樣板申請流程頁面**（只能經表單選「樣品索取」）。

### Cited Findings
- 質感：LIMECRAFT 斑駁仿舊、沙岩、地平線、洞石；LUCCA 麂皮霧面；AURORA 雲母珠光絲絨；LUMI 金／鉑銀／原銅／鈦光四系 20 色並有色名（如 LM06 月光鉑、LM14 黑曜鈦）；CLEAR FINISH 半光／霧光／平光面漆可搭配 — [產品系列](https://continentalcoatings.com/zh-TW/products)、[LUMI](https://continentalcoatings.com/zh-TW/products/lumi)
- 產品頁有「延伸內容」交叉推薦（例：LIMECRAFT 推薦搭配多功能底漆、潤彩鍍膜漆、LUCCA） — [LIMECRAFT](https://continentalcoatings.com/zh-TW/products/limecraft)
- 案例篩選含 6 種風格（現代簡約、自然侘寂、精品奢華、工業理性、溫潤日式、藝術實驗） — [案例分享](https://continentalcoatings.com/zh-TW/cases)
- 「設計師與合作夥伴」頁可篩選設計師／施工團隊／經銷通路，列 7 位設計師的專長與代表案例（如李昀臻：低調奢華・質感住宅），並寫「無論您是業主、設計師或產業夥伴，康耐特皆能提供專業建議與材料支援」 — [設計師與合作夥伴](https://continentalcoatings.com/zh-TW/designers)
- 首頁電子報宣稱提供「最新產品資訊與設計靈感」，但最新動態頁無內容 — [首頁](https://continentalcoatings.com/zh-TW)、[最新動態](https://continentalcoatings.com/zh-TW/news)

### Inferences
- 設計師人像照片放在 `/seed/` 路徑，人名與設計公司（如澄境設計、矩作設計）是否為真實合作對象**未驗證**。
- 缺乏設計師專屬登入資源區（樣板、材質檔、報價）是對專業設計師的明顯缺口。

### Gaps
- 未見色彩趨勢報告、材質貼圖（texture map）、Pantone／NCS 對照。

## 6. 四類受眾優缺點評估

### Takeaway
本站對**居家業主**與**室內設計師**最有用（質感展示、案例、預約施工），對**建築師**與**營造／建設公司**最弱（無 TDS/SDS/BIM/規範文字，認證文件真實性存疑，無外牆／大型工程產品）。英文、簡中版內容空白，限制非繁中使用者。

### Cited Findings
**(1) 消費者／屋主**
- 優點：五步驟施工流程與驗收標準透明 — [建議施工程序](https://continentalcoatings.com/zh-TW/process)；線上預約可選到府丈量與晚間時段 — [線上預約諮詢](https://continentalcoatings.com/zh-TW/booking)；FAQ 回答施工天數、入住時間、潮濕空間、保養 — [FAQ](https://continentalcoatings.com/zh-TW/faq)；兒童房適用的礦物塗料、「即刷即住」訴求 — [MINERAL PAINT](https://continentalcoatings.com/zh-TW/products/mineral-paint)、[關於我們](https://continentalcoatings.com/zh-TW/about)
- 缺點：無價格與購買通路；無色彩模擬工具；FAQ 對 VOC 與保固只說「以正式技術文件／合約為準」；最新動態空白 — [FAQ](https://continentalcoatings.com/zh-TW/faq)、[最新動態](https://continentalcoatings.com/zh-TW/news)

**(2) 建設公司／營造與統包**
- 優點：驗收標準量化（平整度、含水率、溫濕度） — [建議施工程序](https://continentalcoatings.com/zh-TW/process)；SCUFF ULTRA 標示高人流、商辦、飯店適用與乾燥時間 — [SCUFF ULTRA](https://continentalcoatings.com/zh-TW/products/scuff-ultra)；詢問表單有「合作洽詢」 — [聯絡諮詢](https://continentalcoatings.com/zh-TW/inquiry)
- 缺點：產品皆限室內，無外牆、防水、地坪；無塗布率、包裝容量、交期、大宗報價；無 TDS／SDS — 各[產品頁](https://continentalcoatings.com/zh-TW/products)

**(3) 建築師**
- 優點：品牌層級列出 GREENGUARD Gold、LEED v4.1、EPD、法國 A+ 等並標註標準編號，提供 LEED 材料聲明下載入口 — [環保認證](https://continentalcoatings.com/zh-TW/certifications)
- 缺點：認證未對應到個別產品；文件僅 4 KB 且位於 `/seed/` 路徑（未能開啟驗證）；無 BIM／CAD、無規範書範本、無性能測試數值 — [環保認證](https://continentalcoatings.com/zh-TW/certifications)

**(4) 室內／表面設計師**
- 優點：藝術漆質感多元（萊姆石、麂皮、絲絨珠光、鍍鈦）、色系分類與色號完整 — [產品系列](https://continentalcoatings.com/zh-TW/products)；案例可依空間與風格篩選並附坪數與設計師 — [案例分享](https://continentalcoatings.com/zh-TW/cases)；有設計師夥伴頁與樣品索取選項 — [設計師與合作夥伴](https://continentalcoatings.com/zh-TW/designers)、[聯絡諮詢](https://continentalcoatings.com/zh-TW/inquiry)
- 缺點：案例未標示使用的系列與色號 — [飯店大廳案例](https://continentalcoatings.com/zh-TW/cases/hotel-lobby-curve)；無材質貼圖下載與趨勢內容；行動版 AI guide 浮動按鈕遮擋輪播控制 — [首頁](https://continentalcoatings.com/zh-TW)

### Inferences
- 整體看來網站處於「設計完成、內容尚未完全上線」階段（三語外殼、空白動態、seed 資料、4 KB 文件）；評估時應區分「介面設計佳」與「資料可信度未驗證」。

### Gaps
- 未能測試表單實際送出、會員功能、PDF 內容、AI guide；未與其他三個品牌網站做並排量測（由其他研究者負責）。
