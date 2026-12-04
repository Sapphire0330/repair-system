# 鈴鹿化工（SUZUKA）官網實測：查核與補充

> 調查日期：2026-12-04。本檔是新增的查核筆記，不修改前一份 `suzuka_smart.md`。
> 標記說明：**【實測】**＝本次用 curl 實際下載官網 HTML、PDF 型錄或價目圖片並閱讀的內容；**【摘要】**＝沿用前期筆記或其他來源、本次沒有再打開原頁核對的內容；**【推論】**＝根據實測資料所做的判斷。
> 官網 `https://www.suzukacoat.com.tw/` 回應 200，會轉到 `https://suzukacoat.com.tw/`。網站是 WordPress，頁尾版權年份從 2014 到 2026 都有，表示各頁更新時間不同。部分型錄 PDF 是純圖片，本次只把少數頁面轉成圖檔來看。因此如果下文寫「官網沒有」，意思是本次讀過的 HTML 文字與看過的圖片都沒有找到，不代表所有圖片型錄都沒有提到。
> 下載的檔案只存在暫存目錄 `/tmp/claude-0/-home-user-repair-system/2a3bef1d-e607-5a58-964c-f74d506a4060/scratchpad/dl_suzuka_verify/`，並當作不可信資料處理。

## 1. 公司背景：法定名稱、創立年份、工廠、集團、認證、規模

### Takeaway
官網和 2025–2026 年的價目表都寫明製造商是 **鈴鹿化工股份有限公司**，地址在南投市南崗工業區自立二路16號，同址設有「SUZUKA® 鈴鹿展示廳」。官網自己就寫著「1945 日本鈴鹿株式會社成立 → 1977 引進鈴鹿品牌、南投建立保稅工廠」，所以「1945 日本」和「1977 南投」並不是互相矛盾的兩種說法，而是官網自己的品牌沿革：1945 年是日本源頭，1977 年是台灣廠成立。不過，「1945 日本」只是官網的自我陳述，沒有第三方佐證。集團除了馬來西亞和泰國，還有前期筆記沒有提到的 **上海、河北石家莊工廠**。

### Cited Findings
- 【實測】中文名稱是「鈴鹿化工股份有限公司」，英文名稱在 2025-10 的灰泥／彩色價目表寫作「Suzuka Chemical Industrial Co.,Ltd」，在 2026-11 的嵐韻價目表寫作「Suzuka Chemical Co.,Ltd」，兩份文件寫法不同。地址是南投市南崗工業區自立二路16號，電話 049-2251920，傳真 049-2251921。 — [SCT 價目表 2025-10](https://suzukacoat.com.tw/wp-content/uploads/2025/10/taiwan-sct_6october2025.jpg)；[SCI 價目表 2026-11](https://suzukacoat.com.tw/wp-content/uploads/2026/10/taiwan-sci_6november2026.png)
- 【實測】「關於鈴鹿」頁的沿革表依序寫：1945「日本鈴鹿株式會社成立／SUZUKA® Japan established」；1977「引進鈴鹿品牌，南投建立保稅工廠」；1980「創辦人（官網列出姓名）承接台灣鈴鹿品牌」；1997 在馬來西亞雪蘭莪州巴生（Klang）建廠；1999 在上海青浦工業園區建廠；2010 在上海青浦建立 PCK 工廠；2013 在河北石家莊設新廠；2016「泰國工廠籌劃成立」；2026「泰國建立新生產工廠」。 — [關於鈴鹿 introduction-2](https://suzukacoat.com.tw/introduction-2/)
- 【實測】另一個「公司介紹」頁的寫法不同：1977 年在南投成立「一萬二千平方米」的工廠，開始量產外牆建築厚層材料，「同年通過日本JIS品質標準」；1997 年 11 月在馬來西亞正式成立；**2001** 年在上海買下 17,000 m² 土地，建了 5,000 m² 的工廠（Suzuka International Ltd.），並自稱「中國最大的塗料供應商之一」；同年馬來西亞公司取得 ISO 9002；2016 年在泰國設立分公司和工廠。出口地區包括澳洲、沙烏地阿拉伯、泰國、柬埔寨、卡達、阿聯、巴林、印尼、新加坡和西非。 — [公司介紹 introduction](https://suzukacoat.com.tw/introduction/)
  - 註：上海建廠年份，一頁寫 1999，另一頁寫 2001；泰國工廠在 2016 年是「籌劃」還是已經「成立」，兩頁說法也不同。
- 【實測】2022 年產品規格型錄寫「鈴鹿在1977年成立於台灣南投」，沿革從「1945 創始於日本的鈴鹿塗料株式會社」開始，並列出 SUZUKA GROUP 的四個據點：台灣、馬來西亞、上海、泰國。 — [5-Products-Specifications-Catalog-2022R.pdf](https://suzukacoat.com.tw/wp-content/uploads/2022/05/5-Products-Specifications-Catalog-2022R.pdf)
- 【實測】2023 年後製清水模型錄寫「鈴鹿塗料創於1945年，起源於日本，深耕台灣近半世紀」。 — [11-Exposed-Concerete-Effect-System-Catalog-2023-R.pdf](https://suzukacoat.com.tw/wp-content/uploads/2023/08/11-Exposed-Concerete-Effect-System-Catalog-2023-R.pdf)
- 【實測】FAQ 寫「工廠在台灣南投，自有土地及廠房3500坪～經營40餘年」「產品全部MIT」。 — [常見問題 tw_question](https://suzukacoat.com.tw/tw_question/)
- 【實測】多彩花崗頁寫：研發團隊自 2005 年開始開發，結合「鈴鹿近70年石頭漆調配經驗」；2008 年首次大型案例是天津灣海景雅苑，「迄今已經廣泛應用超過1000萬平米」。 — [多彩花崗 tw_grani-multicolor](https://suzukacoat.com.tw/tw_grani-multicolor/)
- 【實測】首頁和頁尾的認證圖示（`2026/11/ISO.png`）有 6 個標誌：綠色房屋造型的綠建材類標誌、ISO 9001、一個黑色線條標誌（推測是 CNS 正字標記，圖太小無法確認）、ISO 14064、ISO 14064-1，以及一個寫著「ISO 14001:2026」字樣的標誌（低解析度判讀，年份可能有誤）。圖上沒有任何證書號碼。 — [ISO.png](https://suzukacoat.com.tw/wp-content/uploads/2026/11/ISO.png)
- 【實測】首頁寫多彩花崗「獲得台灣及新加坡綠建材標章」；SCT 灰泥／彩色價目表印有「Green Label Singapore 新加坡綠建材認證」標誌。這兩處都沒有標章字號。 — [首頁](https://suzukacoat.com.tw/)；[SCT 價目表](https://suzukacoat.com.tw/wp-content/uploads/2025/10/taiwan-sct_6october2025.jpg)
- 【實測】2025-10 版多彩花崗型錄封底印有 ISO 9001、BSMI 和綠建材類標誌，以及「亞洲仿石塗料權威 TAIWAN・MALAYSIA・THAILAND」「SINCE 1977」；聯絡信箱是 service@suzukacoat.com.tw。 — [6-Grani-Multicolor-Catalog-202510](https://suzukacoat.com.tw/wp-content/uploads/2025/11/6-Grani-Multicolor-Catalog-202510_compressed.pdf)
- 【實測】馬來西亞版歐紗 Satin 型錄（2025-09，STS 501–509）列出 `suzuka.com.my`、`suzuka.group` 和 `suzuka.com.my/career-training`，可見馬來西亞集團有「career-training」頁面。 — [17-strato-metallics-satin-e2.1_2509.pdf](https://suzukacoat.com.tw/wp-content/uploads/2025/10/17-strato-metallics-satin-e2.1_2509.pdf)
- 【摘要】前期筆記曾記錄：日本スズカファイン（三重縣四日市市，1948 年創業）在搜尋結果中看不出和台灣鈴鹿化工有關係。本次沒有再查證。 — [suzukafine.co.jp](https://www.suzukafine.co.jp/?p=255)

### Inferences
- 【推論】從「1977 引進鈴鹿品牌」「1980 創辦人承接台灣鈴鹿品牌」這兩句看，台灣鈴鹿最初可能是 **向日本品牌取得授權或引進技術** 設立的保稅工廠，後來由台灣經營者接手，再往東南亞和中國擴展。官網沒有說明目前和日本母公司是否仍有關係，也沒有寫出日本公司的全名。
- 【推論】規模的線索包括：南投工廠約 12,000 m²（≈3,630 坪，和 FAQ 的「3500坪」大致相符）、台灣上海馬來西亞泰國多地設廠、多彩花崗累計超過 1,000 萬 m²（這是集團說法，可能包含中國案場）。從這些資料看，鈴鹿是一家 **中型、跨國的外牆塗料製造商**，不是只做居家 DIY 的小品牌。

### Gaps
- 綠建材標章和新加坡 Green Label 的證號、有效期限，官網 HTML 和本次看過的圖片都沒有寫。可以到內政部建築研究所綠建材標章網站查詢，但本次沒有查。
- ISO 證書的發證單位、範圍和號碼都沒有公開；「ISO 14001:2026」字樣需要看高解析度原圖或證書才能確認。
- 資本額、員工數、營收，以及經濟部公司登記資料，本次都沒有查到。日本「鈴鹿株式會社」1945 年是否存在、目前和台灣公司的關係，只有官網自己的說法。

## 2. 官網產品線：司曼特系列、灰泥、MONOKrete、仿石／磚材、外牆系統、規格與 VOC

### Takeaway
官網把產品分成兩大塊：**居家室內的「STRATO® 司曼特」**，以及 **建案和外牆用的塗料系統**。司曼特在 2026 年已有 **5 個室內系列**：灰泥 SCT、彩色 SVL、歐紗 SMO、雲映 STS、嵐韻 SCI，嵐韻是 2026-11 的新品；另有室外用的「外牆水泥紋理漆」（MCT／MONOKrete）。外牆系統包括多彩花崗、仿石漆、質感塗料、複層紋膜、後製清水模，以及 KASTONE® 文化石。官網公開了材料價和「連工帶料參考價」，但沒有公開 VOC 數值。

### Cited Findings
- 【實測】首頁和產品選單：KASTONE® 文化石；室內司曼特（灰泥、彩色、歐紗、雲映、嵐韻）；室外司曼特；多彩花崗；仿石材漆；質感塗料；複層紋膜；後製清水模；另外有「目錄 & 價格表」「施工影片」「舊牆翻新」「案例展示」「經銷據點」「最新消息」「常見問題」等頁面。 — [首頁](https://suzukacoat.com.tw/)
- 【實測】產品頁的系列說明：
  - 多彩花崗（平面典雅／燒面質感）：厚度只有 0.8 mm，可模仿 90% 的光面花崗石。
  - 仿石漆（單彩石材調／陶磁石）：已研發 30 年以上。
  - 質感塗料（頁岩漆／陶砂骨材／彩紋漆）。
  - 複層紋膜（藝術幻影／強保塗料／細緻紋理／氟珞塗料）。
  - 後製清水模：採用氟素保護系統，「壽命長達15年以上」，全水性、不釋放甲醛。
  - 另有底漆與面漆。 — [產品介紹 products](https://suzukacoat.com.tw/products/)；[首頁](https://suzukacoat.com.tw/)；[後製清水模](https://suzukacoat.com.tw/tab_industrial_eces/)
- 【實測】灰泥司曼特 SCT 的官網色號共 10 色：SCT-301 銀灰色、302 天然灰色、303 鯊魚灰、304 花崗岩灰、305 鐵灰色、306 炭灰色、307 金屬灰、308 陰影灰色、309 淺白灰色、311 時尚灰。頁面建議消費者「購買前至經銷據點看實體色卡」。 — [灰泥系列 sct_tw2](https://suzukacoat.com.tw/product-category/sct_tw2/)
- 【實測】嵐韻系列 SCI（ISOLA）有 8 色：SCI-100 粉雪白、101 暖絮白、102 石霧白、105 霧砂灰、107 暮岩灰、110 霧茶杏、113 煙杏褐、117 石墨灰。型錄是 `Taiwan-Strato-Isola-E1.0_261123-R.pdf`，PDF 建立日期為 2026-11-18。 — [嵐韻系列 sci_tw7](https://suzukacoat.com.tw/product-category/sci_tw7/)；[Isola 型錄](https://suzukacoat.com.tw/wp-content/uploads/2026/11/Taiwan-Strato-Isola-E1.0_261123-R.pdf)
- 【實測】WordPress 頁面清單顯示，彩色司曼特有 SVL-402～417 的獨立色號頁（2022-02 建立），也有「司曼特（外裝版）」頁（slug `mct`，2022-04）。 — [WP REST pages](https://suzukacoat.com.tw/wp-json/wp/v2/pages?per_page=100)
- 【實測】價目表與 FAQ 的包裝、面積和價格：
  - 灰泥／彩色（SCT/SVL，2025-10 價目表）：每組含 1 L 底漆、1 L 主材、0.5 L 面漆，約可施作 2 坪；材料價 NT$2,000；「連工帶料參考價 *NT$6,000/坪」，不含基面處理，實際價格依師傅報價；影響價格的因素有塗裝區域、施工環境、面積大小、施工難易度、區域遠近和指定樣式。 — [SCT 價目表](https://suzukacoat.com.tw/wp-content/uploads/2025/10/taiwan-sct_6october2025.jpg)
  - 嵐韻（SCI，2026-11 價目表）：每組含 1 L 底漆、2 L 主材、0.8 L 面漆，約 2 坪；材料價 NT$2,200；連工帶料參考價 NT$6,500/坪，同樣不含基面處理。 — [SCI 價目表](https://suzukacoat.com.tw/wp-content/uploads/2026/10/taiwan-sci_6november2026.png)
  - FAQ 的寫法：灰泥／彩色「連工帶料參考工料價一組為8,000~12,000元」；外牆水泥紋理漆每組含 1 L 底漆、1 L 主材、0.8 L 保護面漆，材料 2,000 元，連工帶料每組 10,000～12,000 元；歐紗／雲映每組含 1 L 底漆、1 L 主材，材料 2,000 元，連工帶料每坪 6,000 元。 — [常見問題](https://suzukacoat.com.tw/tw_question/)
- 【實測】材質和限制：司曼特各系列的材質都寫「Styrene Acrylic Resin 苯乙烯丙烯酸樹脂和礦物質填料」。室內系列「只能用室內」，不能用在浴室或廚房；外牆水泥紋理漆室內外都可以用，但「不可施做於長期容易泡水區域」。保養方式是用半濕半乾的抹布擦，不要用清潔劑。 — [常見問題](https://suzukacoat.com.tw/tw_question/)
- 【實測】價目表和型錄上的環保標示有「低VOC & 無味」「無甲醛，不含鉛」「水性環保綠建材」，但 **沒有 VOC 數值（g/L）**，也沒有檢驗報告編號。馬來西亞版歐紗 Satin 型錄有底漆塗佈率「6.5–8.5 m²/L/coat」，主材每組可施作牆面 6–7 m²、天花板 5–6 m²。 — [SCT 價目表](https://suzukacoat.com.tw/wp-content/uploads/2025/10/taiwan-sct_6october2025.jpg)；[Satin 型錄](https://suzukacoat.com.tw/wp-content/uploads/2025/10/17-strato-metallics-satin-e2.1_2509.pdf)
- 【實測】一般外牆塗料的 FAQ：平均壽命約 12～15 年，依面漆等級可以更長；施工基面要求含水率低於 10%、pH 7.5～8.5、平整度小於 3 mm/m；彈性防水材的樹脂含量 40%。 — [常見問題](https://suzukacoat.com.tw/tw_question/)
- 【實測】KASTONE® 文化石：台灣鈴鹿從 2017 年開始引進，材料「取材自馬來西亞」。磚皮厚約 1～1.5 cm，堆砌石厚約 3～4.5 cm；施工費每台坪約 3,000～4,000 元；2～3 坪約一天可以完工。 — [公司介紹](https://suzukacoat.com.tw/introduction/)；[常見問題](https://suzukacoat.com.tw/tw_question/)
- 【實測】下載頁有 6 份牌價表（文化石、灰泥彩色、歐紗、雲映、嵐韻、外牆水泥紋理漆），以及約 15 份型錄（嵐韻、雲映、歐紗、司曼特綜合、彩紋漆、產品說明、石紋花崗岩、多彩花崗岩、單彩石材調、陶砂骨材、細緻紋理、藝術幻影、後製清水模、文化石平磚、文化石堆砌）。 — [目錄 & 價格表 download](https://suzukacoat.com.tw/download/)

### Inferences
- 【推論】官網列出的連工帶料參考價是每坪 NT$6,000～6,500，和 PChome 施工包 9–11 坪級距的折後每坪約 $5,700–6,900 很接近。小坪數級距的每坪價格明顯較高，等於把固定成本加了進去。PChome 包的定價看起來是以官網參考價為基準。
- 【推論】司曼特從 2022 年的 2–3 個系列，增加到 2026 年的 5 個系列，平均約每年推出一個新系列，新系列以「柔霧、白色系」為主，產品更新速度不慢。
- 【推論】「Low VOC」「綠建材」只用圖示表達，沒有公開數值和證號。對想強調礦物或低 VOC 證據的競品來說，這是可以做出差異的地方。

### Gaps
- VOC 實測值、甲醛檢測報告、各綠建材標章證號，官網 HTML 和本次看過的價目表圖片都沒有。圖片型錄（例如 2024 司曼特綜合目錄）本次沒有逐頁看。
- MONOKrete／MCT 價目表圖片（`2022/05/MCT-Price-.jpg`）已下載，但本次沒有看，價格以 FAQ 為準。

## 3. 服務與通路：經銷、工班、訓練、保固、展示廳、案例、設計師合作、社群

### Takeaway
官網顯示鈴鹿主要靠 **全台油漆行和建材行經銷** 銷售：司曼特經銷據點有 174 個，文化石據點有 28 個，範圍包括宜蘭、台東和澎湖。B2B 方面，它提供「塗裝諮詢＋工程施工／責任施工」，並展示大量建案、飯店和學校等公共案例。對設計師，2026 年夏天辦了《名明之間》案例徵集活動。官網 **沒有** 寫特約工班名單、工班認證或訓練制度，也沒有書面保固條款，而且完全沒有連到 PChome 施工服務。

### Cited Findings
- 【實測】經銷據點頁分成「司曼特據點」和「文化石據點」，並提醒「前往經銷據點購買前記得先打電話，因為不一定每家店面都有司曼特現貨」。本次逐列計數：司曼特據點共 174 個（花東 6、北部 68、中部 43、南部 57），文化石據點共 28 個（北部 2、中部 10、南部 16）。司曼特據點包括宜蘭、台東、澎湖和屏東小琉球等地。經銷商幾乎都是油漆行，另有少數工程行和建材行。 — [經銷據點 locations](https://suzukacoat.com.tw/locations/)
- 【實測】FAQ「由鈴鹿規劃塗裝及施工好處？」寫：塗料和塗裝的溝通順暢，可以依工地環境調整配方，「落實責任施工，杜絕材料和施工的責任推諉」；以及「產品全部MIT，品質及售後服務永久有保障」。 — [常見問題](https://suzukacoat.com.tw/tw_question/)
- 【實測】2022 年規格型錄列出四項「服務項目」：新品研發、塗料銷售（建築物內外牆塗料的生產和銷售）、塗裝諮詢（塗裝工程診斷分析和技術諮詢）、工程施工（新建工程、舊牆重塗、責任施工）。 — [5-Products-Specifications-Catalog-2022R.pdf](https://suzukacoat.com.tw/wp-content/uploads/2022/05/5-Products-Specifications-Catalog-2022R.pdf)
- 【實測】FAQ 回答 DIY 問題時寫：「此產品可自行DIY，不容易失敗，差別在於上第二道主材時，自己施作出來的紋路花色跟專業的師傅所施作的有所差別。」FAQ 也列出 DIY 工具清單。 — [常見問題](https://suzukacoat.com.tw/tw_question/)
- 【實測】施工影片頁有 7 支 YouTube 教學影片：嵐韻、灰泥／彩色、歐紗磨紗盤、歐紗不鏽鋼鏝刀、雲映、外牆水泥紋理漆、KASTONE 平磚與堆砌。 — [施工影片 learn](https://suzukacoat.com.tw/learn/)
- 【實測】展示廳：「SUZUKA® 鈴鹿展示廳」設在南投工廠同址，營業時間是週一到週五 08:00～17:00。官網只列出這一個展示廳。 — [聯絡我們 contact](https://suzukacoat.com.tw/contact/)
- 【實測】案例展示頁有三井 outlet、太子 W 時代、老爺行旅、橋王花園酒店、日月潭大飯店、馥麗溫泉大飯店、緩慢文旅、南峰高爾夫球場、永靖國小、蓓爾黛美學診所等。WordPress 頁面清單還有台中市立長安國小、黎明國中、國立中興大學人文大樓、興大化工館、大眾銀行、桔子飯店等案例，多數頁面建立於 2019–2020 年。 — [案例展示 tw_photo](https://suzukacoat.com.tw/tw_photo/)；[WP REST pages](https://suzukacoat.com.tw/wp-json/wp/v2/pages?per_page=100)
- 【實測】馬來西亞公司「在 Putrajaya 和 Cyberjaya 等地開始參與重點政府工程」；後製清水模型錄有 JAKIM（Putrajaya）案例。 — [公司介紹](https://suzukacoat.com.tw/introduction/)；[清水模型錄 2023](https://suzukacoat.com.tw/wp-content/uploads/2023/08/11-Exposed-Concerete-Effect-System-Catalog-2023-R.pdf)
- 【實測】舊牆翻新頁分成「獨立建物翻新」和「大廈公寓翻新」，賣點是提升老屋價值、延長建物壽命。 — [舊牆翻新 tw_renovation](https://suzukacoat.com.tw/tw_renovation/)
- 【實測】設計師合作：最新消息頁公布《名明之間》設計師活動，活動期間是 2026/7/23～2026/8/19。設計師填表單並附名片，就能參加每週抽獎；提供「符合資格的鈴鹿完工案例」並通過審核，可以直接獲得專業色溫棒（市價 NT$1,299，限 100 名）。得獎名單在 8/6、8/13、8/20 分三次公布，公布平台是官網、FB 和 IG，領獎要透過官方 LINE。 — [最新消息 tw_news](https://suzukacoat.com.tw/tw_news/)
- 【實測】社群和聯絡方式：Facebook 連結是 `facebook.com/suzukacoat/`（粉專名稱「鈴鹿 / 司曼特塗料」）；Instagram 是 `suzuka.taiwan`；LINE 官方帳號 ID 是 `@suzuka.tw`；網站右下角有 Chaty 浮動聯絡按鈕；首頁嵌入 Instagram 動態。 — [首頁](https://suzukacoat.com.tw/)；[聯絡我們](https://suzukacoat.com.tw/contact/)
- 【實測】官網所有頁面的 HTML 都沒有連到 PChome、momo 或蝦皮。用站內搜尋查「施工服務」只會回傳一般的搜尋頁，沒有相關內容。WordPress 的文章（posts）只有預設的「Hello world!」，消息都放在頁面（pages）裡。 — [站內搜尋](https://suzukacoat.com.tw/?s=%E6%96%BD%E5%B7%A5%E6%9C%8D%E5%8B%99)；[WP REST posts](https://suzukacoat.com.tw/wp-json/wp/v2/posts)
- 【摘要】PChome 施工服務包的內容（特約工班、5 級一口價、嘉南高免車馬費、場勘後取消扣 $3,000）沿用前期筆記，本次沒有重新打開 PChome 頁面。 — [PChome DEDQ2F-A900FY37C](https://24h.pchome.com.tw/prod/DEDQ2F-A900FY37C)

### Inferences
- 【推論】鈴鹿真正的主力通路是 **傳統油漆行經銷（B2B2C）＋建案工程直接施工（B2B）**。PChome 施工包只是零售端的實驗，官網甚至沒有把它當成正式服務推廣。
- 【推論】經銷據點在南部（57）和北部（68）都不少，但 PChome 施工包只做嘉南高。這表示施工包的區域限制來自 **工班產能**，不是銷售通路的覆蓋範圍。
- 【推論】官網的保固說法只有「永久有保障」和「壽命 12～15 年」這類宣傳語，沒有寫年限、範圍、責任方和不保固的情況。前期筆記說「沒有保固條款」，結論仍然成立，但要補充：官網有籠統的品質承諾。
- 【推論】《名明之間》用案例換贈品，可以同時累積設計師名單和完工案例。這等於補上前期筆記提到的「沒有評價、沒有案例累積」的缺口，只是對象是設計師，不是一般屋主。

### Gaps
- 特約工班或認證師傅的制度、名單、訓練課程，台灣官網都沒有。只有馬來西亞型錄出現 `suzuka.com.my/career-training`，本次沒有打開，所以不知道內容，也無法確認台灣是否有類似做法。
- FB／IG 追蹤數、貼文頻率，本次沒有查。
- 經銷據點表的「展示架」欄位在 HTML 裡是圖示或空白，無法判斷哪些店有展示架。

## 4. 施工服務是否擴展到嘉義、台南、高雄以外

### Takeaway
官網 **完全沒有提到** PChome 施工服務，也沒有提到區域擴展計畫，所以官網無法證實施工服務已經擴區。官網的施工說法是「實際價格依師傅報價為準」，並把消費者導向經銷據點和 LINE 洽詢，沒有自營的全台施工網。

### Cited Findings
- 【實測】價目表對連工帶料的說明是「實際價格依師傅報價為準」，並把「區域遠近」列為影響價格的因素之一，但沒有列出服務縣市。 — [SCT 價目表](https://suzukacoat.com.tw/wp-content/uploads/2025/10/taiwan-sct_6october2025.jpg)；[SCI 價目表](https://suzukacoat.com.tw/wp-content/uploads/2026/10/taiwan-sci_6november2026.png)
- 【實測】聯絡頁請消費者「撥打049-2251920致電我們，或者加入官網Line ID與我們聯繫」，沒有線上預約施工表單。 — [聯絡我們](https://suzukacoat.com.tw/contact/)

### Inferences
- 【推論】依官網資料，看不出施工服務已經從嘉南高擴展出去。若要確認是否擴區，應該直接看 PChome 頁面最新的「服務地區」和車馬費表，或詢問官方 LINE。

### Gaps
- 本次沒有重新打開 PChome 頁面，無法確認 2026-12 的服務區域是否和前期筆記不同。

## 對前期筆記 `suzuka_smart.md` 的更正與補充清單

> 本節是應委託要求另外增加的清單，用來直接對照前期筆記的段落。每一項都標出來源和實測依據。

1. **【更正】「1945 日本」說法的來源**：前期筆記把它歸給馬來西亞頁面和第三方型錄，並說「年份互相矛盾」。實際上，**台灣官網自己就寫了**「1945 日本鈴鹿株式會社成立；1977 引進鈴鹿品牌，南投建立保稅工廠；1980 創辦人承接台灣鈴鹿品牌」，2022 和 2023 年的台灣型錄也這樣寫。所以兩個年份不是互相矛盾，而是「日本源頭＋台灣引進」的品牌沿革。不過，1945 年日本公司的存在和目前雙方關係，仍然沒有第三方證據。前期推論「台灣鈴鹿化工應是本土廠」需要修正為：**台灣廠是 1977 年以引進日本品牌的方式設立，1980 年起由台灣經營者接手經營**。 — [introduction-2](https://suzukacoat.com.tw/introduction-2/)
2. **【補充】集團據點**：前期筆記只寫了台灣、馬來西亞和泰國。官網另外列出 **上海青浦（1999 或 2001；2010 PCK 廠）和河北石家莊（2013）**，並寫泰國在 2026 年建立新生產工廠。 — [introduction-2](https://suzukacoat.com.tw/introduction-2/)；[introduction](https://suzukacoat.com.tw/introduction/)
3. **【補充】工廠規模**：南投工廠約 12,000 m²，FAQ 寫「自有土地及廠房3500坪」；1977 年通過日本 JIS（官網自述）；2001 年馬來西亞公司取得 ISO 9002。 — [introduction](https://suzukacoat.com.tw/introduction/)；[tw_question](https://suzukacoat.com.tw/tw_question/)
4. **【補充】認證**：除了前期筆記看到的 ISO 9001 和 BSMI，官網的認證圖還有 ISO 14064、ISO 14064-1、ISO 14001 字樣標誌、綠建材類標誌，以及疑似正字標記。多彩花崗自稱取得台灣和新加坡綠建材標章；司曼特價目表印有新加坡 Green Label。**證號仍然查不到**，前期筆記的這個缺口仍未補上。 — [ISO.png](https://suzukacoat.com.tw/wp-content/uploads/2026/11/ISO.png)；[首頁](https://suzukacoat.com.tw/)
5. **【補充】英文法定名稱**：Suzuka Chemical Industrial Co., Ltd（2025 價目表）；2026 嵐韻價目表寫作 Suzuka Chemical Co., Ltd，兩者不同。 — [SCT 價目表](https://suzukacoat.com.tw/wp-content/uploads/2025/10/taiwan-sct_6october2025.jpg)
6. **【更正】產品線**：前期筆記從 PChome 頁面看，只看到灰泥／彩色、歐紗和 MONOKrete。官網的司曼特室內系列已有 **5 個**，新增雲映 STS 和 **嵐韻 SCI（2026-11 新品，材料價 $2,200，參考施工價 $6,500/坪）**。外牆還有多彩花崗、仿石漆、質感塗料、複層紋膜、後製清水模和 KASTONE 文化石。 — [首頁](https://suzukacoat.com.tw/)；[SCI 價目表](https://suzukacoat.com.tw/wp-content/uploads/2026/10/taiwan-sci_6november2026.png)
7. **【更正】SCT 色號名稱**：前期筆記依 PChome 寫「SCT-301 Natural Grey、302 Shark Grey…」，官網中文色名是「301 銀灰色、302 天然灰色、303 鯊魚灰…309 淺白灰色」，而且多了 **SCT-311 時尚灰**，共 10 色。PChome 和官網的色名對應可能有出入，應以官網為準，或再到 PChome 核對。 — [sct_tw2](https://suzukacoat.com.tw/product-category/sct_tw2/)
8. **【補充】官方參考施工價**：灰泥／彩色和歐紗／雲映的連工帶料參考價是 **$6,000/坪**，嵐韻是 $6,500/坪，都不含基面處理。FAQ 另外寫灰泥／彩色每組 8,000～12,000 元（約每坪 $4,000–6,000）。這可以用來驗證前期推論「PChome 包是市場行情價」：大坪數級距的每坪價格和官網參考價大致相同。 — [SCT 價目表](https://suzukacoat.com.tw/wp-content/uploads/2025/10/taiwan-sct_6october2025.jpg)；[tw_question](https://suzukacoat.com.tw/tw_question/)
9. **【更正】經銷網絡**：前期筆記寫「沒有找到建材行經銷名單」。官網其實有完整名單：**司曼特據點 174 個、文化石據點 28 個**，大多是油漆行，範圍包括宜蘭、台東和澎湖。 — [locations](https://suzukacoat.com.tw/locations/)
10. **【更正】設計師方案**：前期筆記寫「沒有找到設計師方案」。官網有 **2026/7/23～8/19《名明之間》設計師活動**，用填表抽獎和完工案例換色溫棒的方式募集案例。 — [tw_news](https://suzukacoat.com.tw/tw_news/)
11. **【補充】展示廳與服務項目**：南投工廠同址設有「SUZUKA® 鈴鹿展示廳」，週一到週五 08:00–17:00 開放。公司服務項目包含塗裝諮詢和工程施工／責任施工，也就是 B2B 建案施工。官網有 7 支施工教學影片，也有飯店、學校、國立大學等案例。 — [contact](https://suzukacoat.com.tw/contact/)；[spec catalog 2022](https://suzukacoat.com.tw/wp-content/uploads/2022/05/5-Products-Specifications-Catalog-2022R.pdf)；[tw_photo](https://suzukacoat.com.tw/tw_photo/)
12. **【更正】社群帳號**：前期筆記把 Facebook 寫成 `suzuka.taiwan`。官網的 FB 連結是 **`facebook.com/suzukacoat/`**，`suzuka.taiwan` 是 Instagram 帳號。LINE ID 是 **`@suzuka.tw`**（2025 價目表印 `@suzuka.taiwan`，2026 價目表和官網寫 `@suzuka.tw`）。 — [首頁](https://suzukacoat.com.tw/)；[contact](https://suzukacoat.com.tw/contact/)
13. **【補充】保固**：前期筆記說「沒有保固條款」，這仍然正確。官網只有「品質及售後服務永久有保障」、外牆塗料平均壽命 12～15 年、後製清水模壽命 15 年以上這類說法，**沒有書面保固年限、範圍或責任方**。 — [tw_question](https://suzukacoat.com.tw/tw_question/)；[tab_industrial_eces](https://suzukacoat.com.tw/tab_industrial_eces/)
14. **【補充】PChome 施工服務與官網的關係**：官網沒有任何連到 PChome 的連結，也沒有施工服務頁。工班認證和訓練制度在台灣官網也查不到（前期缺口仍在）；只有馬來西亞型錄出現 `career-training` 網址，內容未查。 — [WP REST pages](https://suzukacoat.com.tw/wp-json/wp/v2/pages?per_page=100)；[Satin 型錄](https://suzukacoat.com.tw/wp-content/uploads/2025/10/17-strato-metallics-satin-e2.1_2509.pdf)
15. **【維持】** 前期筆記中的 PChome 內容（5 級一口價、車馬費表、取消規則、試營運限嘉南高）本次沒有重新打開核對，暫時維持前期【觀察】的結論。
