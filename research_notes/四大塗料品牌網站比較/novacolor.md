# Novacolor（novacolor.it）官方網站研究筆記

> **重要限制（請報告撰寫者務必留意）**：本次研究環境的網路政策封鎖了 `www.novacolor.it`、`en.novacolor.it`，以及 archiexpo.com、san-marco.com、web.archive.org、syncronia.com 等所有可能的備援主機（WebFetch 回傳 `getaddrinfo ENOTFOUND`，curl 回傳 `CONNECT tunnel failed, response 403`，2026-11-30 測試）。**我無法實際開啟、瀏覽或驗證官網任何頁面**，也無法觀察行動版體驗、搜尋功能、選單互動或頁面載入狀況。
> 以下內容全部來自網路搜尋引擎的結果摘要（搜尋結果標題/URL/片段），以及第三方平台（ArchiExpo、BASF、Environdec、媒體報導）。凡標示「官網 URL」者，僅表示搜尋引擎索引到該 URL，**內容未經本人直接驗證**。若要做正式的網站 UX 比較，需在 Session 網路設定中允許 `novacolor.it` 與 `en.novacolor.it` 後重新研究。

## 1. 品牌定位與產品線（官網呈現方式）

### Takeaway
Novacolor 是義大利 Forlì 的裝飾／效果塗料品牌（1982 年創立，2009 年起屬 San Marco Group），官網英文標語為 "the colours of Architecture"，產品線涵蓋金屬效果、礦物／石灰（Marmorino KS、CalceCruda）、Wall2Floor 微水泥、Archi+ 礦物灰泥、外牆與 MATmotion 平光漆，並以年度色彩趨勢（2025 Eclipsia）做設計導向行銷。以上僅由搜尋索引推得，未能直接瀏覽驗證。

### Cited Findings
- 英文站頁面標題為「Novacolor, the colours of Architecture」，索引到的英文站頁面包括 `/effects-decorative-finishes`、`/metallics-metallic-effects-paint`、`/colours`、`/philosophy`、`/services`、`/digital-platforms`、`/contact-us` — [en.novacolor.it/effects-decorative-finishes](https://www.en.novacolor.it/effects-decorative-finishes)；[en.novacolor.it/metallics-metallic-effects-paint](https://www.en.novacolor.it/metallics-metallic-effects-paint)；[en.novacolor.it/colours](https://www.en.novacolor.it/colours)
- 另有主網域英文路徑 `novacolor.it/en/` 與「Novacolor Product Guide」`/en/lookbook/` 被索引，顯示可能同時存在兩套英文站結構（`en.` 子網域與 `/en/` 路徑），新舊站並存或改版過渡的可能性存在（推論，未驗證） — [novacolor.it/en/](https://www.novacolor.it/en/)；[novacolor.it/en/lookbook/](https://www.novacolor.it/en/lookbook/)
- 搜尋摘要稱官網列出主要產品線：金屬效果、礦物塗層（CalceCruda、Marmorino KS）、Wall2Floor 系統，另有 MATmotion 水性琺瑯／專業耐洗乳膠漆頁面；並稱品牌為 San Marco Group S.p.A. 旗下，總部 Forlì、米蘭有旗艦店，聯絡信箱 info@novacolor.it — [site:novacolor.it 搜尋結果，例如 en.novacolor.it/contact-us](https://www.en.novacolor.it/contact-us)
- 1982 年創立，2009 年加入 San Marco Group；行銷於 50 多個國家 — [ArchiExpo 公司頁](https://www.archiexpo.com/soc/novacolor-55071.html)
- 產品例：Dune Opaco（霧面金屬顆粒）、Luce Wall（金屬效果）、Zeus（金／銀箔效果）、R-Stone（石材古銹效果）、Africa（絨面柔和金屬顏料）、Animamundi 及 Animamundi per Esterni（外牆）、Mi-Ku Therm（防結露）、Silvercare（保護漆）、MATmotion Supreme/Urban/Velvet/Royale（平光與蛋殼光） — [ArchiExpo 裝飾塗料列表](https://www.archiexpo.com/product-manufacturer/novacolor-decorative-paint-4265-6308.html)；[ArchiExpo 效果塗料](https://www.archiexpo.com/product-manufacturer/novacolor-effect-paint-19880-6308.html)
- Wall2Floor：牆地一體無縫系統，含 Top Coat、Top Coat Fine（住宅）、Top Coat Waterproof（雙組分環氧、適用飯店與 SPA 潮濕區） — [ArchiExpo Wall2Floor 2023 型錄](https://pdf.archiexpo.com/pdf/novacolor/wall2floor-2023/55071-445469.html)；[Wall2Floor Top Coat Fine 產品頁](https://archiexpo.com/prod/novacolor/product-55071-2066359.html)
- Archi+ Concrete／Archi+ Big：粉狀礦物灰泥，做清水模效果；另有 Archi+ Tadelakt 型錄 — [Archi+ Concrete 型錄](https://pdf.archiexpo.com/pdf/novacolor/archi-concrete/55071-297325.html)；[Archi+ Big](https://www.archiexpo.com/prod/novacolor/product-55071-1597479.html)；[Archi Tadelakt](https://pdf.archiexpo.com/pdf/novacolor/archi-tadelakt/55071-432296.html)
- 環保線：2018 年推出以 BASF 生質平衡（biomass balance）Acronal 乳液製成的 Africa、Puro、Patina Minerale — [BASF 新聞](https://www.basf.com/gb/en/who-we-are/sustainability/whats-new/sustainability-news/2018/novacolor.html)
- 年度趨勢：2025 Signature Collection／概念「Eclipsia, Where Colors Align」，Eclipsia（MM311）為 2025 年度色，搭配 Penumbra、Zenith、Aura、Supernova 四組衛星色盤；官網 philosophy 頁有此內容（依搜尋摘要） — [en.novacolor.it/philosophy](https://www.en.novacolor.it/philosophy)；[Firenzecolor（美國子公司）](https://firenzecolor.com/color-trend-2025-eclipsia-where-colors-align/)；[Color Trends 2025 PDF](https://static.san-marco.com/new//SMG/Allegati/Novacolor/MATmotion%20Eggy/Brochure/COLOR%20TRENDS.pdf)

### Inferences
- 品牌定位偏「設計／建築師導向的義大利高端效果塗料」，以 "colours of Architecture" 及年度概念攝影（攝影師、造型、藝術總監皆具名）強化時尚設計形象。
- 產品範圍符合任務列出的類別：裝飾效果、石灰／Marmorino、微水泥（Wall2Floor）、金屬、外牆、環保線；**木器塗料線**在搜尋中未見，無法確認。

### Gaps
- 官網實際導覽列、產品分類方式、篩選器、產品頁版型皆未能檢視。
- 未找到 2026 年度趨勢/概念（僅找到 2025 Eclipsia），無法確認官網截至 2026 年底的最新內容。
- 木器塗料（wood）產品線是否存在無法確認。

## 2. 導覽、語言、搜尋與行動版

### Takeaway
已知至少有義大利文主站與英文版（`en.novacolor.it` 子網域及 `novacolor.it/en/`）；其他語言（含中文）在搜尋結果中**未見任何跡象**。導覽、站內搜尋、行動版體驗**完全無法驗證**。

### Cited Findings
- 英文版有兩種網址型態被索引：`en.novacolor.it/...` 與 `novacolor.it/en/...` — [en.novacolor.it/services](https://www.en.novacolor.it/services)；[novacolor.it/en/](https://www.novacolor.it/en/)
- 部分地區由獨立的在地網站經營，例如芬蘭 novacolor.fi（Dekotuote Oy）、德國 novacolor-germany.de、美國 Firenzecolor — [novacolor.fi](https://www.novacolor.fi/uutiset/)；[novacolor-germany.de](https://novacolor-germany.de/color-trends-2025)；[Firenzecolor](https://firenzecolor.com/color-trend-2025-eclipsia-where-colors-align/)
- 搜尋摘要指出部分官網頁面顯示較舊的版權年份 — [site:novacolor.it 搜尋結果（例 en.novacolor.it/digital-platforms）](https://www.en.novacolor.it/digital-platforms)

### Inferences
- 多語策略似乎是「義／英官網 + 各國代理自建站」，非官網內建多語；若屬實，中文使用者在官網上可能只能讀英文。
- 兩套英文網址並存，可能造成 SEO 分散與使用者混淆（推論）。

### Gaps
- 語言選單實際列出哪些語言、是否有中文（簡/繁）—未驗證。
- 站內搜尋、行動版 RWD、載入速度、Cookie 橫幅等 UX 要素—未驗證。

## 3. 專業資源（TDS/SDS、規格、BIM/CAD、認證、案例、樣品、培訓）

### Takeaway
專業資源主要可透過第三方確認：TDS/型錄 PDF 存放在 San Marco 的 `static.san-marco.com`；BIM/Revit 與材質貼圖透過 BIMobject、Syncronia 等平台提供；多項產品有 EPD（Environdec）。官網上是否集中提供下載中心、capitolati（規範條文）、培訓課程，**未能驗證**。

### Cited Findings
- 官網有 `/digital-platforms` 頁；搜尋摘要稱許多產品的材質貼圖與 Revit 檔可經 BIMobject 與 Syncronia 取得，品牌亦上架 ArchiExpo、Archiproducts — [en.novacolor.it/digital-platforms](https://www.en.novacolor.it/digital-platforms)
- Syncronia 列有約 54 個 Novacolor BIM 物件，並有「技術資訊」「塗料」下載頁 — [Syncronia BIM](https://www.syncronia.com/en/download-3d-models-bim-objects-novacolor)；[Syncronia 技術資訊](https://www.syncronia.com/en/download-technical-informations-novacolor)
- Photobook 2020 宣稱型錄中的材質可免費取得 BIM/CAD 交換格式，適用 Revit、3DS Max、AutoCAD — [ArchiExpo Photobook 2020](https://pdf.archiexpo.com/pdf/novacolor/photobook-2020/55071-383962.html)
- 型錄／手冊 PDF 存放於 San Marco 靜態主機，如 Wall2Floor Maintenance Wax、Wall2Floor Rete、Animamundi、Stencil Collection — [Wall2Floor Maintenance Wax](https://static.san-marco.com/new/SMG/Allegati/Novacolor/Wall2Floor%20Maintenance%20Wax/Brochure/IT_477_wall2floor-maintenance-wax_BR_20190322_100748.pdf)；[Animamundi 手冊](https://static.san-marco.com/new/SMG/Allegati/Novacolor/Animamundi/Brochure/EN_n370_animamundi_BR_20180615_141642.pdf)；[Stencil Collection](https://static.san-marco.com/new//SMG/Allegati/Novacolor/Stencil/Novacolor%20Stencil%20Collection.pdf)
- EPD：Puro_titanium & VOC free（S-P-03405，PCR 2019:14，EN 15804+A2）；Environdec 另列 Marmur Fine、Concrete by Novacolor、Intosil 等 EPD；San Marco 有 EPD 頁說明可協助綠建築評分 — [Environdec EPD 3405](https://environdec.com/library/epd3405)；[EPD collection](https://www.environdec.com/library/collection/col306)；[San Marco EPD 頁](https://en.san-marco.com/epd-product-certifications)；[EPD PURO PDF](https://static.san-marco.com/new//SMG/Download/EPD/EPD-PURO-NOVACOLOR-EN.pdf)
- Puro VOC Free 宣稱依 ISO 16000-23 測試可降低室內甲醛濃度；Novacolor 文件聲明不保證 LEED 得分、需由設計者自行評估 — [San Marco 產品認證](https://en.san-marco.com/product-certifications)；（LEED 免責文字見第三方轉存之資料表，如 [Marmorino KS PDF](https://cdn.shopify.com/s/files/1/0588/4942/7614/files/Marmorino_KS.pdf)，非官方主機）
- Animamundi 色卡標示「色樣僅供參考」；TDS 列 Base Silver/Base Gold 與 1 L、2.5 L、5 L 包裝 — [ArchiExpo Animamundi](https://pdf.archiexpo.com/pdf/novacolor/animamundi/55071-297317.html)；[Animamundi TDS（第三方轉存）](https://cdn.shopify.com/s/files/1/0588/4942/7614/files/Animamundi_Technical_Data.pdf)
- 案例：Wall2Floor 型錄附專案照片，如葡萄牙 Travessa do Barbosa（Wall2Floor + Marmorino KS） — [Wall2Floor 2023 型錄](https://pdf.archiexpo.com/pdf/novacolor/wall2floor-2023/55071-445469.html)
- 樣品：Material Bank Europe 列有 Novacolor 合作頁（可能可索取實體樣品）；美國 Firenzecolor 提供索樣與諮詢 — [Material Bank](https://www.materialbank.eu/it/partner/novacolor)；[Firenzecolor](https://firenzecolor.com/color-trend-2025-eclipsia-where-colors-align/)
- 培訓：搜尋「Novacolor Academy」未找到任何官方課程頁；同集團 San Marco 有 LAB FOR PRO 經銷商/施工者培訓 — [Infobuild：LAB FOR PRO](https://www.infobuild.it/info_dalle_aziende/lab-for-pro-formazione-rivenditori-applicatori/)

### Inferences
- 對建築師而言 BIM/EPD 資源確實存在，但分散於第三方平台與集團母網站，官網本身可能只扮演導流角色（`digital-platforms` 頁名稱暗示此點）。
- 技術文件檔名含 2017–2019 年日期戳記，部分資料可能未更新。

### Gaps
- 官網是否有 SDS（安全資料表）下載、capitolati/規範文字、VOC g/L 數值、LEED 文件—未找到。
- Novacolor 是否有自己的培訓學院、課程表、費用—未找到。
- `/services` 頁實際內容（可能含色彩諮詢、樣品、培訓）未能讀取。

## 4. 消費者資源（靈感、購買點、價格、DIY、施工者查找）

### Takeaway
已知有米蘭旗艦店（Corso Garibaldi 91，需預約）與 Forlì 總部聯絡方式；義大利有 100 多家專業經銷商。官網經銷商查找器、價格、DIY 指南、施工師傅查找功能**皆未能驗證**；搜尋未見官網公開價格。

### Cited Findings
- 米蘭旗艦店：Corso Garibaldi 91, 20121 Milano，contract@novacolor.it；平日營業、需預約 — [Brera Design District](https://www.breradesigndistrict.it/en/?p=6577)；[Fuorisalone 品牌頁](https://editions.fuorisalone.it/2020/en/brand/34/Novacolor)
- 總部：Via Aldo Spallicci 16, Forlì；電話 0543 401840 — [Infobuild 公司頁](https://www.infobuild.it/aziende/novacolor/)
- 義大利透過 100 多家專業零售商銷售（依官網搜尋摘要） — [site:novacolor.it 搜尋結果](https://www.en.novacolor.it/contact-us)
- 搜尋「novacolor.it dove acquistare / store locator」未出現官網經銷商查找頁 — （搜尋結果無對應官網 URL）

### Inferences
- 品牌以專業通路（經銷商 + 施工者）為主，消費者需透過門市或代理取得報價，不太可能有線上價格或電商（推論）。

### Gaps
- 官網是否有 Store Locator、施工者（applicatori）名錄、DIY 教學、價格資訊—均未驗證。

## 5. 設計師資源（質感圖庫、色彩系列、趨勢書、情境板、影片）

### Takeaway
設計師資源相對豐富：官網有 `/colours`、`/lookbook`（Product Guide）、年度趨勢概念（2025 Eclipsia + 四組色盤）；另有 Photobook、Interior Paint Collection、Stencil Collection 等型錄。影片教學與 mood board 工具**未能驗證**。

### Cited Findings
- 官網色彩頁與 Product Guide/lookbook 頁被索引 — [en.novacolor.it/colours](https://www.en.novacolor.it/colours)；[novacolor.it/en/lookbook/](https://www.novacolor.it/en/lookbook/)
- 2025 Color Trends：Eclipsia（MM311）+ Penumbra/Zenith/Aura/Supernova；概念攝影由 Matteo Imbriani 拍攝、Studio Salaris 造型、Freedot 藝術指導 — [Firenzecolor](https://firenzecolor.com/color-trend-2025-eclipsia-where-colors-align/)；[ArchiExpo Trends](https://trends.archiexpo.com/novacolor/project-55071-294979.html)；[Cose di Casa](https://www.cosedicasa.com/arredamento/abbinamenti-stili-colori/il-colore-dellanno-2025-per-novacolor-larancione-vibrante-eclipsia-che-anima-colori-freddi-e-caldi-73237)
- 型錄：Photobook 2020、Interior Paint Collection、Stencil Collection — [Photobook 2020](https://pdf.archiexpo.com/pdf/novacolor/photobook-2020/55071-383962.html)；[Interior Paint Collection](https://pdf.archiexpo.com/pdf/novacolor/interior-paint-collection/55071-318713.html)；[Stencil Collection](https://static.san-marco.com/new//SMG/Allegati/Novacolor/Stencil/Novacolor%20Stencil%20Collection.pdf)
- 參與米蘭設計週 Fuorisalone（品牌頁存在） — [Fuorisalone](https://editions.fuorisalone.it/2020/en/brand/34/Novacolor)

### Gaps
- 官網內是否有影片教學（YouTube 嵌入）、線上 mood board、數位色卡互動工具—未驗證。

## 6. 四類受眾優缺點評估與台灣／華語使用者議題

### Takeaway
在無法直接瀏覽官網的前提下，暫定評估：Novacolor 對**建築師與室內/表面設計師**最具吸引力（設計概念、色彩趨勢、BIM/EPD），對**開發商/施工者**中等（產品系統完整，但技術文件分散於集團與第三方平台），對**一般消費者**最弱（無公開價格、購買點與 DIY 資訊未見）。台灣/華語使用者面臨無中文官網、台灣代理未經證實的問題。

### Cited Findings（依據同上各節）
- 台灣：San Marco 由「新楠星企業有限公司」擔任台灣總代理並開設展示門市；但**沒有資料證實新楠星也代理 Novacolor** — [工商時報](https://www.ctee.com.tw/news/20231110700945-431206)
- 中國：中文家裝文章將「諾瓦」列為進口藝術漆品牌之一，但未提代理商或官網，可信度有限 — [鳳凰網財經](https://finance.ifeng.com/c/8subumi6Ddi)
- 海外分銷以在地子公司/代理自建站為主（美、德、芬） — [Firenzecolor](https://firenzecolor.com/color-trend-2025-eclipsia-where-colors-align/)；[novacolor-germany.de](https://novacolor-germany.de/color-trends-2025)；[novacolor.fi](https://www.novacolor.fi/uutiset/)

### Inferences（暫定評估，需實際瀏覽後修正）
**(1) 消費者／屋主**
- 優：設計感強的趨勢內容與 lookbook 可作靈感；米蘭旗艦店可預約參觀。
- 缺：未見公開價格、線上購買或 DIY 教學；效果塗料需專業施工，官網施工者查找功能未證實；色卡註明「僅供參考」，需實體樣品。

**(2) 開發商／承包商**
- 優：系統化產品（Wall2Floor 含防水版、Archi+ 礦物灰泥、外牆 Animamundi、防結露 Mi-Ku Therm）；TDS 列包裝規格；有專案案例照片。
- 缺：TDS/型錄散在 static.san-marco.com 與第三方平台，部分檔案日期 2017–2019；未見規範條文（capitolati）、SDS、VOC 數值；未找到官方培訓課程。

**(3) 建築師**
- 優：BIM/Revit/CAD 材質（BIMobject、Syncronia 約 54 物件）、多項 EPD（EN 15804+A2）、生質平衡原料的環保敘事。
- 缺：LEED 明確免責、需自行驗證；BIM 資源在第三方平台，非官網一站式；兩套英文網址可能造成混淆。

**(4) 室內／表面設計師**
- 優：年度色彩概念（Eclipsia + 四組色盤）、Stencil Collection、Photobook、多樣金屬/石材/絨面質感。
- 缺：影片教學、互動式 mood board、數位色卡是否存在無法確認；找到的最新趨勢為 2025，2026 內容未見。

**台灣／華語使用者**
- 官網未見中文版（未驗證，但搜尋結果僅見義/英）；台灣 Novacolor 代理未經證實（僅能推測可能透過 San Marco 代理新楠星），建議直接向 info@novacolor.it 或新楠星詢問。

### Gaps
- 以上評估全部未經實際網站瀏覽；導覽、行動版、搜尋、經銷商定位器（是否列亞洲/台灣）等關鍵 UX 指標需在允許 `novacolor.it` 後重新驗證。
