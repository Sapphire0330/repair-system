# Caparol（caparol.de，DAW SE 旗下）網站研究筆記

> **研究方法與限制（請先讀）**
> - 研究日期：2026-11-30。本版為**改寫版**：先前版本因網站被封鎖，只能根據搜尋結果整理；這次已實際瀏覽 `https://www.caparol.de/`，並回頭驗證、修正先前內容。
> - 瀏覽方式：用 `curl` 下載約 50 個頁面與 PDF，再用 Playwright（Chromium）處理需要 JavaScript 的頁面，包括 A–Z 產品清單展開、經銷商查詢、BIM 嵌入、站內搜尋，以及 iPhone 13 尺寸（390×664）的手機檢視。原始下載檔只存在暫存目錄，未放進儲存庫。
> - **標記方式**：
>   - **〔觀察〕**：本次直接開啟頁面或 PDF 看到的內容。
>   - **〔先前搜尋〕**：沿用舊版筆記、只有搜尋索引作依據，本次沒有再驗證。
>   - **〔修正〕**：本次觀察結果推翻或更正了舊版說法。
> - **仍無法連線的子網域**：本研究環境的代理伺服器只允許 `www.caparol.de` 與 `caparol.de`。以下網域連線失敗（HTTP 000），**這是環境限制，不代表網站故障**，相關內容維持〔先前搜尋〕或標為未驗證：
>   - `colours.caparol.de`（Colourpicker）
>   - `materials.caparol.de`、`materialstudio.caparol.de`（Materialstudio）
>   - `capadata.caparol.de`（CAPAdata 2.0）
>   - `spectrum.caparol.io`（Spectrum Web）
>   - `www.caparol-productfinder.de`、`www.caparol-shop.de`、`www.caparol-club.de`、`colours-that-care.caparol.de`
>   - 另外，BIM 檔案透過嵌入的 bimobject.com 提供，本次沒有開啟。
> - **地區判斷的副作用**：網站把本環境的連線判斷為「從奧地利連入」，因此每頁都跳出「改去 Synthesa.at？」的提示（Synthesa 是集團在奧地利的品牌）。從台灣連入時是否會出現類似提示，無法驗證。

## 1. 品牌定位與產品線（外牆、室內、ETICS／外保溫、地坪、木材／金屬、效果塗裝）

### Takeaway
〔觀察〕Caparol.de 是**專業通路取向**的建築塗料與表面系統網站：

- 首頁預設進入「Fachhandwerker & Handel」（油漆技工與經銷）專區。
- 產品目錄分為 11 個產品類別，另有 10 個應用情境入口。範圍涵蓋底漆、塗料、灰泥／批土、建築用漆／Lasur、可塗裝壁材、裝飾性內牆技法、Capatect 外牆與保溫系統、構造式外牆（Konstruktive Fassade）、吸音系統、古蹟維護與建築防護。
- 英文版首頁明確提到地坪塗料（floor coatings）。德文主選單沒有「地坪」類別，但首頁的研討會清單有「Bodenbeschichtungen im Industrie-, Gewerbe- und Verwaltungsbau」（工業、商業與辦公建築的地坪塗裝）線上講座。
- 舊版說「找不到地坪產品線」，需要修正：**網站提到地坪塗料，但沒有獨立的地坪主分類**。

### Cited Findings
- 〔觀察〕首頁 `<title>`：「Hochwertige Farben, Lacke, Lasuren & Putze von Caparol, Deutschlands führendem Hersteller auf dem Gebiet Bautenanstrichmittel.」（德國建築塗料領域的領導製造商）— [caparol.de](https://www.caparol.de/)
- 〔觀察〕主選單的「Produkte」有以下入口：
  - 頂部：Produkte von A–Z、Übersicht、Productfinder（外連 caparol-productfinder.de）、Technische Informationen。
  - 產品類別：Grundierungen/Imprägnierungen、Farben、Putze/Spachtelmassen、Bautenlacke/-lasuren、Wandbeläge zum Beschichten、Dekorative Innenwand-Techniken、Capatect Fassaden- und Dämmtechnik、Konstruktive Fassade、Akustiksysteme、Baudenkmalpflege、Bautenschutz。
  - 應用情境：Fassaden、Histolith（古蹟）、Gesund wohnen、Grundierungen、Holz und Metall schützen、Innenräume gestalten、Nachhaltig leben、Rationell arbeiten、Raumakustik verbessern、Wärmedämmung。
  - 來源 — [Produkte](https://www.caparol.de/produkte)
- 〔觀察〕英文版首頁介紹的範圍：「paints, enamels, glazes and plasters … ETICS, acoustic systems and building protection products, floor coatings as well as products for corrosion protection and concrete repairs」，並說產品可透過「more than 300 wholesale partners」購得 — [caparol.de/en](https://www.caparol.de/en)
- 〔觀察〕首頁主視覺輪播（2026-11）：
  - Indeko-plus「Goldbären」促銷（02.11–30.11.2026）
  - 2027 年流行色預告
  - 新色卡 3D-EXTERIOR A1 與 3D-INTERIOR
  - 矽樹脂外牆塗料
  - 「Aus Capadur wird jetzt CapaWood®」（木器產品改名）
  - Sylitol® Mineral Pro 新款室內矽酸塗料
  - E.L.F. plus 技術
  - CapaMaXX Pro
  - 來源 — [caparol.de](https://www.caparol.de/)
- 〔觀察〕品牌標語為「CAPAROL. The power of surface.」（各頁頁尾）；活動頁為「Erlebe die Power」 — [Erlebe die Power](https://www.caparol.de/erlebe-die-power)
- 〔觀察〕Wärmedämmung（保溫）子選單包括：
  - Capatect Injektionsverfahren（注入工法，宣稱「比拆除便宜最多 60%」）
  - Capatect Fassadensysteme，含「mit natürlichem Schutzkonzept」系列
  - CAD-Konstruktionsdetails、WDVS-Planungsatlas、WDVS digital
  - Brandschutz bei WDVS（外保溫防火）
  - GEG（德國建築能源法）、Entsorgung（廢棄處理）
  - 來源 — [首頁選單](https://www.caparol.de/)；[Wohnungswirtschaft](https://www.caparol.de/wohnungswirtschaft)
- 〔先前搜尋〕其他項目（本次未逐一開啟）：
  - Capatect Systemfinder、Capatect Photovoltaik、Capapor 線板、NATURE WOOD 木纖維保溫 — [Capatect Systemfinder](https://www.caparol.de/fassadensysteme-uebersicht)；[Capatect Photovoltaik](https://www.caparol.de/architekt-und-planer/planung/systeme-und-produkte/capatect-photovoltaik)；[Nature Wood](https://www.caparol.de/architekt-und-planer/gestaltung/nature-wood)
  - 〔觀察〕建築師專區首頁的「Planung」段落也提到「Faserbeton und Photovoltaik」（纖維混凝土與光電）— [Architekt und Planer](https://www.caparol.de/architekt-und-planer)
- 〔觀察〕健康居住：E.L.F. plus（不含防腐劑）、礦物性產品、Sylitol Bio-Innenfarbe — [首頁選單](https://www.caparol.de/)；[Sylitol Bio-Innenfarbe（EN）](https://www.caparol.de/en/product-range/paints/interior-paints/mineral-paints/sylitolr-bio-innenfarbe)〔先前搜尋〕
- 〔觀察〕效果塗裝：首頁介紹「Die Suchmaschine für Kreativtechniken – Intuitiv zur Wunschoberfläche」；Ratgeber 有義大利式、威尼斯式、Stucco Antico、清水模感與大理石感等鏝刀技法教學 — [Kreativtechniken 搜尋](https://www.caparol.de/produkte/innenraeume-gestalten/kreative-innenwandgestaltung/die-suchmaschine-fuer-kreativtechniken)；[Betonoptik](https://www.caparol.de/ratgeber/praxis-tipps/spachteltechnik-betonoptik)
- 〔觀察〕創新與其他：
  - Paint Buddy 噴塗機器人 — [Paint Buddy](https://www.caparol.de/paint-buddy)
  - NAST 低霧化噴塗漆 — [NAST](https://www.caparol.de/produkte/holz-und-metall-schuetzen/lackieren/wasserverduennbare-lacke/nast-nebelarme-spritztechnologie)
  - 〔先前搜尋〕Obernice — [Obernice](https://www.caparol.de/oberflaeche-obernice)
- 〔先前搜尋〕母公司為 DAW SE（Ober-Ramstadt）；DIY 品牌為 Alpina — [DAW 品牌頁](https://www.daw.de/en/brands)

### Inferences
- 產品可以依「材料類別」或「應用情境」兩種方式瀏覽（已觀察到），對熟悉產品的專業人士和以問題為出發點的使用者都算友善。
- 產品類別相當廣（吸音、古蹟、纖維混凝土外牆、光電外牆），與 Nippon 或 Dulux 偏重塗料的網站不同，比較接近「建築表面系統供應商」。

### Gaps
- 地坪塗料在 caparol.de 上沒有主分類，可能歸在 Bautenschutz 或集團的 Disbon 品牌，本次未深入確認。
- Productfinder（caparol-productfinder.de）無法連線。

## 2. 導覽、語言、搜尋、行動版、B2B／B2C 區分

### Takeaway
〔觀察〕網站頂部有「**Caparol für …**」切換列，只有三個專區：「Fachhandwerker & Handel」（預設）、「Architekt & Planer」、「Wohnungswirtschaft」。**沒有消費者專區。**

首次造訪時會跳出受眾問卷，問「Sie sind …」（您是誰）。選項中雖有「Privatkunde」（一般消費者），但在 HTML 中它對應的網址是 `/`，與「Fachhandwerker」相同，等於選了之後還是看專業版首頁。舊版筆記把 `/ratgeber/` 推斷為「消費者指南」，**需要修正**：該頁標題寫的是「Ratgeber für Maler & Profis」（給油漆工與專業人士的指南）。

站內搜尋可用，而且會索引 PDF。手機版是響應式設計，沒有水平捲動，但固定頁首與彈出視窗占掉大量畫面。英文版只是精簡版，**沒有中文**。

### Cited Findings
- 〔觀察〕切換列文字：「Caparol für | Fachhandwerker & Handel | Hier zum Bereich wechseln: Fachhandwerker & Handel | Architekt & Planer | Wohnungswirtschaft」 — [caparol.de](https://www.caparol.de/)
- 〔觀察〕受眾問卷（fancybox 彈出視窗）有 7 個選項：Fachhandwerker、Farbengroßhandel、Facheinzelhandel、Architekt & Planer、Wohnungswirtschaft、Privatkunde、Sonstige。HTML 中各選項對應的網址：
  - Facheinzelhandel → `/service/facheinzelhandel`
  - Architekt & Planer → `/architekt-und-planer`
  - Wohnungswirtschaft → `/wohnungswirtschaft`
  - **Privatkunde、Fachhandwerker、Farbengroßhandel、Sonstige → `/`**
  - 如果沒有勾選「儲存」，每次載入頁面都會再跳出 — [caparol.de](https://www.caparol.de/)
- 〔觀察〕〔修正〕Ratgeber 頁標題為「Ratgeber für Maler & Profis – Fachwissen, Tipps & Materialkunde」，分 Praxis-Tipps、Materialkunde、Expertenwissen、Gut zu wissen 四類，在選單中約有 57 篇子頁 — [Ratgeber](https://www.caparol.de/ratgeber)
- 〔觀察〕德文主選單有四大項：Produkte／Ratgeber／Gestaltung／Service。頂部另有 Home、DAW、Unternehmen、Nachwuchsförderung、Aktuelles、Leitthemen（Gesundheit、Design、Effizienz、Nachhaltigkeit），以及 DE／EN 語言切換。巨型選單（mega menu）在 HTML 中有數百個連結，Service 下有 18 個子項 — [caparol.de](https://www.caparol.de/)；[Service](https://www.caparol.de/service)
- 〔觀察〕建築師專區有自己的選單：Fortbildung、Architektur Award、Nachhaltigkeit，以及 Entwurf → Gestaltung → Planung → Services & Tools 的「PLANUNGSstudio」專案階段結構 — [Architekt und Planer](https://www.caparol.de/architekt-und-planer)
- 〔觀察〕**站內搜尋**：使用 TYPO3 ke_search（`/suche?tx_kesearch_pi1[sword]=…`）。
  - 搜尋「Indeko-plus」得到 29 筆（產品 28、下載 1），結果直接列出 TI、SD、NDB 等 PDF 連結。
  - 搜尋「Sicherheitsdatenblatt」約需 4.9 秒，並列出大量 SD PDF。
  - 英文版另有 `/en/search`。
  - 來源 — [搜尋 Indeko-plus](https://www.caparol.de/suche?tx_kesearch_pi1%5Bsword%5D=Indeko-plus)
- 〔觀察〕**手機版（iPhone 13 尺寸，390px 寬）**：
  - 首頁與產品頁 `scrollWidth` 都等於 390，沒有水平溢出，屬於響應式設計。
  - 首頁全長約 9,866px。
  - 受眾問卷幾乎占滿整個螢幕，「ANGABEN SPEICHERN」（儲存）按鈕在首屏之外。
  - 捲動後，固定頁首（「CAPAROL APP – ZUR APP」橫幅、「Caparol für Fachhandwerker & Handel」紫色列、Logo、漢堡選單）約占畫面上方 1/3，右側另有固定的聯絡按鈕。
  - 舊版筆記推測的 `?noMobile=1` 獨立手機站，本次沒有觀察到；現行網站是同一套響應式版面。
  - 來源 — [caparol.de](https://www.caparol.de/)；[Indeko-plus](https://www.caparol.de/produkte/farben/innenfarben/nassabriebklasse-1-stumpfmatt-scheuerbestaendig/indeko-plus)
- 〔觀察〕**英文版的完整度**：
  - 英文首頁選單只有 Product range、Technology、Design、Service、Company、News。**沒有建築師與住宅產業的獨立專區**：`/en/architekt-und-planer` 回傳 404，只有「To Architects」「To Housing Industry」連回德文頁。
  - 英文版的 technology／design 選單連結約 7 個，德文版的 Ratgeber 與 Gestaltung 選單連結約 132 個。例如英文「Good to know」只有一篇（Fire protection with ETICS），德文「Gut zu wissen」有 17 篇。
  - 英文 Inspiration 只到 trend-2022（另有 trend-2017、trend2018），沒有 2023–2027 的流行色頁。
  - 即使在英文頁面，受眾問卷仍顯示德文（「Wir möchten Ihnen die besten Inhalte … Sie sind Fachhandwerker…」），只有按鈕翻成「Save preferences」。
  - `/en/service/colour-design` 的 `<title>` 仍是德文「Farbdesign Architektur: Individuelle Farb- & Materialkonzepte」，內文則已是英文。
  - 網址拼錯 `/en/service/specialist-wholsale` 的問題仍在（頁面 H1 是「Retail Dealership」），內文還混有德文「Fachwissen」。
  - 來源 — [EN 首頁](https://www.caparol.de/en)；[EN Good to know](https://www.caparol.de/en/technology/good-to-know)；[EN Inspiration](https://www.caparol.de/en/design/inspiration)；[EN Colour design](https://www.caparol.de/en/service/colour-design)；[Specialist wholsale](https://www.caparol.de/en/service/specialist-wholsale)
- 〔修正〕舊版筆記說 `/en/design/colour-collections/3d-system-plus` 的標題仍是德文，本次觀察**已改為英文**（title：「3D System PLUS」，內文為英文）— [3D System PLUS（EN）](https://www.caparol.de/en/design/colour-collections/3d-system-plus)
- 〔觀察〕**產品頁的英文版**相當完整：例如 Indeko-plus 英文頁有完整技術說明，並附英文 TI（TI_Indeko_EN.pdf）、英文 NDB 與多份英文 SDS — [Indeko-plus（EN）](https://www.caparol.de/en/product-range/paints/interior-paints/wet-abrasion-class-1-matt-scrub-resistant/indeko-plus)
- 〔觀察〕語言切換只有 DE／EN。整個網站沒有發現中文（繁體或簡體）內容。
- 〔先前搜尋〕第三方品牌目錄（非官方）提到 2017 年成立德爱威（中国）有限公司 — [CNPP](https://www.cnpp.cn/pinpai/148261.html)
- 〔觀察〕新舊網址並存的情況仍在：
  - 流行色有 `/gestaltung/inspiration/trend-2025` 與 `/gestaltung/trendfarben/trendfarben-2025` 兩套，建築師專區另有 `/architekt-und-planer/entwurf/inspiration/trend-2026`。
  - `/architekt-und-planer/inspiration-information/nachhaltigkeit` 會轉址到 `/architekt-und-planer/nachhaltigkeit`。
  - `/produkte/technische-informationen` 會轉址到 `/produkte`。
  - 來源 — [首頁選單](https://www.caparol.de/)；[Nachhaltigkeit（Planer）](https://www.caparol.de/architekt-und-planer/nachhaltigkeit)

### Inferences
- 網站的 B2B／B2C 區分很明確，但**沒有真正的 B2C 區**：消費者只能在專業網站裡自己找內容。這和集團把 DIY 交給 Alpina 的品牌分工一致。
- 受眾問卷收集了「Privatkunde」的選擇，但沒有對應的內容，比較像是用來分析受眾的資料，而不是導覽功能。這是推論。
- 搜尋會索引 PDF，對專業使用者很實用；結果依產品與下載分頁，可以直接拿到技術文件。

### Gaps
- 沒有做正式的無障礙檢測或載入速度量測（只測到單頁 curl 約 1.8–4.9 秒）。
- 沒有測試從台灣 IP 連入時的地區導向行為。

## 3. 專業資源：TDS/SDS、Ausschreibungstexte、BIM/CAD、EPD/永續認證、規劃服務、FarbDesignStudio、參考案例、色樣

### Takeaway
〔觀察〕產品頁的技術文件非常完整。以 Indeko-plus 為例，產品頁分為 Produktbeschreibung、Verarbeitung、Hinweise、Downloads、Referenzen、Farbtöne、Video、Patente 等分頁，下載區提供：

- **Technische Information**（即 TDS，本次確認存在；舊版說「搜尋沒有直接出現 TDS 檔案」，需要修正）
- 噴塗資料表
- **Nachhaltigkeitsdatenblatt**（永續資料表）
- **EPD 符合性聲明**
- 各基底的 **SDS**
- AgBB 排放檢測報告、**Blauer Engel 證書**、耐消毒劑測試、abP 防火檢驗報告
- 直接連到 CAPAdata 的標單文字

CAD 細部提供 **DWG 與 PDF**（舊版 Gap 已解決），BIM 物件透過 bimobject.com 嵌入。

### Cited Findings
- 〔觀察〕**產品頁結構（Indeko-plus）**：
  - 技術資料：DIN EN 13300 特性值（濕磨耗 R-Klasse 1、遮蓋力 Klasse 1 at 8 m²/l、粒徑 S1）、光澤 G4 Stumpfmatt、密度約 1.4 g/cm³、依 TI 606 的室內／戶外適用矩陣、包裝規格（2.5／5／12.5 l；ColorExpress 1.25–12.5 l）、調色說明。
  - 頁面另有「Ausschreibungstext」連結，指向 `capadata.caparol.de/suche?Suchbegriff=Indeko-plus`。
  - 來源 — [Indeko-plus](https://www.caparol.de/produkte/farben/innenfarben/nassabriebklasse-1-stumpfmatt-scheuerbestaendig/indeko-plus)
- 〔觀察〕**下載區（Indeko-plus）**：
  - Technische Information Nr. 310 — [TI_310.pdf](https://www.caparol.de/caparol_pim_import/caparol_de/products/ti/2736/TI_310.pdf)（PDF 可下載，第一頁為「TECHNISCHE INFORMATION NR. 310」）
  - 噴塗資料表、TI 606 適用範圍定義
  - Nachhaltigkeitsdatenblatt — [NDB](https://www.caparol.de/caparol_pim_import/caparol_de/products/ndb/301321/NDB_DE_000371_24wipnulv.pdf)
  - EPD Konformitätserklärung
  - SDS：一份本品加 Basis 1/2/3 共四份 — [SDS](https://www.caparol.de/caparol_pim_import/caparol_de/products/sd/266502/SD_DE_000371_24wipnulv.pdf)
  - AgBB 排放 — [AgBB](https://www.caparol.de/caparol_pim_import/caparol_de/products/misc/273817/8-0257_Indeko-plus_AgBB_Q-02022-701-010.pdf)
  - Blauer Engel 證書 — [Blauer Engel](https://www.caparol.de/caparol_pim_import/caparol_de/products/misc/281875/8-0266_Indeko-plus_Zertifikat_Blauer_Engel.pdf)
  - 耐消毒劑測試、兩份 abP 檢驗報告（檔名不易辨識：「abP_P-BAY26-04309_-10_B1_fuer_Capaver_..pdf」）
- 〔觀察〕**EPD 的性質**：Indeko-plus 的「EPD Konformitätserklärung」（2026-05-18）是 DAW SE 自行聲明，表示產品屬於 **VdL（德國塗料油墨工業協會）業界 Muster-EPD** 的涵蓋範圍，不是產品專屬 EPD。
  - EPD 名稱「Innenwandfarben auf Dispersionsbasis, Nassabriebbeständigkeit Klasse 1」
  - 程序持有者 IBU，編號 EPD-VDL-20240617-IBN1-DE，有效至 02.06.2030
  - 來源 — [EPD 符合性聲明](https://www.caparol.de/caparol_pim_import/caparol_de/products/ndb/310997/NDB_EPD_Konformitaetserklaerung-Caparol-Indeko-plus-2026-05-18.pdf)
- 〔觀察〕英文版有集中的「EPD Download」頁，約列出 72 份「EPD Konformitätserklärung」（檔名仍是德文），例如 Sylitol PremiumSilikat、Sylitol Mineral Pro、Sylitol Bio-Innenfarbe — [EPD Download（EN）](https://www.caparol.de/en/epd-download)
- 〔先前搜尋〕部分產品有專屬 EPD，例如 Original Meldorfer 外牆飾面（2018）— [Meldorfer EPD](https://www.caparol.de/fileadmin/data/data_planungsstudio/pdf/ORIGINAL_MELDORFER_EPD.pdf)；natureplus 認證 — [Sylitol Bio natureplus](https://www.caparol.de/caparol_pim_import/caparol_de/products/misc/115200/8-0074_Sylitol_Bio-Innenfarbe_Nr._0602-0703-023-2.pdf)
- 〔觀察〕**永續頁（建築師專區）**：標題「Fakten statt Greenwashing」（用事實取代漂綠）。頁面提到：
  - Indeko-plus 1985 年推出，是全球第一款低排放、無溶劑室內塗料。
  - 現在以質量平衡法（Massenbilanz）用 100% 再生原料取代化石原料製造黏結劑，CO₂ 最多可減少 62%。
  - 來源 — [Nachhaltigkeit](https://www.caparol.de/architekt-und-planer/nachhaltigkeit)
- 〔觀察〕**CAD-Konstruktionsdetails**：
  - 免費圖庫，格式為 **pdf 與 dwg**。
  - 先選 Segment（WDVS、Faserbeton、Kombinationsfassade、Sockel- und Perimeterdämmung、VHF、Putzsystem、Innen），再選 Kategorie。
  - 使用條款說明這些圖是「allgemeine planerische Vorschläge」（一般性規劃建議）。
  - 來源 — [CAD-Konstruktionsdetails](https://www.caparol.de/service/cad-konstruktionsdetails)
- 〔觀察〕**BIM**：頁面寫「die wichtigsten WDV-Systeme von Caparol als BIM-Objekte in den Formaten .rvt und .pln kostenfrei」（主要外保溫系統的免費 BIM 物件，格式為 .rvt 與 .pln）。下載介面是嵌入的 iframe（`bimobject.com/de/embed/caparol/privatecloud/caparol-main-cloud`），本次沒有開啟 — [BIM](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/bim-objekte)
- 〔觀察〕**標單文字（CAPAdata 2.0）**：
  - 建築師版：免費，有對話式 LV（工程量清單）設定器、預設系統構造、技術資料表與 **Richtpreisangaben（參考價格）**，涵蓋油漆、外牆保溫、建築防護等工種，一鍵匯出到 AVA 軟體 — [CAPAdata 2.0（Planer）](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/capadata-20)
  - 油漆技工版：另含工時、工資、材料計算，可匯出到技工軟體，也可把 CAD 細部與照片整合成 PDF；聯絡信箱為 ausschreiben@daw.de — [Ausschreibungssoftware](https://www.caparol.de/service/digitaler-service/ausschreibungssoftware)
  - capadata.caparol.de 本身無法連線。
- 〔先前搜尋〕標單文字也收錄在 heinze.de — [heinze.de](https://www.heinze.de/ausschreibungstext/systeme-glatte-wand/44660535/)
- 〔觀察〕**FarbDesignStudio**：
  - 為外牆與室內製作量身訂做的色彩與材質概念，「über 800 Objekte im Jahr」（每年超過 800 件），從單棟到整個社區或城市的色彩總體規劃。
  - 〔修正〕舊版依搜尋摘要寫「每年超過 1,000 個專案」，與現行頁面不符。
  - 來源 — [Unser Leistungsspektrum](https://www.caparol.de/gestaltung/farbdesignstudio/unser-leistungsspektrum)
- 〔觀察〕Farbdesign 服務頁：有個人色彩諮詢（電話、Email 或到現場），成果以色彩計畫與色樣呈現，服務對象為規劃者與技工。頁面**沒有列出價格** — [Farbdesign](https://www.caparol.de/service/farbdesign)；英文版內容相同 — [Colour design（EN）](https://www.caparol.de/en/service/colour-design)
- 〔先前搜尋〕唯一找到的價目表是 2014 年版，很可能已過時 — [2014 Preisliste](https://www.caparol.de/fileadmin/data/pdf/Service/140613_Leistungsstufen_Preisliste_FDS.pdf)
- 〔觀察〕**參考案例**：
  - 分為 10 類：Wohnbauten、Gastronomie/Hotel、Büro/Verwaltung、Gewerbe/Handel、Kulturbauten、Baudenkmäler、Kindergärten/Schulen、Sport/Freizeit、Gesundheit/Soziales、Verkehrsbauten。
  - 有「Referenzen im Fokus」精選，例如「Buchhandlung wird Cocktailbar」。
  - 住宅產業專區有「Referenz des Monats」（每月案例）。
  - 建築師專區預告參加 BAU 2027（2027 年 1 月 11–15 日，A1 館 522 攤位）。
  - 來源 — [Referenzen Wohnbauten](https://www.caparol.de/gestaltung/referenzen/wohnbauten)；[Wohnungswirtschaft](https://www.caparol.de/wohnungswirtschaft)；[Architekt und Planer](https://www.caparol.de/architekt-und-planer)
- 〔先前搜尋〕Architektur Award 2026 得獎者、Objekt-Highlights — [Preisträger 2026](https://www.caparol.de/architekt-und-planer/caparol-architektur-award/preistraeger-2026)；[Objekt-Highlights](https://www.caparol.de/architekt-und-planer/inspiration-information/objekt-highlights)
- 〔觀察〕**聯絡與業務**：「Beratung」頁集中列出聯絡窗口：
  - KundenServiceCenter：kundenservicecenter@caparol.de、+49 6154 71-71710
  - Akademie、建築諮詢、Caparol Club、Tönservice、FarbDesignStudio 各自的窗口
  - 來源 — [Ansprechpartner finden](https://www.caparol.de/ansprechpartner-finden)
- 〔觀察〕Akademie 研討課程：首頁列出 2026-12 的線上與實體課程（辦公室色彩策略、陽台翻修、工地準備、地坪塗裝）；Service 下分技工、經銷商、建築師與住宅產業的研討課程 — [caparol.de](https://www.caparol.de/)；[Akademie](https://www.caparol.de/service/akademie)
- 〔先前搜尋〕ColorReaderPRO 藍牙測色儀 — [ColorReaderPRO](https://www.caparol.de/service/digitaler-service/colorreaderpro)
- 〔觀察〕Service 的其他工具：U-Wert Rechner（U 值計算）、Akustikrechner（吸音計算）、CapaWood Protection Planner、Mediendatenbank（媒體資料庫）、Untersuchungskoffer（基材檢測工具箱）、Baustellen-Service（含 OneWay 容器、筒倉與機械、保溫板回收）— [Service](https://www.caparol.de/service)

### Inferences
- 一個產品頁就能取得 TDS、SDS、NDB、EPD 聲明、標章證書、檢驗報告與標單文字，對德國專業規劃與採購流程非常完整，是本研究中最強的一面。
- 「EPD」多半是對業界 Muster-EPD 的符合性聲明，不是產品專屬 EPD。做 LCA 或綠建築申請的使用者，必須理解兩者的差別。
- 部分下載檔名（如 abP 檔）不易閱讀，非德國使用者難以判斷內容。

### Gaps
- BIM 物件清單與檔案細節在 bimobject 嵌入頁中，本次未開啟。
- CAPAdata、Materialstudio、Colourpicker 都無法連線，介面無法驗證。
- FarbDesignStudio 的現行價格，網站上沒有看到。

## 4. 消費者資源：色彩工具、靈感、購買通路、指南、價格

### Takeaway
〔觀察〕網站沒有消費者專區，也**沒有線上購買塗料的功能**。「Caparol Shop」是**周邊商品店**，不是塗料商店（舊版沒有釐清）。

消費者可用的資源有：

- Ratgeber 文章（但定位是給專業人士）
- 流行色
- Spectrum 視覺化工具（以專業人士為訴求）
- 經銷商與油漆工查詢（德國境內，運作正常）

### Cited Findings
- 〔觀察〕〔修正〕Caparol Shop 頁：「In sechs spannenden Produktwelten … rund um Baustelle, Büro & Geschäft … Nützliches für unterwegs oder Witziges für Kinder」，商品類別例如「Elefanten-Parade」「Damen-Wahl」「Freu-Zeit」，連到外部 caparol-shop.de（無法連線），**是周邊商品，不是塗料** — [Caparol Shop](https://www.caparol.de/service/caparol-shop)
- 〔觀察〕產品頁沒有價格，也沒有購買按鈕，只有包裝規格與調色說明。3D-System PLUS 色卡頁有「jetzt kaufen」（立即購買），說明為「erhältlich in der Caparol Welt」 — [Indeko-plus](https://www.caparol.de/produkte/farben/innenfarben/nassabriebklasse-1-stumpfmatt-scheuerbestaendig/indeko-plus)；[3D-System PLUS](https://www.caparol.de/gestaltung/farbtonkollektionen/3d-system-plus)
- 〔觀察〕**Händlersuche（經銷商查詢）**：
  - 需要 JavaScript；Google Maps 預設停用，需同意後才載入。
  - 輸入欄位為「PLZ, Ort, Strasse」（郵遞區號、城市、街道），可篩選經銷商類型（Facheinzelhändler／Großhändler 等）與服務（例如 ColorExpress 調色）。
  - 輸入 64372（Ober-Ramstadt）會列出依距離排序的店家清單，例如「Farben-Markt DANZ … 1.49 km」、Darmstadt 多家店。
  - 來源 — [Händlersuche](https://www.caparol.de/service/haendlersuche)
- 〔觀察〕**Fachhandwerkersuche（油漆工查詢）**：頁面寫明只有 **Caparol Club 會員**才會出現在查詢結果中（「…sichtbar sein? Dann melden Sie sich jetzt kostenlos an und werden Mitglied im Caparol Club」）— [Fachhandwerkersuche](https://www.caparol.de/service/fachhandwerkersuche)
- 〔觀察〕Spectrum：
  - 網頁版色彩與表面視覺化工具（spectrum.caparol.io），可「fotorealistisch」模擬室內與外牆。
  - Basic 版免登入，Pro 版需登入。
  - 文案以「Ihnen als Profi」（您作為專業人士）為訴求，主打客戶諮詢。
  - 本次無法連到工具本身。
  - 來源 — [Spectrum](https://www.caparol.de/gestaltung/spectrum)
- 〔先前搜尋〕SPECTRUM_mobile App、Caparol App 的 Shop Finder — [SPECTRUM_mobile](https://www.caparol.de/service/digitaler-service/spectrum-mobile)；[Caparol App（EN）](https://www.caparol.de/en/service/digital-service/smartphone-apps)
- 〔觀察〕手機版頁首固定有「CAPAROL APP – ZUR APP」安裝橫幅 — [caparol.de](https://www.caparol.de/)
- 〔觀察〕Ratgeber 的「Gut zu wissen」有「Hilfe bei der Farbauswahl」「Inspiration für Wandfarben」「Wandgestaltung mit Farbe」「Hellbezugswert」等文章；Expertenwissen 有依色系（米色、藍、灰、綠、黑）的色彩文章與「Schimmel stoppen」（防霉）。內容對屋主也有用，但頁面定位是專業人士 — [Ratgeber](https://www.caparol.de/ratgeber)
- 〔先前搜尋〕Colourpicker 可線上訂購最多 5 張色卡（本次無法連線）— [Colourpicker](https://colours.caparol.de/?colorset=1&ordercs=0&pimid=677&region=de)
- 〔觀察〕首頁促銷「INDEKO-PLUS KAUFEN UND GOLDBÄREN SICHERN」（買 Indeko-plus 送小熊軟糖），對象是透過經銷商購買的使用者 — [caparol.de](https://www.caparol.de/)

### Inferences
- 消費者的購買路徑是「在網站找靈感或技術資訊 → 用郵遞區號找德國經銷商或 Club 會員油漆工」。對台灣消費者來說，經銷商與油漆工查詢實際上無法使用。
- 在 2026-11 首頁上，沒有看到用量計算器或面向消費者的價格資訊。

### Gaps
- 沒有測試以台灣地址查詢經銷商（預期沒有結果，但未驗證）。
- 沒有逐頁確認是否有塗料用量計算器（Verbrauchsrechner）；Service 選單中沒有這一項。

## 5. 設計師靈感：色彩系統、紋理、趨勢

### Takeaway
〔觀察〕色彩系統是 Caparol 的強項：

- 3D-System PLUS 合計超過 1,360 色，依 LCH 排序，組成明確（見下）。
- 衍生色卡共 13 套。
- 流行色已發布到 2027（LUMINOUS NATURE – 3D Tundra 115）。
- Kreativtechniken 技法搜尋與大量鏝刀技法教學。

舊版筆記說官方色數「不一致」，**需要修正**：1,218 是其中「彩色」部分，加上白色、灰色、漆色與金屬色，合計約 1,369 色，與「über 1.360」一致。

### Cited Findings
- 〔觀察〕〔修正〕3D-System PLUS 的組成：1 Indeko-plus 白、18 白色調、6 高明度米白、48 灰色（4 列）、**1,218 色分屬 45 個色系**、66 漆色、12 Metallocryl 金屬色，合計「über 1.360 Farbtöne, geordnet nach LCH」。每個色系由下到上由暗到亮、由前到後由無彩到高彩排列。英文頁內容相同 — [3D-System PLUS](https://www.caparol.de/gestaltung/farbtonkollektionen/3d-system-plus)；[3D System PLUS（EN）](https://www.caparol.de/en/design/colour-collections/3d-system-plus)
- 〔觀察〕Farbtonkollektionen 選單共 13 套：3D-Exterior A1、3D-Interior、Original Meldorfer Concept、Schwarz、Weiß、3D-System plus、CaparolColor Compact、Histolith Klassik、LackChamp、Holzlasuren、Lebensräume、Capadecor VarioChips、Digitale Farbtonkollektionen。另有 Beratungsmittel（諮詢工具）：Design Guide Toolkit、Box Exterior／Interior、Classic、Lebensräume、兒童與青少年色彩概念 — [Gestaltung](https://www.caparol.de/gestaltung)
- 〔觀察〕首頁主打「Neue Farbfächer 3D-EXTERIOR A1 & 3D-INTERIOR」新色卡 — [caparol.de](https://www.caparol.de/)；〔先前搜尋〕兩者各 222 色 — [3D-Interior](https://www.caparol.de/gestaltung/farbtonkollektionen/3d-interior)
- 〔觀察〕**流行色**：
  - 2027「LUMINOUS NATURE – 3D Tundra 115」，明亮的黃綠橄欖色；頁面寫「Ab Januar 2027」會推出完整流行色系列 — [Trendfarben 2027](https://www.caparol.de/gestaltung/trendfarben/trendfarben-2027)
  - 〔修正〕舊版說 2026 流行色沒有對應頁面，本次已找到：2026「DEEP OCEAN – 3D Pacific 100」 — [Trendfarben 2026](https://www.caparol.de/gestaltung/trendfarben/trendfarben-2026)
  - 2025 COSMIC LIGHT、2024 HONIG-GOLD 等〔先前搜尋〕 — [Trend 2025](https://www.caparol.de/gestaltung/inspiration/trend-2025)
- 〔觀察〕Inspiration 歷年專題：trend 2017–2025、Weiß、Schwarz、Grün、Blau、Metallics、Kupfer、Color Research Vol. 1/2、Work in Process；另有「Architektur und Farbe」「Colours That Care」 — [Gestaltung 選單](https://www.caparol.de/gestaltung)
- 〔觀察〕紋理與技法：Ratgeber「Praxis-Tipps」有 Kreuzschlagtechnik、italienische／venezianische Spachteltechnik、Betonoptik、Marmoroptik、Stucco Antico、Maseriertechnik 等教學；產品端有 Capadecor VarioChips 色卡與「Kreativtechniken」搜尋 — [Ratgeber](https://www.caparol.de/ratgeber)；[Kreativtechniken](https://www.caparol.de/produkte/innenraeume-gestalten/kreative-innenwandgestaltung/die-suchmaschine-fuer-kreativtechniken)
- 〔先前搜尋〕Kreativdatenblatt、UNIKAT 趨勢書、MultiStruktur、ArteDolce A2 不燃 — [Kreativdatenblatt](https://www.caparol.de/caparol_pim_import/caparol_de/products/ti/97014/TH_DIWT_Kreativdatenblatt_11_ArteLasur_Color_Vintage.pdf)；[UNIKAT](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/248510_CAP200223_Caparol_Trendbuch_UNIKAT_%234_1_Impulse.pdf)；[MultiStruktur 型錄](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/270145_CAP-22152_BRO_Capadecor_MultiStruktur.pdf)
- 〔觀察〕產品頁的效能資料可作設計規範依據，例如 Indeko-plus 有耐消毒劑測試、Blauer Engel、AgBB，以及 abP 防火檢驗報告（B1、A2）— [Indeko-plus](https://www.caparol.de/produkte/farben/innenfarben/nassabriebklasse-1-stumpfmatt-scheuerbestaendig/indeko-plus)

### Inferences
- 色號系統（3D Tundra 115、Pacific 100 等）具國際通用性，台灣設計師可以直接引用色號，但仍需確認在地供貨與調色設備（ColorExpress）。
- 英文版缺少 2023–2027 的流行色頁，不懂德文的設計師會錯過最新的趨勢內容。

### Gaps
- Materialstudio 是否提供材質貼圖下載：子網域無法連線，仍未驗證。
- Spectrum Web 的實際功能、色票數量與是否支援英文：無法連線。

## 6. 四類受眾的優缺點與語言障礙（台灣／華語使用者）

### Takeaway
這個網站對**德國在地的油漆技工、建築師與住宅產業**來說是頂級的專業資源。對**消費者**較不友善：沒有消費者專區，也沒有線上購買功能。對**台灣使用者**的主要障礙有三：

- 介面以德文為主
- 英文版大幅縮水
- 所有通路服務（經銷商、油漆工、Club、CAPAdata 標單、FarbDesignStudio）都只服務德國

可以跨國直接使用的，主要是**產品技術文件（多數有英文版）、色號系統，以及 CAD／BIM**。

### Cited Findings（依受眾整理；各點依據前面已引用的頁面）

**(1) 消費者／屋主**
- 優點：
  - 〔觀察〕Ratgeber 有大量色彩與材料知識文章，例如色系文章、防霉、明度值 — [Ratgeber](https://www.caparol.de/ratgeber)
  - 〔觀察〕流行色頁的圖像豐富 — [Trendfarben 2027](https://www.caparol.de/gestaltung/trendfarben/trendfarben-2027)
  - 〔觀察〕經銷商查詢可依郵遞區號列出距離 — [Händlersuche](https://www.caparol.de/service/haendlersuche)
  - 〔觀察〕手機版是響應式設計，沒有水平溢出
  - 〔觀察〕Indeko-plus 等產品有 Blauer Engel 與 AgBB 等健康標章 — [Blauer Engel](https://www.caparol.de/caparol_pim_import/caparol_de/products/misc/281875/8-0266_Indeko-plus_Zertifikat_Blauer_Engel.pdf)
- 缺點：
  - 〔觀察〕沒有消費者專區；問卷選「Privatkunde」仍導向專業首頁；Ratgeber 標明是「für Maler & Profis」 — [Ratgeber](https://www.caparol.de/ratgeber)
  - 〔觀察〕沒有塗料價格或線上購買；Caparol Shop 是周邊商品店 — [Caparol Shop](https://www.caparol.de/service/caparol-shop)
  - 〔觀察〕油漆工查詢只列 Club 會員 — [Fachhandwerkersuche](https://www.caparol.de/service/fachhandwerkersuche)
  - 〔觀察〕手機上受眾問卷占滿螢幕，捲動後固定頁首約占畫面 1/3

**(2) 開發商／營造商（含油漆技工、住宅產業）**
- 優點：
  - 〔觀察〕住宅產業有專屬專區，依專案流程分為 Inspiration & Information → Planung & Gestaltung → Ausführung，並有每月參考案例、Capatect 注入工法（「比拆除便宜最多 60%」）、FarbDesignStudio 入口 — [Wohnungswirtschaft](https://www.caparol.de/wohnungswirtschaft)
  - 〔觀察〕CAPAdata 技工版含工時、工資、材料計算與參考價格 — [Ausschreibungssoftware](https://www.caparol.de/service/digitaler-service/ausschreibungssoftware)
  - 〔觀察〕Baustellen-Service（工地服務）、Tönservice（調色服務）、Akademie 研討課程 — [Service](https://www.caparol.de/service)
  - 〔觀察〕產品頁的 SDS 依基底逐一提供 — [Indeko-plus](https://www.caparol.de/produkte/farben/innenfarben/nassabriebklasse-1-stumpfmatt-scheuerbestaendig/indeko-plus)
- 缺點：
  - 〔觀察〕Club、油漆工查詢與 CAPAdata 都綁定德國體系，英文版沒有住宅產業專區 — [EN 首頁](https://www.caparol.de/en)
  - 〔先前搜尋〕Club 點數需透過德國批發商累積 — [Caparol Club](https://www.caparol.de/service/caparol-club)
  - 〔觀察〕FarbDesignStudio 沒有公開價格 — [Farbdesign](https://www.caparol.de/service/farbdesign)

**(3) 建築師**
- 優點：
  - 〔觀察〕「Architekt & Planer」專區依專案階段（Entwurf／Gestaltung／Planung／Services & Tools）組織 — [Architekt und Planer](https://www.caparol.de/architekt-und-planer)
  - 〔觀察〕CAD 細部提供 DWG 與 PDF，涵蓋 7 個 Segment — [CAD-Konstruktionsdetails](https://www.caparol.de/service/cad-konstruktionsdetails)
  - 〔觀察〕外保溫系統的 BIM 物件（.rvt／.pln）— [BIM](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/bim-objekte)
  - 〔觀察〕產品頁可直接連到標單文字 — [CAPAdata 2.0](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/capadata-20)
  - 〔觀察〕NDB、EPD 符合性聲明（約 72 份集中下載）、標章與檢驗報告齊全 — [EPD Download](https://www.caparol.de/en/epd-download)
  - 〔觀察〕10 類參考案例 — [Referenzen](https://www.caparol.de/gestaltung/referenzen/wohnbauten)
  - 〔觀察〕BAU 2027 預約洽談 — [Architekt und Planer](https://www.caparol.de/architekt-und-planer)
- 缺點：
  - 〔觀察〕BIM 只涵蓋「最重要的 WDV 系統」，而且放在第三方嵌入頁 — [BIM](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/bim-objekte)
  - 〔觀察〕EPD 多為業界 Muster-EPD 的符合性聲明 — [EPD 聲明](https://www.caparol.de/caparol_pim_import/caparol_de/products/ndb/310997/NDB_EPD_Konformitaetserklaerung-Caparol-Indeko-plus-2026-05-18.pdf)
  - 〔觀察〕英文版沒有建築師專區（`/en/architekt-und-planer` 回傳 404）
  - 〔推論〕GAEB／AVA 標單體系不適用於台灣

**(4) 室內／表面設計師**
- 優點：
  - 〔觀察〕3D-System PLUS 超過 1,360 色，LCH 系統化排列；13 套色卡 — [3D-System PLUS](https://www.caparol.de/gestaltung/farbtonkollektionen/3d-system-plus)
  - 〔觀察〕年度流行色已發布到 2027 — [Trendfarben 2027](https://www.caparol.de/gestaltung/trendfarben/trendfarben-2027)
  - 〔觀察〕有鏝刀與效果技法教學，以及 Kreativtechniken 搜尋 — [Ratgeber](https://www.caparol.de/ratgeber)
  - 〔觀察〕Spectrum 擬真視覺化 — [Spectrum](https://www.caparol.de/gestaltung/spectrum)
  - 〔觀察〕FarbDesignStudio 每年超過 800 件設計案 — [Leistungsspektrum](https://www.caparol.de/gestaltung/farbdesignstudio/unser-leistungsspektrum)
- 缺點：
  - 〔觀察〕英文 Inspiration 只到 2022，缺少近年流行色 — [EN Inspiration](https://www.caparol.de/en/design/inspiration)
  - 〔觀察〕同一主題有多套新舊網址（inspiration／trendfarben／架構師區 trend），容易迷路
  - 〔先前搜尋〕部分靈感內容是 PDF 或 ePaper

**語言障礙（台灣／華語使用者）**
- 〔觀察〕只有 DE／EN 兩種語言，沒有中文。
- 〔觀察〕英文版：
  - 主選單精簡，缺少建築師與住宅產業專區、Ratgeber 大部分內容，以及 2023 年後的流行色。
  - 受眾問卷在英文頁仍顯示德文。
  - 部分 `<title>` 仍是德文；`specialist-wholsale` 拼字錯誤仍在。
  - 來源 — [EN 首頁](https://www.caparol.de/en)；[EN Colour design](https://www.caparol.de/en/service/colour-design)
- 〔觀察〕產品頁與技術文件的英文化較好：Indeko-plus 英文頁有英文 TI、NDB、SDS — [Indeko-plus（EN）](https://www.caparol.de/en/product-range/paints/interior-paints/wet-abrasion-class-1-matt-scrub-resistant/indeko-plus)。但 EPD 符合性聲明的檔名與內容仍以德文為主 — [EPD Download](https://www.caparol.de/en/epd-download)
- 〔觀察〕網站會依 IP 建議改去鄰國品牌網站（本次被導向 Synthesa.at 的提示），代表 caparol.de 定位為德國在地網站。
- 〔先前搜尋〕中國子公司「德爱威（中国）」（非官方來源）— [CNPP](https://www.cnpp.cn/pinpai/148261.html)

### Inferences
- 對台灣使用者，最有價值的依序是：
  1. 產品技術文件（可讀英文版）
  2. 色號系統與流行色（色號通用，網頁可用機器翻譯閱讀）
  3. CAD（DWG）與 BIM（是否符合台灣構造慣例需自行判斷）
- 經銷商、油漆工、Club、CAPAdata、FarbDesignStudio 等服務對台灣使用者幾乎無法使用。
- 和其他品牌比較時，Caparol 的特色是「專業規劃資料的深度」，不是「消費者購買體驗」。

### Gaps
- 沒有研究 Caparol 是否有台灣代理商或繁體中文網站。
- 多個子網域（Spectrum、CAPAdata、Colourpicker、Materialstudio、Productfinder、Club）無法連線，相關評價仍依賴先前搜尋或頁面描述。
- 沒有做正式的無障礙、效能或 SEO 量測。
