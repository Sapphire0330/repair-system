# Novacolor（novacolor.it）官方網站研究筆記

> **研究方式與標記說明（2026-11-30 更新）**
> - 本版改為**實際瀏覽**：以 `curl` 下載 `www.novacolor.it` 主站與各語言首頁、約 35 個子頁，並用 Playwright（Chromium，桌面 1366×900 與手機 390×844）渲染 JS 頁面、測試手機選單與門市查詢。原始檔存於 scratchpad `dl_novacolor/`（視為不受信任資料）。
> - 標記：**【實測】**＝本次直接在官網觀察；**【前版搜尋】**＝沿用前一版僅依搜尋結果與第三方平台整理、本次未能或未需再驗證的內容；**【推論】**＝研究者判斷。
> - 仍被本環境網路政策封鎖、**無法開啟**的主機：`en.novacolor.it`（舊英文子網域）、`static.san-marco.com`、`newpim.san-marco.com`（目前的技術文件主機）、`res.cloudinary.com`（圖片／部分 PDF）、`paintvisualizer.novacolor.it`（配色模擬器）。因此**文件 PDF 本身未下載、未讀內容**；圖片在 Playwright 中多半無法載入，視覺品質未評估。
> - 網站現況：主站為新版 Astro 架構，英文版在 `www.novacolor.it/en/`；前版筆記引用的 `en.novacolor.it/...` 路徑（`/philosophy`、`/services`、`/digital-platforms`）在新版導覽中已不存在【實測：新版導覽無這些連結；`en.` 子網域本身無法連線，無法確認是否轉址】。

## 1. 品牌定位與產品線／表面效果

### Takeaway
官網把產品分成「Colours（色漆）」「Decorative Effects（裝飾效果，7 個家族）」「Stencil & Patterns」「Wallpaper」四大入口，主打石灰／黏土礦物效果、金屬效果、Wall2Floor 微水泥與外牆矽氧烷系統；品牌定位明確對準建築師與裝飾師。前版所列產品大致正確，但年度趨勢已由 2025 Eclipsia 更新為 **2027 AFTERCOLOR**，2026 年活動為 **The Light Between**。

### Cited Findings
- 【實測】英文首頁標題「NovaColor | Limewash, Venetian Plaster, Microcement & Paint」，主標「Novacolor, decorative plasters and paints for architecture」；頁尾註明「Novacolor è un marchio di San Marco Group S.p.A.」 — [novacolor.it/en/](https://www.novacolor.it/en/)
- 【實測】Logo 下方標語為義大利文「I colori dell'Architettura」（手機選單截圖）；About us 頁標題「Novacolor: the colours of architecture」，1982 年創立於 Forlì，後加入 San Marco Group 成為集團高端裝飾塗料品牌 — [About us](https://www.novacolor.it/en/about-us/)
- 【實測】裝飾效果分為 7 個家族：Contract Floorings、Matt、Metallics、Minerals、Outsiders、Oxidation、Wall2Floor；頁面文字自稱「A range conceived for architects and decorators」 — [Decorative Effects](https://www.novacolor.it/en/products/effects/)
- 【實測】Minerals（石灰／黏土）共 30 品項，包括 CalceCruda（含 Intonachino、Tinta a Stucco）、Era a Pennello/Lime Paint、VP Suede、Archi+ 系列（Argilla、Pietra、Pietra Intonaco、Tadelakt、Concrete、Big、Fondo）、Luna、Materia Viva 系列（Sughero、Pomice、Cocciopesto、Conchiglia、Mosaico、Canapa）、Marmorino KS、Marmur Fine／Medio、Florenzia、Teodorico、Antiche Patine、Puro_VOC free、Mirror — [Minerals](https://www.novacolor.it/en/products/minerals/)
- 【實測】Metallics：Dune、Dune Opaco、Africa、Swahili、Swahili Opaco、Luce_Wall Painting、Animamundi、Animamundi per Esterni、Zeus、Metallo_Fuso、Eclat_Wall Painting；頁面稱金屬系列為品牌旗艦，採生質平衡配方並經 REDcert² 認證 — [Metallics](https://www.novacolor.it/en/products/metallics/)
- 【實測】Wall2Floor 分三種詮釋：Top Coat（微水泥）、Waterproof（水性環氧）、Base Zero（可作底層或外露面層）；另依用途提供 Residential、Hospitality&Wellness、Commercial、Decorative、Outdoor、Terrazzo 六本下載型錄，並列出 Hydroband、Rete、Primer、Clear Finish、Maintenance Wax 等 19 個系統組件 — [Wall2Floor](https://www.novacolor.it/en/products/wall2floor/)
- 【實測】Outsiders（外牆）：Terrarock、Intosil Fine／Medio、Concrete by Novacolor、Overskin，均為壓克力矽氧烷、防藻防霉 — [Outsiders](https://www.novacolor.it/en/products/outsiders/)
- 【實測】Colours 頁只分三類：「Pitture per interni ed esterni」「MATmotion Flat Paints」「Fissativi e protettivi」，其中兩個分類名稱在英文版仍是義大利文 — [Colours](https://www.novacolor.it/en/products/colours/)
- 【實測】壁紙系列名稱包括 Barcelona、Delhi、Fields、Huelva、Kansas、Karaba、Nets 等；About us 稱壁紙靈感來自「從空中俯瞰的地球形態」 — [Wallpaper](https://www.novacolor.it/en/products/wallpaper/)；[About us](https://www.novacolor.it/en/about-us/)
- 【實測】Color of the Year 頁目前為「AFTERCOLOR – Matter in Motion 2027」：以 MATmotion 色號 MM 353 為單一色源，延伸六種材質表現，第一個公開的是以 Archi+ Argilla 做出的 ERODED；藝術總監為 Arch. Michael Vincent Uy（MVUY） — [Color Trends](https://www.novacolor.it/en/products/color-trends/)
- 【實測】2026 年概念活動「The Light Between」有獨立頁面，並在 Fuorisalone 26 發表（新聞列表） — [The Light Between](https://www.novacolor.it/en/philosophy/the-light-between/)；[Magazine & news](https://www.novacolor.it/en/news/)
- 【前版搜尋】2025 年度色為 Eclipsia（MM311），搭配 Penumbra、Zenith、Aura、Supernova 四組色盤；本次在官網首頁與 Color Trends 頁**已看不到**，已被 2027 AFTERCOLOR 取代 — [Firenzecolor](https://firenzecolor.com/color-trend-2025-eclipsia-where-colors-align/)
- 【前版搜尋】1982 年創立、2009 年加入 San Marco Group、行銷 50 多國 — [ArchiExpo 公司頁](https://www.archiexpo.com/soc/novacolor-55071.html)（官網 About us 有創立年份，但本次擷取的文字未見「2009」與「50 國」，未再核對）
- 【前版搜尋】2018 年與 BASF 合作推出生質平衡乳液產品（Africa、Puro、Patina Minerale） — [BASF 新聞](https://www.basf.com/gb/en/who-we-are/sustainability/whats-new/sustainability-news/2018/novacolor.html)；官網 Sustainability 頁【實測】確認與 BASF 的 Mass Balance／REDcert² 合作 — [Sustainability](https://www.novacolor.it/en/sustainability/)

### Inferences
- 【推論】產品資訊架構清楚，且以「材質家族」而非「用途」分類，對懂材料的專業人士友善；一般屋主需先理解 Minerals、Outsiders 等名稱。
- 【推論】年度趨勢從「單一年度色」轉為「單一色源 × 多種材質」，更強調材質與施工者的角色，明顯對準建築／設計專業。

### Gaps
- 木器塗料：產品家族中**未見木器線**【實測：效果與色漆入口皆無】。
- 前版提到的 Mi-Ku Therm、Silvercare：本次未打開 Colours 的子分類頁，**未驗證**是否仍在架上。

## 2. 色彩系列、靈感圖庫、案例與影片

### Takeaway
設計內容相當豐富：每款產品頁內建完整色號（如 Marmorino KS 約 97 個 MKS 色號）、Lookbook／Product Guide、87 個案例（依產業分類）、Ambassadors 計畫與雜誌。影片以頁面內嵌的 Cloudinary 形象影片與 YouTube 頻道連結為主，**沒有看到獨立的施工教學影片區**。

### Cited Findings
- 【實測】產品頁有「Description／Palette／Resources／Request information」分頁；Marmorino KS 色盤列出 MKS 15100–15147、20100–20140、20151–20158 共約 97 個色號 — [Marmorino KS](https://www.novacolor.it/en/products/minerals/marmorino-ks/)
- 【實測】Lookbook（Product Guide）列 16 項重點效果（Animamundi、Archi+ 系列、CalceCruda、Celestia、Dune、Limewash、Materia Viva、Marmorino KS、Metallo_Fuso、Swahili、Wall2Floor Terrazzo／Waterproof、VP Suede 等）；其中一張圖仍是 `placehold.co` 佔位圖 — [Lookbook](https://www.novacolor.it/en/lookbook/)
- 【實測】Inspirations（案例）頁內嵌 87 個案例網址，分為 hospitality-and-catering、retail-and-office、public-spaces-and-culture、wellness-sport-and-wellbeing、not-categorized 五類；頁面有「Filters」，但案例清單在本環境渲染時未顯示（可能因圖片主機被封鎖，無法判定） — [Inspirations](https://www.novacolor.it/en/inspirations/)
- 【實測】案例文字會註明使用產品，例如台北甜點店 Crèm：天花與牆面使用 Marmur Medio，地板使用 Wall2Floor Waterproof，外牆使用 Concrete by Novacolor — [Dessert shop in Taipei](https://www.novacolor.it/en/inspirations/hospitality-and-catering/dessert-shop-in-taipei/)
- 【實測】Ambassadors：每年從全球選出十位建築師、設計師或裝飾師；有超過 7,000 名成員的 Facebook 社團；設有「Ambassador Marco Nanni Award」 — [Ambassadors](https://www.novacolor.it/en/ambassadors/)
- 【實測】Magazine & news 可依「Blog／Eventi」與年份（2024–2026）篩選；但篩選標籤在英文版仍是義大利文（Filtri、Tutti gli articoli） — [Magazine & news](https://www.novacolor.it/en/news/)
- 【實測】Stencil & Patterns 有「Maximalism Stencil」系列 — [Stencil & Patterns](https://www.novacolor.it/en/products/stencil-patterns/)
- 【實測】首頁與多頁使用 Cloudinary 影片播放器（有播放／暫停鍵）；頁尾連到 YouTube 頻道 `youtube.com/user/novacolorsrl`、Instagram、Facebook、Pinterest、X — [novacolor.it/en/](https://www.novacolor.it/en/)
- 【前版搜尋】Photobook 2020、Interior Paint Collection、Stencil Collection 等型錄曾見於 ArchiExpo — [Photobook 2020](https://pdf.archiexpo.com/pdf/novacolor/photobook-2020/55071-383962.html)

### Inferences
- 【推論】案例以「產品 + 地點」的短文為主，適合當作靈感；但不提供預算、面積、施工天數等開發商會在意的數據。

### Gaps
- YouTube 頻道內容（是否有施工教學）未開啟驗證；官網內未見「How to apply」類教學區。
- 案例篩選器在本環境無法完整渲染，實際能否依產品或國家篩選**未驗證**。

## 3. 專業資源：TDS／SDS、BIM、認證、Contract、培訓、數位工具

### Takeaway
前版說「官網沒有集中下載中心、沒有培訓學院」，**本次實測證明不正確**：官網有可依產品家族與文件類型篩選的 Downloads section（TDS、SDS、環境資料表、CAM 適用性、CAD/BIM 材質貼圖），產品頁也直接附文件；另有 Novacolor University 三階段培訓（Seed／Rise／Peak）與 Wall2Floor 地坪課程，且列出 2026 年開課日期。不過文件放在集團主機 `newpim.san-marco.com`，部分檔名顯示內容較舊。

### Cited Findings
- 【實測】Downloads section 分為 Product sheet、Colorimetry、Catalogues、Color charts 四個分頁；Product sheet 可依「Product family」（15 類，含 Contract Flooring、Wall2Floor、Outsiders 等）與「Document type」篩選，文件類型包括 brochure、idoneità CAM、scheda ambientale、scheda sicurezza（SDS）、scheda tecnica allegata（TDS PDF）、scheda tecnica html、texture cad bim；每份文件可選語言，TDS 常見 IT/EN/ES/FR/DE/RO/RU/**ZH**，SDS 常見 IT/EN/ES/FR/DE/**ZH** — [Downloads section](https://www.novacolor.it/en/downloads-section/)
- 【實測】Marmorino KS 產品頁「Resources」直接連到 brochure、環境資料表、SDS、TDS（PDF 與 HTML）及 CAD/BIM 材質 zip；檔名日期分別為 brochure 2017-10-04、環境資料表 2015-02-17、SDS 2026-03-27、TDS 2026-04-21，主機為 `newpim.san-marco.com`（本環境被封鎖，未能下載） — [Marmorino KS](https://www.novacolor.it/en/products/minerals/marmorino-ks/)
- 【實測】英文版 Wall2Floor 頁的六本用途型錄連結檔名皆為「… IT」（義大利文版） — [Wall2Floor](https://www.novacolor.it/en/products/wall2floor/)
- 【實測】Contract 頁自稱是為設計師、建築師、總承包商設計的工具，依 Hospitality、Catering、Spa & Wellness、Offices、Public Spaces、Residential 分類，每類含色卡、技術資訊、SDS、材質與案例；可「Request the contract kit」 — [Contract](https://www.novacolor.it/en/contract/)
- 【實測】Sustainability 頁列出 Eurofins Indoor Air Comfort Gold、Indoor Air Comfort USA（Mineral 系列）、義大利 CAM（最低環境標準）、HACCP、REDcert² 生質平衡與 EPD，並附各認證的適用產品清單 — [Sustainability](https://www.novacolor.it/en/sustainability/)
- 【實測】Training courses：「Novacolor University」分 SEED Diploma、RISE Degree、PEAK Master's 三階段，另有 Wall2Floor 地坪課程（2 或 3 天，地點 Marcon (VE) San Marco Group Training Hub）；列出 2026 年 10/14–16、11/03–04、12/15–16 等開課日；對象皆為「Applicatori」（施工者）。課程說明在英文與中文版都仍是義大利文 — [Training courses](https://www.novacolor.it/en/training-courses/)；[中文版培訓頁](https://www.novacolor.it/zh/training-courses/)
- 【實測】About us 列出服務：Colorimetry（調色）與 Novacolor Projects（為建築師、設計師的 contract 專案提供技術支援） — [About us](https://www.novacolor.it/en/about-us/)
- 【實測】導覽列有「Configurator」，連到 `paintvisualizer.novacolor.it/en`（本環境被封鎖，未能測試）；網站另有 B2B 登入 `b2b.novacolor.it/it/sign-in` — [novacolor.it/en/](https://www.novacolor.it/en/)
- 【前版搜尋】Syncronia 列有約 54 個 Novacolor BIM 物件；BIMobject 亦有資源 — [Syncronia BIM](https://www.syncronia.com/en/download-3d-models-bim-objects-novacolor)
- 【前版搜尋】EPD：Puro_titanium & VOC free（S-P-03405，EN 15804+A2）等 — [Environdec EPD 3405](https://environdec.com/library/epd3405)
- 【前版搜尋】Novacolor 文件聲明不保證 LEED 得分，需由設計者自行評估（見第三方轉存資料） — [Marmorino KS PDF（非官方主機）](https://cdn.shopify.com/s/files/1/0588/4942/7614/files/Marmorino_KS.pdf)

### Inferences
- 【推論】對專業使用者而言，「Downloads section 篩選 + 產品頁 Resources」已是相當完整的一站式文件入口；前版的「資源分散於第三方」結論需修正為「官網為主，第三方 BIM 平台為輔」。
- 【推論】SDS／TDS 有近期日期，但型錄與環境資料表仍是 2015–2017 年檔案，需提醒使用者核對版本。

### Gaps
- PDF 內容（VOC g/L、施工步驟、塗佈率）因主機被封鎖未讀取。
- Configurator／Paint Visualizer 的實際功能未測。
- 「Colorimetry」分頁的內容未展開檢視。

## 4. 經銷商查詢、聯絡方式與消費者資源

### Takeaway
官網有內建 Mapbox 地圖的 Store locator（約 297 筆門市，59 國，義大利 150 筆、法國 48 筆、瑞士 28 筆），但**完全沒有亞洲東部（台灣、中國、香港、日本、韓國、新加坡等）門市**。消費者可透過聯絡表單、WhatsApp、米蘭旗艦店詢問；官網沒有價格與線上購買。

### Cited Findings
- 【實測】Store locator 頁內嵌 297 筆經銷商資料（含名稱、地址、電話、座標），國家代碼統計：IT 150、FR 48、CH 28、PK 3、US 3，其餘多為歐洲、中東、非洲各 1–2 筆；**無 TW、CN、HK、JP、KR、SG、AU、IN** — [Store locator](https://www.novacolor.it/en/store-locator/)
- 【實測】Store locator 有「Search by address, city, region」搜尋框；手機版輸入「Taipei」後地圖區只顯示載入中圖示（可能受本環境網路限制，無法判定是否為網站問題）；頁面文字寫「Enter your town … on the map above」，但地圖實際在文字下方 — [Store locator](https://www.novacolor.it/en/store-locator/)
- 【實測】聯絡資訊：info@novacolor.it、+39 0543 401840；Back office 地址為 Via Ulisse Aldrovandi 10, 47122 Forlì；米蘭旗艦店 Corso Garibaldi 91, 20121 Milano，+39 0252514094；有 WhatsApp 訊息按鈕 — [Contact us](https://www.novacolor.it/en/contact-us/)
- 【前版搜尋→更正】前版記載總部為「Via Aldo Spallicci 16, Forlì」（Infobuild），與官網目前公布的 Back office 地址不同，**以官網為準** — [Infobuild](https://www.infobuild.it/aziende/novacolor/)；[Contact us](https://www.novacolor.it/en/contact-us/)
- 【前版搜尋】米蘭旗艦店需預約、contract@novacolor.it — [Brera Design District](https://www.breradesigndistrict.it/en/?p=6577)
- 【實測】電子報表單要求選擇身分：Applicator、Designer、Contractor、Real Estate、B2B、Consumer — [Inspirations（頁尾表單）](https://www.novacolor.it/en/inspirations/)
- 【實測】Contact 頁電子報說明句後半是 Lorem ipsum 假文字（「…tincidunt rutrum porttitor diam lacus lorem diam id. Quis tellus et ornare euismod erat.」），中文版亦同 — [Contact us](https://www.novacolor.it/en/contact-us/)；[中文聯絡頁](https://www.novacolor.it/zh/contacts/)
- 【實測】全站未見價格、購物車或線上購買功能。

### Inferences
- 【推論】身分分類表單顯示官網把 Consumer 也視為受眾，但內容主軸仍是專業通路。

### Gaps
- 地圖查詢在真實網路環境中是否正常、查詢台北是否顯示「最近」的海外門市，未能驗證。

## 5. 語言版本、導覽、搜尋與行動版體驗

### Takeaway
官網有 8 種語言：IT、EN、DE、ES、FR、RO、RU、**ZH（簡體中文）**；前版「沒有中文」的推測**錯誤**。但中文版翻譯不完整，且首頁出現義大利文的翻譯備註殘留。手機版在 390px 寬度下沒有橫向捲動，選單分組清楚。

### Cited Findings
- 【實測】首頁語言切換列出 `/de/`、`/en/`、`/es/`、`/fr/`、`/ro/`、`/ru/`、`/zh/`，均回應 HTTP 200 — [novacolor.it](https://www.novacolor.it/)
- 【實測】中文版為簡體字（例：「首页」「查找商店」「下载栏目」「培训课程」）；**沒有繁體中文** — [novacolor.it/zh/](https://www.novacolor.it/zh/)
- 【實測】中文首頁 AFTERCOLOR 段落後方出現一段義大利文翻譯備註：「Le due frasi coincidono con quelle già tradotte nelle schede precedenti, quindi le versioni restano allineate parola per parola…」（意思是「這兩句與前面頁籤已翻譯的內容一致…」），屬未清除的工作文字 — [novacolor.it/zh/](https://www.novacolor.it/zh/)
- 【實測】中文版混雜：產品名與分類（MINERALS、EFFECTS、COLORS）維持英文；培訓課程內容維持義大利文；網址代稱混用英文、拼音（`/zh/dashimen/`、`/zh/hetong/`、`/zh/xiazai-lanmu/`）與中文（`/zh/products/局外人/`、`/zh/产品指南/`、`/zh/可持续发展/`）；其中「局外人」是把 Outsiders 系列名直譯 — [novacolor.it/zh/](https://www.novacolor.it/zh/)
- 【實測】案例資料的多語欄位只有 it、en、fr、de、ro、ru、sk，**沒有 zh**，中文使用者看案例時只能讀其他語言 — [Inspirations](https://www.novacolor.it/en/inspirations/)
- 【實測】版權聲明在所有語言版都是義大利文（「Tutti i diritti riservati」） — [novacolor.it/en/](https://www.novacolor.it/en/)
- 【實測】桌面頂部導覽：The Light Between、Magazine & news、Store locator、Contact Us、Downloads section、Effects & Colors、Configurator、Ambassadors、Inspirations、Contract；頁尾再列 Colours、Decorative Effects、Stencil&Patterns、Wallpaper、Lookbook、Training Courses、About us、Sustainability 等 — [novacolor.it/en/](https://www.novacolor.it/en/)
- 【實測】手機版（390×844）：首頁、Marmorino KS 產品頁、中文首頁 `scrollWidth` 都等於 390（沒有橫向溢出）；本環境載入事件約 1.1–1.6 秒；漢堡選單內有語言切換、搜尋按鈕，並分成 Effects & Colors、Inspiration、Novacolor 等群組 — [novacolor.it/en/](https://www.novacolor.it/en/)
- 【實測】站內搜尋：選單有「Open search panel」按鈕，但在 Playwright 中點擊後未出現可輸入的搜尋框，原始 HTML 也找不到搜尋表單；**搜尋功能是否可用未能確認** — [novacolor.it/en/](https://www.novacolor.it/en/)
- 【實測】有「Skip to navigation／main content／footer」跳轉連結，對鍵盤與螢幕閱讀器使用者有幫助 — [novacolor.it/en/](https://www.novacolor.it/en/)
- 【前版搜尋】芬蘭 novacolor.fi、德國 novacolor-germany.de、美國 Firenzecolor 等在地網站仍存在（本次未再驗證） — [novacolor.fi](https://www.novacolor.fi/uutiset/)；[Firenzecolor](https://firenzecolor.com/color-trend-2025-eclipsia-where-colors-align/)

### Inferences
- 【推論】新版網站的技術品質（無橫向溢出、跳轉連結、分群選單）明顯優於前版所描述的舊站，但多語內容的編修流程不夠嚴謹（假文字、翻譯備註、未翻譯段落）。

### Gaps
- 搜尋功能、Configurator 在一般網路環境下的表現未驗證；圖片因 Cloudinary 被封鎖，視覺呈現與實際載入速度未評估。

## 6. 四類受眾優缺點與台灣／華語使用者議題

### Takeaway
實測後的整體評估：**建築師**與**室內／表面設計師**最受照顧（文件中心、BIM、認證、年度趨勢、案例）；**施工者**有清楚的培訓體系，但課程在義大利；**開發商**有 Contract 工具與認證，但缺少成本與工期資訊；**一般屋主**最弱。華語使用者有簡體中文版與中文 TDS／SDS，但沒有繁體中文、亞洲經銷商未列在門市查詢中；官網卻有至少 7 個台灣案例。

### Cited Findings
- 【實測】台灣相關案例至少 7 個：Dessert shop in Taipei、Residential Project in Taiwan、Private apartment in Taiwan、Residential project in northem Taiwan（原文拼錯）、Private house in Taiwan（彰化縣）、Residential Project in Xin-Dian, Taiwan（新北新店，使用 Marmorino KS）、Private Residential in Taiwan；中國案例有 Guangzhou、Shanghai 等 — [Inspirations](https://www.novacolor.it/en/inspirations/)；[Private house in Taiwan](https://www.novacolor.it/en/inspirations/not-categorized/private-house-in-taiwan/)
- 【實測】中國惠州「Novacolor Brand Experience Store」案例寫明由 Novacolor 中國合作夥伴「Bardese」促成、LICO Design 設計 — [Inspirations](https://www.novacolor.it/en/inspirations/)
- 【實測】Store locator 沒有任何台灣或東亞門市（見第 4 節） — [Store locator](https://www.novacolor.it/en/store-locator/)
- 【前版搜尋】台灣：San Marco 由「新楠星企業有限公司」擔任總代理；**仍無資料證實其代理 Novacolor**，官網案例也沒有寫出台灣代理或施工者名稱 — [工商時報](https://www.ctee.com.tw/news/20231110700945-431206)

### Inferences（評估；依據為上列實測與引用）
**(1) 消費者／屋主**
- 優：案例與 Lookbook 視覺導向，可當靈感；產品頁色號完整；有 WhatsApp、聯絡表單與米蘭旗艦店；手機版排版穩定。
- 缺：沒有價格、線上購買、DIY 教學或施工者查詢；需要先理解 Minerals、Outsiders 等專業分類；門市查詢在亞洲沒有結果；電子報說明出現假文字，降低信任感。

**(2) 開發商／承包商**
- 優：Contract 頁依空間用途分類，並提供 contract kit；Wall2Floor 依住宅、商業、飯店／水療、戶外分型錄；Sustainability 頁列出 CAM、Indoor Air Comfort Gold／USA、EPD 等可用於採購審查的認證；Wall2Floor 地坪課程可訓練施工團隊。
- 缺：沒有單價、塗佈成本、工期等估算資訊；培訓地點集中在義大利 Marcon；英文頁的用途型錄連到義大利文 PDF；部分型錄或環境資料表為 2015–2017 年檔案。

**(3) 建築師**
- 優：Downloads section 可依產品家族與文件類型篩選，提供 TDS、SDS、環境資料表、CAM 適用性、CAD/BIM 材質；產品頁也有 Resources 分頁；有多項綠建材與室內空氣認證；Novacolor Projects 提供規劃技術支援。
- 缺：文件放在集團主機，舊連結（`en.novacolor.it`、`static.san-marco.com`）可能失效或分散；前版所記 LEED 免責仍需自行評估；PDF 內容本次未驗證。

**(4) 室內／表面設計師**
- 優：年度概念（2027 AFTERCOLOR、2026 The Light Between）、Lookbook、87 個案例、Ambassadors 社群與大獎、Stencil／Wallpaper 系列，材質選擇非常豐富；Configurator 可做配色模擬（未測）。
- 缺：沒有官網內的施工教學影片區；Lookbook 有佔位圖；案例篩選在本環境未正常顯示；培訓對象寫明為施工者，設計師專屬課程未見。

**台灣／華語使用者**
- 有簡體中文版，TDS 與 SDS 常有 ZH 版本，對讀中文的人比前版預期好。
- 但沒有繁體中文；中文版有未翻譯段落、義大利文翻譯備註與假文字；案例沒有中文內容。
- 官網有多個台灣案例，卻沒有寫出台灣代理、經銷商或施工者聯絡方式，門市查詢也查不到台灣；台灣使用者只能寫信到 info@novacolor.it 或透過 WhatsApp 詢問。新楠星（San Marco 台灣總代理）是否代理 Novacolor 仍未證實。

### Gaps
- 台灣實際代理商名稱：官網與本次資料都沒有寫出。
- 一般網路環境下的圖片品質、Configurator、搜尋與地圖查詢體驗需要再驗證；建議在允許 `res.cloudinary.com`、`newpim.san-marco.com`、`paintvisualizer.novacolor.it`、`api.mapbox.com` 後補測。
