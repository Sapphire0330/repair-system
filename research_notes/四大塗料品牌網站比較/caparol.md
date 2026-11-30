# Caparol（caparol.de，DAW SE 旗下）網站研究筆記

> **研究方法與限制（請先讀）**
> - 研究日期：2026-11-30。
> - **無法直接開啟網站**：在本研究環境中，`https://www.caparol.de/` 與 `https://caparol.de/` 都出現 DNS 解析失敗（getaddrinfo ENOTFOUND），原因是這兩個網域不在研究工作階段允許的網路網域內，並不代表網站本身故障。因此**本筆記沒有任何一頁是實際瀏覽觀察到的**。
> - 以下內容全部來自以 `caparol.de` 為限定網域的網路搜尋結果，包括搜尋引擎索引的頁面標題、URL 與摘要片段。URL 確實存在於索引中，但頁面目前的版面、互動、行動版體驗、搜尋功能、選單結構與文字是否仍然有效，**都無法驗證**。
> - 若要補上第一手觀察，需在工作階段的網路設定中允許 `www.caparol.de`、`caparol.de`、`colours.caparol.de`、`materials.caparol.de` 等網域，再重新瀏覽。
> - 標記 **〔未驗證〕** 的項目，代表只有 URL 或標題可作依據，摘要沒有提供內容。

## 1. 品牌定位與產品線（外牆、室內、ETICS/外保溫、地坪、木材/金屬、效果塗裝）

### Takeaway
Caparol 定位為專業「建築塗料／表面系統」品牌，主要對象是油漆工（Maler）、建築師與規劃師，以及住宅產業（Wohnungswirtschaft）。產品涵蓋外牆塗料、Capatect 外保溫系統（WDVS/ETICS）、室內塗料、Capadecor 效果塗裝與木材/金屬保護。在搜尋結果中，**找不到地坪塗料的獨立產品線**。DIY 消費市場在集團內另由 Alpina 品牌負責。

### Cited Findings
- 網站首頁標題自稱「德國在建築塗料（Bautenanstrichmittel）領域的領導製造商」，產品為高品質 Farben、Lacke、Lasuren、Putze — [caparol.de 首頁（搜尋索引標題）](https://www.caparol.de/)
- 現行品牌標語為「THE POWER OF SURFACE」（見室內塗料型錄），另有活動頁「Dein starker Partner für Oberflächen」 — [Innenfarben 型錄 PDF](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/302733_CAP-25150_BRO_Innenfarben.pdf)；[Erlebe die Power](https://www.caparol.de/erlebe-die-power)
- 母公司為 DAW SE（總部位於 Ober-Ramstadt）。Caparol 是集團主品牌，DIY 市場品牌為 Alpina，其他品牌包括 Alsecco、Disbon、Krautol、Lithodecor 等 — [DAW 品牌頁](https://www.daw.de/en/brands)；[DAW: Caparol](https://www.daw.de/en/brands/caparol)；[CHEManager 125 Jahre DAW](https://chemanager-online.com/de/themen/125-jahre-daw-fortschritt-trifft-tradition)
- 外保溫／外牆系統：Capatect 系統與「Capatect Systemfinder」、EPS／礦棉／PUR 保溫板、外牆翻新 WDVS 型錄、Capatect Photovoltaik（光電整合外牆）、Capapor 外牆線板 — [Capatect Systemfinder](https://www.caparol.de/fassadensysteme-uebersicht)；[WDVS 翻新型錄](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/106916_CAP120266_BRO_Fassaden_Renovierung_WDVS.pdf)；[Capatect PUR-Dämmplatte 124](https://www.caparol.de/en/product-range/facade-and-insulation-technology/etics-insulating-board/daemmplatten-aus-polyurethan/capatect-pur-daemmplatte-124)；[Capatect Photovoltaik](https://www.caparol.de/architekt-und-planer/planung/systeme-und-produkte/capatect-photovoltaik)；[Capapor](https://www.caparol.de/architekt-und-planer/planung/systeme-und-produkte/capatect-capapor)
- 天然材料保溫系統：Capatect NATURE WOOD（木纖維）— [Nature Wood](https://www.caparol.de/architekt-und-planer/gestaltung/nature-wood)
- 外牆塗料：ThermoSan NQG、AmphiSilan、Sylitol 等，Nano-Quarz-Gitter（NQG）技術對應「Fassade A1」500 色 — [Fassade A1](https://caparol.de/gestaltung/farbtonkollektionen/fassade-a1.html)；[WDVS 翻新型錄](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/106916_CAP120266_BRO_Fassaden_Renovierung_WDVS.pdf)
- 室內／健康居住：Sylitol 礦物室內塗料、Sylitol Bio-Innenfarbe（具 natureplus 認證）— [Sylitol Innenfarben](https://www.caparol.de/produkte/gesund-wohnen/mineralische-produkte-fuer-innen-und-aussen/sylitolr-innenfarben?mdrv=www.caparol.de&cHash=617c3fca8c8794760b1abc44860e12d6)；[Sylitol Bio-Innenfarbe（EN）](https://www.caparol.de/en/product-range/paints/interior-paints/mineral-paints/sylitolr-bio-innenfarbe)
- 效果塗裝（Capadecor）：ArteLasur、ArteVelvet、ArteDolce、MultiStruktur、Pearl White 效果顏料；網站另有「Kreativtechniken 搜尋引擎」 — [ArteLasur](https://www.caparol.de/produkte/innenraeume-gestalten/kreative-innenwandgestaltung/design-folgt-funktion/artelasur)；[Suchmaschine für Kreativtechniken](https://www.caparol.de/produkte/innenraeume-gestalten/kreative-innenwandgestaltung/die-suchmaschine-fuer-kreativtechniken)；[ArteVelvet](https://www.caparol.de/en/product-range/decorative-interior-wall-techniques/capadecor-semi-transparent-scumbleglaze-coat/effect-semi-transparent-scumbleglaze-coat/capadecor-artevelvet)；[Pearl White](https://www.caparol.de/produkte/dekorative-innenwand-techniken/capadecor-effektbeschichtungen-und-pigmente/effektpigmente/capadecor-pearl-white)
- 木材／金屬：產品分類「holz-und-metall-schuetzen」，包括 CapaWood 木器塗料系列，以及木材 Lasur 的施作範例頁 — [CapaWood](https://www.caparol.de/produkte/holz-und-metall-schuetzen/lasieren/capawood-mach-mehr-aus-holz)；[Holz im Innenbereich](https://www.caparol.de/produkte/holz-und-metall-schuetzen/lasieren/anwendungsgebiete/holz-im-innenbereich)
- 其他創新：油漆機器人「Paint Buddy」、表面品牌「Obernice」 — [Paint Buddy](https://www.caparol.de/paint-buddy)；[Obernice](https://www.caparol.de/oberflaeche-obernice)

### Inferences
- 從網站 URL 的分類（`/produkte/fassaden-sanieren/`、`/produkte/innenraeume-gestalten/`、`/produkte/holz-und-metall-schuetzen/`、`/produkte/gesund-wohnen/`）看，產品導覽很可能依「應用情境」分類，而不是只按產品類型分類。
- 集團的 DIY 品牌是 Alpina，因此 Caparol 網站以專業通路為主，這點可以合理推定。

### Gaps
- 搜尋結果中沒有 caparol.de 上的地坪塗料產品線。集團的 Disbon 品牌可能負責地坪，但沒有在 caparol.de 上驗證。
- 無法確認首頁目前的主選單與產品分類全貌。

## 2. 導覽、語言、搜尋、行動版、B2B／B2C 區分

### Takeaway
從 URL 結構可以看出，網站依受眾分成「Architekt und Planer」「Wohnungswirtschaft」「Ratgeber（消費者指南）」「Gestaltung（設計/色彩）」「Produkte」「Service」幾大區。網站有部分英文版（`/en/`），但英文 URL 與頁面標題常仍是德文，顯示翻譯不完整。**沒有發現中文版**。搜尋功能與行動版體驗都無法驗證。

### Cited Findings
- 建築師／規劃師專區：`/architekt-und-planer`，下分 Entwurf（設計）、Planung（規劃）、Inspiration-Information、Caparol Architektur Award — [Architekt und Planer](https://www.caparol.de/architekt-und-planer)；[Serviceangebote Planung](https://www.caparol.de/architekt-und-planer/planung/serviceangebote)
- 住宅產業（開發商／物業）專區：`/wohnungswirtschaft`，含 Planungsunterlagen、Farb- und Oberflächengestaltung、Referenzen — [Planungsunterlagen](https://www.caparol.de/wohnungswirtschaft/planung-gestaltung/planungsunterlagen)；[Farb- und Oberflächengestaltung](https://www.caparol.de/wohnungswirtschaft/planung-gestaltung/farb-und-oberflaechengestaltung)；[Referenzen](https://www.caparol.de/wohnungswirtschaft/inspiration-information/referenzen)
- 消費者指南：`/ratgeber/`（如「Hilfe bei der Farbauswahl」「Alles über Putz」）— [Hilfe bei der Farbauswahl](https://www.caparol.de/ratgeber/gut-zu-wissen/hilfe-bei-der-farbauswahl)；[Alles über Putz](https://www.caparol.de/ratgeber/materialkunde/alles-ueber-putz)
- 油漆工／零售商：`/service/caparol-club`、`/service/facheinzelhandel/sortiment`、`/nachwuchsfoerderung/`（學徒培育）— [Caparol Club](https://www.caparol.de/service/caparol-club)；[Facheinzelhandel Sortiment](https://www.caparol.de/service/facheinzelhandel/sortiment)；[Alles für die Ausbildung](https://www.caparol.de/nachwuchsfoerderung/alles-fuer-die-ausbildung)
- 英文版存在，但翻譯不完整，例如 `/en/design/colour-collections/3d-system-plus` 的標題仍是德文「3D-System PLUS Farbtonfächer: Der Alleskönner」；`/en/service/colour-design` 的標題為德文「Farbdesign Architektur…」；英文網址還有拼字錯誤 `/en/service/specialist-wholsale`；甚至有 `/en/gestaltung/trendfarben/...` 這種英德混合路徑 — [3D-System plus（EN）](https://www.caparol.de/en/design/colour-collections/3d-system-plus)；[Colour design（EN）](https://www.caparol.de/en/service/colour-design)；[Specialist wholsale](https://www.caparol.de/en/service/specialist-wholsale)；[Trend colours 2022（EN）](https://www.caparol.de/en/gestaltung/trendfarben/trend-colours-2022)
- DAW 品牌頁指向 Caparol 英文版 www.caparol.de/en；搜尋中沒有找到 Caparol 各國網站的目錄 — [DAW: Caparol](https://www.daw.de/en/brands/caparol)
- 中國市場：據第三方品牌目錄（非官方來源），2017 年成立德爱威（中国）有限公司 — [CNPP](https://www.cnpp.cn/pinpai/148261.html)
- 有些索引 URL 帶有 `?noMobile=1` 參數，例如 Farbdesign、Classic 頁面 — [Farbdesign](https://www.caparol.de/service/farbdesign.html?noMobile=1)；[Classic](https://www.caparol.de/gestaltung/beratungsmittel/classic?noMobile=1&cHash=33df2cd297270dd6584b42d283c4607c)
- 同一功能有新舊不同的網址並存，例如 `/gestaltung/farbtonkollektionen/...` 與 `/architekt-und-planer/entwurf/serviceangebote/farbtonkollektionen`；FarbDesignStudio 也有 `/architekt-und-planer/entwurf/farbdesignstudio`、`/service/farbdesign.html`、`/gestaltung/farbdesignstudio/...` 等多個路徑 — [Farbtonkollektionen（Planer）](https://www.caparol.de/architekt-und-planer/entwurf/serviceangebote/farbtonkollektionen)；[FarbDesignStudio](https://www.caparol.de/architekt-und-planer/entwurf/farbdesignstudio)；[Service individuell](https://www.caparol.de/gestaltung/farbdesignstudio/50-jahre-farbkompetenz/service-individuell)

### Inferences
- `?noMobile=1` 參數顯示網站過去（或現在）可能有獨立的行動版，或會依裝置導向。這只是推論，無法確認現行網站是否為響應式設計。
- 多套 URL 並存，加上大量 PDF 與 ePaper，顯示網站歷經多次改版，內容分散。使用者很可能需要靠站內搜尋或外部搜尋引擎找資料，但這點未驗證。
- B2B 明顯優先：專業受眾（Planer、Wohnungswirtschaft、Maler、Fachhandel）都有專區；消費者主要只有 `/ratgeber/` 與部分靈感頁。

### Gaps
- 無法觀察主選單、站內搜尋（是否支援產品名、型號、PDF 全文搜尋）、行動版排版、Cookie 橫幅、載入速度。
- 搜尋中沒有出現中文（繁體或簡體）版頁面；Caparol China 的官方網址沒有驗證。

## 3. 專業資源：TDS/SDS、Ausschreibungstexte、BIM/CAD、EPD/永續認證、規劃服務、FarbDesignStudio、參考案例、色樣

### Takeaway
專業資源非常完整：有 SDS（REACH 格式）PDF、每項產品的永續資料表（Nachhaltigkeitsdatenblatt，用於 DGNB/LEED）、部分 EPD、Capatect WDVS 的 BIM 物件（.rvt/.pln）、CAPAdata 2.0 與 Materialstudio 標單文字（GAEB 匯出）、付費的 FarbDesignStudio 色彩設計服務，以及 Architektur Award 參考案例。但這些資源散在多個子網域與 PDF 路徑中。

### Cited Findings
- **SDS**：大量德文安全資料表 PDF，依 REACH 1907/2006（經 2020/878 修訂），例如 CapaTrend v10.1，修訂日 27.02.2026；各檔修訂日期不一 — [SDS 範例](https://www.caparol.de/caparol_pim_import/caparol_de/products/sd/222470/SD_DE_005293_24kz3wub1.pdf)；[OptiFinish SDS](https://www.caparol.de/caparol_pim_import/caparol_de/products/sd/222886/SD_DE_014219_24kyw6ebv.pdf)；[CapaWood Wetterschutzfarbe SDS](https://www.caparol.de/caparol_pim_import/caparol_de/products/sd/307682/SD_DE_Caparol_CapaWood_Wetterschutzfarbe_NQG_Weiss_SDS_DE_9.3.pdf)
- **TDS（Technisches Merkblatt）**：搜尋沒有直接出現 TDS 檔案。Materialstudio 標示可下載產品資料表（Produktdatenblätter） — [CAPAROL Materialstudio](https://materials.caparol.de/)
- **Kreativdatenblatt**（效果塗裝施作資料表），例如 ArteLasur Color „Vintage“ — [Kreativdatenblatt](https://www.caparol.de/caparol_pim_import/caparol_de/products/ti/97014/TH_DIWT_Kreativdatenblatt_11_ArteLasur_Color_Vintage.pdf)
- **Ausschreibungstexte（標單文字）**：CAPAdata 2.0 免費，可一鍵匯出給 AVA 軟體；舊版提供 GAEB（DA-81）或文書格式；Materialstudio 有「LV」按鈕可產生標單文字；另有「Tendering Software」頁 — [Capadata 2.0](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/capadata-20)；[Capadata Booklet PDF](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/77376_CAP100089_Booklet_Capadata.pdf)；[Tendering Software（EN）](https://www.caparol.de/en/service/digital-service/tendering-software)；[Materialstudio 標單](https://materialstudio.caparol.de/php/init_texts.php?region=de&company_id=23944)
- Caparol 的標單文字也收錄在第三方平台 heinze.de — [heinze.de Systeme glatte Wand](https://www.heinze.de/ausschreibungstext/systeme-glatte-wand/44660535/)
- **BIM**：主要 WDV 系統提供免費 BIM 物件，格式為 .rvt（Revit）與 .pln（ArchiCAD），並附教學 — [BIM-Objekte](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/bim-objekte)
- **永續**：每項產品都有 Nachhaltigkeitsdatenblatt，用於 DGNB、LEED 等認證；部分產品有 EPD（ISO 14025/EN 15804），例如 Original Meldorfer 外牆飾面（2018）；Sylitol Bio-Innenfarbe 取得 natureplus（RL0602）；永續資料表也有英文版 — [Nachhaltigkeit（Planer）](https://www.caparol.de/architekt-und-planer/inspiration-information/nachhaltigkeit)；[NDB 範例 DE](https://www.caparol.de/caparol_pim_import/caparol_de/products/ndb/203191/NDB_DE_001943_3l7nqvr.pdf)；[NDB 範例 EN](https://www.caparol.de/caparol_pim_import/caparol_de/products/ndb/203192/NDB_EN_001943_3l7nqvr.pdf)；[Meldorfer EPD](https://www.caparol.de/fileadmin/data/data_planungsstudio/pdf/ORIGINAL_MELDORFER_EPD.pdf)；[Sylitol Bio natureplus PDF](https://www.caparol.de/caparol_pim_import/caparol_de/products/misc/115200/8-0074_Sylitol_Bio-Innenfarbe_Nr._0602-0703-023-2.pdf)
- DAW SE 是 DGNB 會員 — [DGNB 會員頁](https://www.dgnb.de/en/dgnb/network/members/profil/daw-se)
- **FarbDesignStudio**：為外牆與室內製作色彩與材質概念、擬真視覺化圖與 3D 視覺化（適合時可做影片），每年執行超過 1,000 個專案，規模從單棟到街區色彩總體規劃；服務分 SPECTRUM 快速視覺化與 Premium（兩個立面、A3 輸出）；沒有圖面時另有 Planer-Service 可依照片製圖；聯絡方式為 farbdesignstudio@caparol.de、+49 6154 71-71144 — [FarbDesignStudio](https://www.caparol.de/architekt-und-planer/entwurf/farbdesignstudio)；[Colour design（EN）](https://www.caparol.de/en/service/colour-design)；[Leistungsspektrum（EN）](https://www.caparol.de/en/design/colordesignstudio/range-of-services)；[Objektgestaltung](https://www.caparol.de/architekt-und-planer/entwurf/serviceangebote/objektgestaltung)
- FarbDesignStudio 價目：唯一找到的是 2014 年的價目表（如單一擬真設計 275 €、Premium 基本費 550 €），**很可能已過時** — [2014 Preisliste PDF](https://www.caparol.de/fileadmin/data/pdf/Service/140613_Leistungsstufen_Preisliste_FDS.pdf)
- 特殊外牆服務與「Wunschfassaden」 — [Service für besondere Fassaden](https://www.caparol.de/architekt-und-planer/entwurf/inspiration/fassaden-power/service-fuer-besondere-fassaden)；[Dream facades（EN）](https://www.caparol.de/en/service/dream-facades)
- **參考案例**：Objekt-Highlights（BASF Creation Center Ludwigsburg、Heinrich-Heine-Universität Düsseldorf、Westside Tower Frankfurt 等）；依建築類型分類的 Referenzen（Kulturbauten、Büro/Verwaltung）；Caparol Architektur Award，含 2026 得獎者（Innauer Matt 的 Jägerbau 總部、Felgendreher Olfs Köchling 的 Werkhof Uri）；歷年得獎手冊 PDF 列出建築師、地點與使用產品 — [Objekt-Highlights](https://www.caparol.de/architekt-und-planer/inspiration-information/objekt-highlights)；[Kulturbauten](https://www.caparol.de/gestaltung/referenzen/kulturbauten)；[Preisgekrönte Architektur](https://www.caparol.de/gestaltung/referenzen/bueroverwaltung/preisgekroente-architektur)；[Preisträger 2026](https://www.caparol.de/architekt-und-planer/caparol-architektur-award/preistraeger-2026)；[Award 2018 手冊](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/216881_CAP180384_Handbuch_Caparol-Architekturpreis_2018.pdf)
- **色樣**：線上 Colourpicker 可訂購最多 5 張色卡 — [CAPAROL Colourpicker](https://colours.caparol.de/?colorset=1&ordercs=0&pimid=677&region=de)
- **聯絡與業務**：「Ansprechpartner finden」頁可找到各區業務代表 — [Caparol Beratung](https://www.caparol.de/ansprechpartner-finden)
- **油漆工（Maler）**：Caparol Club 透過指定經銷商購買累積 PowerPunkte，可兌換獎品、客製鷹架帆布等，會員會列入網站的 Fachhandwerkersuche；網站也有學徒培育內容與 Akademie 研討課程 — [Caparol Club](https://www.caparol.de/service/caparol-club)；[Akademie 研討課程 2019/20 ePaper](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/epaper/233925/index.html)
- **ColorReaderPRO** 測色儀透過藍牙連接 App，可自動比對 Caparol 色票，也能測量有紋理的表面 — [ColorReaderPRO](https://www.caparol.de/service/digitaler-service/colorreaderpro)；[Farbmessung](https://www.caparol.de/service/digitaler-service/colorreaderpro/farbmessung)

### Inferences
- PDF 都放在 `caparol_pim_import/.../products/{sd|ndb|ti}/` 路徑下，顯示產品頁的文件由 PIM 系統統一產出，各產品的文件結構應該一致。
- 資源散在 caparol.de、materials.caparol.de、materialstudio.caparol.de、colours.caparol.de 等多個子網域，專業使用者要熟悉才能有效率地使用。

### Gaps
- 無法確認產品頁是否直接列出 TDS/SDS/NDB 的下載按鈕，以及版面配置。
- CAD 細部（DWG）是否提供：搜尋中只看到 BIM（.rvt/.pln），沒有看到 DWG。
- EPD 的完整清單與目前有效性、DGNB 導覽資料庫（Navigator）的連結、EMICODE／Blauer Engel 等其他標章：搜尋中都沒有出現，無法驗證。
- FarbDesignStudio 的現行價格。

## 4. 消費者資源：色彩工具、靈感、購買通路、指南、價格

### Takeaway
消費者可以使用 Ratgeber 指南、年度流行色、Spectrum 視覺化 App 與 Web 工具、Colourpicker 色卡訂購，以及經銷商與油漆工查詢。不過網站一再引導消費者「找油漆工或經銷商」；**搜尋中沒有發現線上商店或零售價格**。

### Cited Findings
- Ratgeber 消費者指南：色彩選擇、牆面色彩設計、居家靈感；各空間建議（玄關可用較強烈的顏色、臥室宜用柔和色），並建議找油漆工或經銷商諮詢 — [Hilfe bei der Farbauswahl](https://www.caparol.de/ratgeber/gut-zu-wissen/hilfe-bei-der-farbauswahl)；[Wandgestaltung mit Farbe](https://www.caparol.de/ratgeber/gut-zu-wissen/wandgestaltung-mit-farbe)；[Inspiration für Wandfarben](https://www.caparol.de/ratgeber/gut-zu-wissen/inspiration-fuer-wandfarben)
- SPECTRUM_mobile App（Android/iOS，免費）：數位色卡、ColourWall、明度值（Hellbezugswert）、調色配比；Spectrum Web 工具有免登入的 Basic 版與需登入的 Pro 版，皆免費；可用手機相機即時看顏色上牆效果 — [SPECTRUM_mobile](https://www.caparol.de/service/digitaler-service/spectrum-mobile)；[Spectrum-Familie](https://www.caparol.de/gestaltung/spectrum)
- Caparol App 的 Shop Finder 可導航到最近的零售與批發經銷商 — [Caparol App（EN）](https://www.caparol.de/en/service/digital-service/smartphone-apps)
- Händlersuche（輸入郵遞區號或城市）與 Fachhandwerkersuche（地圖上以大象圖示標出油漆工位置）— [Händlersuche](https://www.caparol.de/service/haendlersuche)；[Fachhandwerkersuche](https://www.caparol.de/service/fachhandwerkersuche)
- Colourpicker 可線上訂購最多 5 張色卡 — [Colourpicker](https://colours.caparol.de/?colorset=1&ordercs=0&pimid=677&region=de)

### Inferences
- 消費者的購買流程是「網站找靈感、拿色號 → 找經銷商或油漆工」，而不是直接在網站上買。對台灣消費者來說，德國的經銷商與油漆工查詢幾乎沒有用處。

### Gaps
- 沒有找到線上商店、零售價格、用量計算器（Verbrauchsrechner）的證據，因此無法確認這些功能存在或不存在。
- 消費者區的實際入口位置、首頁上的呈現方式都無法觀察。

## 5. 設計師靈感：色彩系統、紋理、趨勢

### Takeaway
Caparol 的色彩體系相當強：3D-System plus 是核心，超過 1,360 色，依 LCH 排序；另有衍生色卡（3D-Interior、3D-Exterior A1 各 222 色、Fassade A1 500 色、Classic）、年度流行色與色彩世界、UNIKAT 趨勢書、白色專題，以及 Capadecor 效果與紋理技法庫。整體很適合室內與表面設計師使用。

### Cited Findings
- 3D-System plus 超過 1,360 色，依 LCH 排序，包含許多低彩度色；官方不同頁面的總色數說法不一致（英文頁稱 1,218 個彩色加白色、灰色與磁漆色；另一頁稱各色票合計超過 2,100 色） — [3D-System plus](https://www.caparol.de/en/design/colour-collections/3d-system-plus)；[ColorReaderPRO Kollektion](https://www.caparol.de/service/digitaler-service/colorreaderpro/kollektion)
- 3D-INTERIOR（222 色，依色系排列）、3D-EXTERIOR A1（222 色，耐候性最高）、Fassade A1（500 色，BFS A1 等級，用於 NQG 產品）、Classic（6 條色線，每條 10 色） — [3D-Interior](https://www.caparol.de/gestaltung/farbtonkollektionen/3d-interior)；[3D-Exterior A1](https://www.caparol.de/gestaltung/farbtonkollektionen/3d-exterior-a1)；[Fassade A1](https://caparol.de/gestaltung/farbtonkollektionen/fassade-a1.html)；[Classic](https://www.caparol.de/gestaltung/beratungsmittel/classic?noMobile=1&cHash=33df2cd297270dd6584b42d283c4607c)
- 年度流行色：2024 HONIG-GOLD（3D Amber 65）、2025 COSMIC LIGHT（3D Lavendel 105，含 3 個色彩世界，各 10 色）、2026 DEEP OCEAN（Pacific 100）。2026 的資訊來自搜尋摘要，沒有對應頁面 URL — [Trendfarben 2024](https://www.caparol.de/gestaltung/trendfarben/trendfarben-2024)；[Trend 2025](https://www.caparol.de/gestaltung/inspiration/trend-2025)；[Farbwelten 2025](https://www.caparol.de/gestaltung/inspiration/trend-2025/farbwelten-2025)
- UNIKAT 趨勢書、Caparol 專案書（Projektbuch）、白色專題「Weiß hat viele Gesichter」 — [UNIKAT Impulse #4.1](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/248510_CAP200223_Caparol_Trendbuch_UNIKAT_%234_1_Impulse.pdf)；[Projektbuch](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/178565_CAP160389_Caparol_Projektbuch.pdf)；[Weiß](https://www.caparol.de/gestaltung/inspiration/weiss/weiss-hat-viele-gesichter)
- 紋理與效果：Kreativtechniken 搜尋引擎；MultiStruktur 結構底層搭配 Lasur 或效果塗層，技法如「Baccara」「Smokey Gold」「Tropica」；ArteDolce 為 A2 不燃（DIN 4102）；ArteLasur 耐水性消毒劑 — [Kreativtechniken 搜尋引擎](https://www.caparol.de/produkte/innenraeume-gestalten/kreative-innenwandgestaltung/die-suchmaschine-fuer-kreativtechniken)；[Design folgt Funktion](https://www.caparol.de/produkte/innenraeume-gestalten/kreative-innenwandgestaltung/design-folgt-funktion)；[MultiStruktur 型錄](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/270145_CAP-22152_BRO_Capadecor_MultiStruktur.pdf)
- 材質數位資料：Materialstudio（materials.caparol.de） — [Materialstudio](https://materials.caparol.de/)

### Inferences
- 效果塗裝具備防火等級與耐消毒等性能資料，適合商業空間、醫療或飯店設計師同時兼顧美感與規範需求。
- 色彩工具、App 與測色儀組成一套完整的數位色彩生態系；不過多數使用說明是德文。

### Gaps
- Materialstudio 是否提供可下載的材質貼圖（texture maps，用於 3D 渲染），無法驗證。
- 2026 流行色頁面的確切 URL 沒有找到；也沒有找到 2027 的流行色。

## 6. 四類受眾的優缺點與語言障礙（台灣／華語使用者）

### Takeaway
Caparol 網站對德國在地的專業人士（建築師、油漆工、住宅產業）非常有價值。但對台灣或華語使用者來說，語言（以德文為主、英文不完整、沒有中文）與在地通路（經銷商、油漆工查詢、業務聯絡人都在德國）是最大障礙。

### Cited Findings（依受眾整理；每點都依據上方已引用的頁面）

**(1) 消費者／屋主**
- 優點：有免費的 Spectrum App 與 Web 工具可在自家牆面預覽顏色 — [SPECTRUM_mobile](https://www.caparol.de/service/digitaler-service/spectrum-mobile)；可線上訂購色卡 — [Colourpicker](https://colours.caparol.de/?colorset=1&ordercs=0&pimid=677&region=de)；有空間配色指南 — [Hilfe bei der Farbauswahl](https://www.caparol.de/ratgeber/gut-zu-wissen/hilfe-bei-der-farbauswahl)；有年度流行色 — [Trend 2025](https://www.caparol.de/gestaltung/inspiration/trend-2025)；有健康居住產品線（natureplus） — [Sylitol Innenfarben](https://www.caparol.de/produkte/gesund-wohnen/mineralische-produkte-fuer-innen-und-aussen/sylitolr-innenfarben?mdrv=www.caparol.de&cHash=617c3fca8c8794760b1abc44860e12d6)
- 缺點：搜尋中沒有看到線上購買或價格資訊；網站一再引導找油漆工或經銷商 — [Hilfe bei der Farbauswahl](https://www.caparol.de/ratgeber/gut-zu-wissen/hilfe-bei-der-farbauswahl)；經銷商與油漆工查詢只涵蓋德國 — [Händlersuche](https://www.caparol.de/service/haendlersuche)；網站以專業取向為主，DIY 品牌另為 Alpina — [DAW 品牌](https://www.daw.de/en/brands)

**(2) 開發商／營造商（含油漆工、住宅產業）**
- 優點：有住宅產業專區，提供規劃文件與參考案例 — [Planungsunterlagen](https://www.caparol.de/wohnungswirtschaft/planung-gestaltung/planungsunterlagen)；Capatect 系統查詢器與完整的 WDVS 系統 — [Capatect Systemfinder](https://www.caparol.de/fassadensysteme-uebersicht)；REACH SDS — [SDS 範例](https://www.caparol.de/caparol_pim_import/caparol_de/products/sd/222470/SD_DE_005293_24kz3wub1.pdf)；Caparol Club 點數獎勵與油漆工查詢曝光 — [Caparol Club](https://www.caparol.de/service/caparol-club)；ColorReaderPRO 現場測色 — [ColorReaderPRO](https://www.caparol.de/service/digitaler-service/colorreaderpro)；FarbDesignStudio 外牆翻新視覺化 — [FarbDesignStudio](https://www.caparol.de/architekt-und-planer/entwurf/farbdesignstudio)
- 缺點：Club 點數須透過參與電子資料傳輸的德國批發商累積，台灣無法使用 — [Caparol Club](https://www.caparol.de/service/caparol-club)；技術文件為德文，版本日期不一，須自行檢查（同上 SDS）；FarbDesignStudio 價目只有 2014 年舊版 — [2014 Preisliste](https://www.caparol.de/fileadmin/data/pdf/Service/140613_Leistungsstufen_Preisliste_FDS.pdf)

**(3) 建築師**
- 優點：有專屬「Architekt und Planer」專區 — [Architekt und Planer](https://www.caparol.de/architekt-und-planer)；免費 BIM（.rvt/.pln） — [BIM-Objekte](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/bim-objekte)；CAPAdata 2.0 標單文字可匯出 GAEB/AVA — [Capadata 2.0](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/capadata-20)；每項產品的永續資料表支援 DGNB/LEED，部分有 EPD — [Nachhaltigkeit](https://www.caparol.de/architekt-und-planer/inspiration-information/nachhaltigkeit)；有 Architektur Award 與大量參考案例 — [Preisträger 2026](https://www.caparol.de/architekt-und-planer/caparol-architektur-award/preistraeger-2026)、[Objekt-Highlights](https://www.caparol.de/architekt-und-planer/inspiration-information/objekt-highlights)；外牆光電與線板等系統 — [Capatect Photovoltaik](https://www.caparol.de/architekt-und-planer/planung/systeme-und-produkte/capatect-photovoltaik)
- 缺點：BIM 只涵蓋「最重要的 WDV 系統」，沒有看到塗料與效果塗裝的 BIM — [BIM-Objekte](https://www.caparol.de/architekt-und-planer/planung/serviceangebote/bim-objekte)；GAEB/AVA 是德國標單體系，台灣的工程標單無法直接使用（推論）；資源分散在多個子網域 — [Materialstudio](https://materials.caparol.de/)

**(4) 室內／表面設計師**
- 優點：3D-System plus 超過 1,360 色，依 LCH 系統化排序，並有多種衍生色卡 — [3D-System plus](https://www.caparol.de/en/design/colour-collections/3d-system-plus)；有 Kreativtechniken 技法搜尋與 Kreativdatenblatt — [Kreativtechniken](https://www.caparol.de/produkte/innenraeume-gestalten/kreative-innenwandgestaltung/die-suchmaschine-fuer-kreativtechniken)、[Kreativdatenblatt](https://www.caparol.de/caparol_pim_import/caparol_de/products/ti/97014/TH_DIWT_Kreativdatenblatt_11_ArteLasur_Color_Vintage.pdf)；有 UNIKAT 趨勢書與年度色彩世界 — [UNIKAT](https://www.caparol.de/caparol_pim_import/caparol_de/broschueren/pdfs/248510_CAP200223_Caparol_Trendbuch_UNIKAT_%234_1_Impulse.pdf)、[Farbwelten 2025](https://www.caparol.de/gestaltung/inspiration/trend-2025/farbwelten-2025)；Spectrum Pro 可做專業視覺化 — [Spectrum](https://www.caparol.de/gestaltung/spectrum)
- 缺點：官方頁面上的色數說法不一致（1,360 vs 1,218 vs 超過 2,100），容易混淆 — [3D-System plus](https://www.caparol.de/en/design/colour-collections/3d-system-plus)；部分靈感內容是 PDF 或 ePaper，不利於瀏覽與搜尋；英文版翻譯不完整 — [3D-System plus（EN 路徑但德文標題）](https://www.caparol.de/en/design/colour-collections/3d-system-plus)

**語言障礙（台灣／華語使用者）**
- 主站以德文為主；`/en/` 英文版部分頁面的標題或內容仍是德文，URL 還有拼字錯誤，例如 `specialist-wholsale` — [Specialist wholsale](https://www.caparol.de/en/service/specialist-wholsale)、[Colour design（EN）](https://www.caparol.de/en/service/colour-design)
- SDS 等技術文件以德文為主；永續資料表有英文版 — [NDB EN](https://www.caparol.de/caparol_pim_import/caparol_de/products/ndb/203192/NDB_EN_001943_3l7nqvr.pdf)
- 搜尋中沒有發現中文版。Caparol 在中國設有子公司「德爱威（中国）」，此資訊來自非官方品牌目錄 — [CNPP](https://www.cnpp.cn/pinpai/148261.html)

### Inferences
- 對台灣使用者，最能直接利用的是「色彩系統與靈感」（色號具國際通用性）和「永續與技術資料」（可用翻譯工具閱讀）；而經銷商、Club、標單、FarbDesignStudio 聯絡管道等在地服務幾乎無法使用。
- 台灣設計師若要指定 Caparol 色號，須確認在台代理或中國子公司是否有供貨與調色設備。

### Gaps
- 所有 UX 面向（版面、行動版、搜尋、載入、無障礙）都沒有第一手觀察，需在允許網域後重新瀏覽驗證。
- Caparol 是否有台灣代理或繁體中文網站，沒有研究。
