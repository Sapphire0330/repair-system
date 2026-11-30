# 嘉寶莉 Carpoly 官網研究（行動版 https://www.carpoly.com/wap/ 與桌面版 https://www.carpoly.com/）

> **研究狀態（2026-11-30）**：本次已實際連上官網。方法如下：
> - `curl` 抓取 HTML：兩版都是 UTF-8 編碼的 Vue 單頁應用（SPA），HTML 只有空的 `<div id="app">`，內容由 JS 從 `https://www.carpoly.com/wwwapi/api/...` 取得 JSON 後才畫出來。
> - 用 Playwright（Chromium）渲染約 40 個頁面：行動版模擬 iPhone 13（390px 寬），桌面版用 1440×900。並記錄頁面文字、連結、API 呼叫與截圖。
> - 直接查詢公開 JSON API（產品、案例、門市、新聞、選單），用來統計數量。
> - **無法連線**：`https://en.carpoly.com/`（英文站）、`http://www.wangee.cn/`（萬宜子品牌站），本環境代理回應 403（未被允許），**不代表網站失效**；`www.jbl-xcl.com`、`www.sanval.com.cn`、天貓、京東等外部站也未開啟。
> - 原始下載檔只存放在暫存目錄，視為不受信任資料；以下內容均為觀察結果，推論與未驗證項目另外標示。
> - 官網頁面公開列出認證施工人員的姓名與證號，本筆記**刻意不轉錄個人資料**。

## 1. 品牌定位、產品線與網站結構

### Takeaway
官網把嘉寶莉定位為「用塗料裝飾和保護我們熱愛的世界」的多事業集團。首頁以「產品領域」四宮格分成**裝修（家裝零售）、建築（工程漆）、工業（家具漆／工業漆／油墨）、國際**，並有地坪、自然塗、尚微等子品牌或外部站連結。家裝與工程兩區內容最完整；工業與國際偏簡介性質，部分頁面在桌面版是空白。

### Cited Findings
**定位與企業背景（官網自述）**
- 桌面版 `<title>` 為「嘉宝莉官方网站-用涂料装饰和保护我们热爱的世界」；行動版標題只有「嘉宝莉」，子頁才變成「主页 - 嘉宝莉」等。— [桌面首頁](https://www.carpoly.com/)；[行動首頁](https://www.carpoly.com/wap/)
- 集團介紹的自述：1993 年於順德杏壇創立；第一個十年建立木器家具漆的市場領先地位，第二個十年跨入內牆漆，第三個十年發展工程漆。業務涵蓋木器塗料、內外牆建築塗料、工業塗料、地坪材料、外牆保溫、藝術塗料、防水塗料、石藝漆、裝修輔料、油墨與塗裝服務。2011 年起列入 Coatings World 全球頂級塗料企業榜。2024 年與北新建材（000786.SZ）聯合重組，成立「北新嘉寶莉」。— [集團介紹（行動版）](https://www.carpoly.com/wap/about/introduce)
- 聯絡頁列出的法人：北新嘉寶莉塗料集團股份有限公司（江門），以及廣東、上海、河北、四川、安徽子公司、廣東自然塗化工、河北尚微建築材料、陝西嘉寶莉建築節能科技。— [聯絡我們](https://www.carpoly.com/wap/about/contact)
- 加盟頁自述「全球涂料35强、年销售额35亿、品牌价值258.92亿、全国8大生产基地、7大政府认定科研平台」；工程漆頁則寫「全国九大工厂布局」。**同一網站對工廠數說法不一（8 vs 9）**，年份也未註明。— [招商加盟（桌面）](https://www.carpoly.com/about/zsjm)；[建築塗料首頁（桌面）](https://www.carpoly.com/architecture)

**產品分類（首頁「產品領域」）**
- 裝修：家庭裝修、藝術塗料、明星產品、焕新家。建築：建築塗料、地坪材料（外連 jbl-xcl.com）、自然塗（**連回首頁本身，等於失效連結**）、尚微（外連 sanval.com.cn）。工業：家具塗料、工業塗料、油墨。國際：BU International（en.carpoly.com）、Euroquimica（euroquimica.com）。— [行動首頁](https://www.carpoly.com/wap/)
- 家裝產品列表的頁籤：全部／明星產品／藝術塗料／內牆塗料／石藝漆／木器漆／防水產品／輔材‧美縫／萬宜漆。— [產品列表](https://www.carpoly.com/wap/furnish/product/list?type=1)
- 公開產品 API 共回傳 **560 筆產品**；依 department_id：家庭裝修 333、工程 90、油墨 77、工業 43、家具 17（部門名稱對照取自 `index/getDepartmentList`）。— [產品 API](https://www.carpoly.com/wwwapi/api/product/getList)；[部門 API](https://www.carpoly.com/wwwapi/api/index/getDepartmentList)
- 部門清單另有「地坪、建築節能、公益」。— [部門 API](https://www.carpoly.com/wwwapi/api/index/getDepartmentList)
- 木器／家具漆：家具塗料頁分 WB 系列、UV 系列、PU 系列、木蠟油系列、木工膠系列，另有品牌故事、前沿趨勢，並以 QR code 引導到公眾號、小程序「嘉宝莉涂装优选库」與視頻號。— [家具塗料](https://www.carpoly.com/wap/industry/furniture)
- 家用木器漆（如「美丽门」系列）要靠站內搜尋才找得到，搜尋「木器漆」得到 11 筆結果。— [全站搜尋](https://www.carpoly.com/wap/search)
- 藝術塗料分四個系列：自然石材（雅晶石、晶钻彩、科尔洛、微水泥）、織革（小羊皮等）、金屬（维拉特等）、肌理（格莉翠丝等）。案例依風格分為現代簡約、工業風、新中式、法式風。— [藝術塗料](https://www.carpoly.com/wap/furnish/art-paint)
- 石藝漆（別墅外牆仿石）有「星耀」系列，以及 8 步「外牆一站式體系」（立面防水→外牆分格→…→面漆罩光），每一步附用量與施工步驟。— [石藝漆](https://www.carpoly.com/wap/furnish/stone-art-paint)
- 工業塗料分兩大體系：工程防腐（鋼結構、儲罐、橋梁、電廠、飲用水設施）與機械裝備（工程機械、機床、輸變電、叉車）；產品有工程防腐、工程機械、鋼構防腐、住人集裝箱塗料。— [工業塗料](https://www.carpoly.com/wap/industry/coatings)
- 油墨有七大系列（塑膠、玻璃、UV、金屬塗層、四色、尼龍、科乐尼）。— [油墨](https://www.carpoly.com/wap/industry/ink)
- 子品牌：萬宜（2008 年創立，主打年輕化、高性價比）、珐蓝邸（桌面頁尾外連 flaster.cn）。— [萬宜漆](https://www.carpoly.com/wap/furnish/wangee)；[桌面首頁頁尾](https://www.carpoly.com/)

**網站結構與導覽**
- 桌面版頂部導覽：主页／关于我们／装修／建筑／工业／国际EN／购买（「購買」直接連到天貓）。頁尾的網站地圖分為：關於我們、裝修-產品、裝修-服務、裝修-子品牌、工業、國際、購買，另有「常用链接：嘉宝莉VR设计、客户门户（7.carpoly.com）、供应商门户（bip.carpoly.com）」。— [桌面首頁](https://www.carpoly.com/)
- 建築（工程漆）區有自己獨立的子導覽：首页／产品中心／解决方案／工程案例／关于工程漆（桌面多一個「人才招聘」）。— [建築首頁（行動）](https://www.carpoly.com/wap/architecture/index)
- 桌面版的 `/industry` 與 `/international` 渲染後只有頂部導覽，沒有內容。— [桌面 /industry](https://www.carpoly.com/industry)；[桌面 /international](https://www.carpoly.com/international)
- 行動版 `/wap/about/cooperation` 會被導到 404。— [行動版 cooperation](https://www.carpoly.com/wap/about/cooperation)

### Inferences
- 網站資訊架構以**事業部**劃分，而不是依受眾或用途劃分。想找「木器漆」的人可能分不清要去「裝修→木器漆」（家用）還是「工業→家具塗料」（家具廠用）。
- 首頁主視覺是藝術塗料與時尚雜誌的合作廣告，反映目前行銷重心偏向家裝藝術塗料（依截圖判斷）。

### Gaps
- en.carpoly.com、wangee.cn、flaster.cn、jbl-xcl.com、sanval.com.cn、euroquimica.com 均未開啟，無法評估子站。
- 「自然塗」連結指回首頁，是暫時性錯誤還是品牌已下架，無法判斷。

## 2. 行動版 /wap/ 體驗與語言

### Takeaway
行動版與桌面版是**兩套分開維護的 SPA**（不同的 JS bundle），用行動裝置 UA 開桌面網址會自動導到 `/wap/`。行動版有固定的底部工具列，也有站內搜尋，390px 寬下沒有水平捲動。但有多個頁面在行動版是空白（焕新家、色彩靈感），子導覽不是可抓取的 `<a>` 連結，產品卡片點擊後也未見跳轉（未完全驗證）。**全站只有簡體中文**，唯一的外語入口是「国际EN」外連英文站。

### Cited Findings
- 用 iPhone UA 請求 `https://www.carpoly.com/` 會轉址到 `/wap/`。行動版載入 `/wap/assets/index-*.js`（約 282 KB），桌面版載入 `/js/app.*.js` 與 vendor chunk；兩版都嵌入百度統計 `hm.baidu.com`。— [行動首頁](https://www.carpoly.com/wap/)；[桌面首頁](https://www.carpoly.com/)
- 行動版版面：頂部是漢堡選單＋Logo＋搜尋放大鏡；底部固定工具列有「门店查询／漆量计算／便捷工具／联系我们」；首頁依序為主視覺輪播、產品領域四宮格、最新資訊（3 則，2026-11 日期）、頁尾熱線與社群。— [行動首頁](https://www.carpoly.com/wap/)（Playwright 截圖觀察）
- 行動版首頁內文的字級多為 12.5–14.6px，標題 26px（以 computed style 統計）。在 iPhone 13 模擬下 scrollWidth 等於 390，沒有水平溢出。從 `load` 事件起算約 5.5–12 秒（兩次量測）；若等網路完全靜止（networkidle）則約 36 秒。以上量測都在本雲端環境，不代表大陸或台灣使用者的實際速度。— [行動首頁](https://www.carpoly.com/wap/)
- **空白頁**：行動版「焕新家」`/wap/furnish/serve/oldroom` 與「色彩灵感」`/wap/furnish/color-inspiration` 渲染後只有頁首與頁尾、沒有主體內容（截圖確認焕新家為空）。桌面版同名頁面則有完整內容。— [行動焕新家](https://www.carpoly.com/wap/furnish/serve/oldroom)；[行動色彩靈感](https://www.carpoly.com/wap/furnish/color-inspiration)；[桌面焕新家](https://www.carpoly.com/furnish/serve/oldroom)
- 行動版建築區的子導覽（首页／产品中心／解决方案／工程案例／关于工程漆）與案例清單在 DOM 中**沒有 `<a href>`**，Playwright 抓不到連結（靠 JS 點擊事件導航）。— [工程案例（行動）](https://www.carpoly.com/wap/architecture/case/index)
- 在行動版產品列表點擊「了解更多」後，6 秒內網址沒有改變（只測了第一個符合文字的元素，**可能點到非連結元素，屬未完全驗證**）。直接開 `/wap/furnish/detail?id=1392` 會導到 404。— [產品列表](https://www.carpoly.com/wap/furnish/product/list?type=1)
- 工程產品詳情 `/wap/architecture/product/detail?id=750` 有「产品特点／施工方法／工艺流程／执行标准」頁籤，但用該 id 打開時頁籤內容是空的。可能是 id 體系不同（該頁呼叫的是 `goods/goods_detail` API），**未驗證**。— [工程產品詳情](https://www.carpoly.com/wap/architecture/product/detail?id=750)
- 站內搜尋分成「产品／活动／资讯」三類。搜尋簡體「木器漆」得到 11 筆；搜尋繁體「塗料」得到 **0 筆**（「暂无相关信息」），表示搜尋不做繁簡轉換。— [全站搜尋](https://www.carpoly.com/wap/search)
- 語言：行動版 `<html lang="en">`（實際內容卻是簡體中文，標記錯誤），桌面版 `lang=""`。沒有繁體中文切換；只有「国际EN」連到 `https://en.carpoly.com/`（本環境無法開啟）。— [行動首頁](https://www.carpoly.com/wap/)；[桌面首頁](https://www.carpoly.com/)
- 桌面版多數子頁的 `<title>` 都相同（「嘉宝莉官方网站-用涂料装饰和保护我们热爱的世界」），行動版則每頁有各自的標題。— [桌面建築頁](https://www.carpoly.com/architecture)；[行動工程漆](https://www.carpoly.com/wap/architecture/engineeringPaint)

### Inferences
- 兩套 SPA、內容不同步（行動版有空白頁、桌面版 `/industry` 空白），是典型的維護成本問題。
- 純 JS 渲染、桌面頁標題相同、行動版 `lang` 錯誤，對 SEO 與無障礙（螢幕閱讀器發音）都不利。

### Gaps
- 漢堡選單展開後的完整內容未擷取。
- 「便捷工具」底部按鈕的內容未點開。
- 未在真實手機或台灣網路下測速。

## 3. 專業資源：TDS/SDS、工程服務、集採、認證、案例

### Takeaway
**沒有看到任何可下載的 TDS／SDS（MSDS）或規格書 PDF**：產品 API 雖有 `pro_pdf` 欄位，但 560 筆全部為空。技術資訊以頁面文字形式零散呈現（約 268 筆有 `tech_param` 文字，內容混雜施工、乾燥時間與洩漏處置等）。工程漆區的強項是**案例數量多**、有依場景分類的解決方案、列出房企獎項與服務承諾。集採與認證資訊大多埋在新聞稿中，沒有獨立的資料頁。

### Cited Findings
**TDS／SDS／技術資料**
- 產品 API 的 560 筆中，`pro_pdf` 有值者為 **0**；`tech_param` 有內容者 268 筆，其中 65 筆含「理论」（理論塗布量）、41 筆含「干燥」、0 筆含「VOC」字樣。— [產品 API](https://www.carpoly.com/wwwapi/api/product/getList)
- 範例：「超净植萃高遮盖亮显劲白墙面漆」的 `tech_param` 欄位內容是洩漏處置說明（「如果泄漏，可以使用沙或泥土覆盖进行吸收…」），屬於 SDS 片段，被放在「技術參數」欄位。— [產品 API](https://www.carpoly.com/wwwapi/api/product/getList)
- 工程產品詳情的頁籤設計包含「执行标准」，但實測內容為空（見第 2 節）。— [工程產品詳情](https://www.carpoly.com/wap/architecture/product/detail?id=750)
- 石藝漆頁的施工步驟較具體，例如防水材料「两遍约2-2.5kg/㎡，厚度约1-1.2mm」。— [石藝漆](https://www.carpoly.com/wap/furnish/stone-art-paint)

**工程（建築塗料／工程漆）**
- 工程漆產品中心分外牆塗料、內牆塗料、塗料配套、輔材四類，列出真石漆、岩片漆、多彩花岗漆、反射隔熱系列、水性氟碳金屬漆、硅烷浸渍剂、防涂鸦清漆等 30 多項。— [產品中心（行動）](https://www.carpoly.com/wap/architecture/product/center)
- 系列：真石漆、艺术多彩、莉彩、质感涂料、水性外墙、弹性抗裂、功能涂料、桥梁系列（含丙烯酸／聚氨酯／氟碳／有机硅體系）。— [建築塗料首頁（桌面）](https://www.carpoly.com/architecture)
- 解決方案依 10 種場景分類（醫院、學校、舊翻新、廠房、公共建築、住宅小區、酒店、辦公大樓、商業街、橋梁隧道），並列出產品性能宣稱，例如內牆無機塗料「承受≥1200℃不燃烧」、釉面漆「耐洗刷50000次以上」、真石漆「10-15年使用寿命」。— [解決方案](https://www.carpoly.com/wap/architecture/solution)
- 服務承諾：專屬定製塗裝方案、「3X10前中后精细服务」、「7X24小时响应」、定期項目回訪；桌面版另有「6大服务支持政策」「下单到货14工作日」「TMS实时查看物流」。— [解決方案](https://www.carpoly.com/wap/architecture/solution)；[建築塗料首頁（桌面）](https://www.carpoly.com/architecture)
- 「关于工程漆」自述與 4000 多家專業經銷商合作，直接服務開發商、建築商與央國企；列出國家認定企業技術中心、國家級綠色工廠等平台，以及「获国家专利授权317项，其中发明专利201项」；並列出房企供應商獎項，如「中国房地产业协会5A供应商」「首选供应商·工程漆全品类」。— [關於工程漆](https://www.carpoly.com/wap/architecture/engineeringPaint)
- 「500强开发商首选品牌」標語。— [建築首頁（行動）](https://www.carpoly.com/wap/architecture/index)

**集採／開發商合作**
- 沒有獨立的「戰略集採」頁面；相關資訊在新聞中。新聞 API 中標題或內文含「集采」者 24 篇，例如 2026-07-03「七月开门红！北新嘉宝莉中标央企全国集采」，內容為中標中建六局 2026 年內外牆塗料全國集採。— [新聞 API](https://www.carpoly.com/wwwapi/api/news/getList)；[品牌資訊列表](https://www.carpoly.com/wap/about/advisory)
- 加盟頁有線上「加盟申请」表單，可勾選經銷產品類型：家装墙面漆、艺术涂料、防水材料、外墙石艺漆、油墨涂料、建筑涂料、工业涂料。— [招商加盟（桌面）](https://www.carpoly.com/about/zsjm)
- 頁尾有「营销平台」（sc.carpoly.com）、「采购平台／供应商门户」（bip.carpoly.com）、「客户门户」（7.carpoly.com）等登入型入口（未開啟）。— [行動首頁](https://www.carpoly.com/wap/)；[桌面首頁](https://www.carpoly.com/)

**案例**
- 工程案例依「應用體系／產品體系／所在區域」篩選，行動版列出 100 多個項目名稱，包括鳥巢、香港迪士尼、央視總部大樓、北京大興機場、碧桂園相關項目、老舊小區改造等。— [工程案例（行動）](https://www.carpoly.com/wap/architecture/case/index)
- 案例分類 API：住宅、工商、醫療教育、舊翻新、橋梁隧道、地坪漆、建築節能。— [建築選單 API](https://www.carpoly.com/wwwapi/api/architecture/getMenu)
- 工業案例（工程機械、特種車輛、橋梁防腐）的內容是長圖拼接，2023 年上傳。— [案例 API](https://www.carpoly.com/wwwapi/api/projectCase/getList)；[工業塗料](https://www.carpoly.com/wap/industry/coatings)

**環保認證（含十環）**
- 沒有獨立的認證／檢測報告下載頁。認證多寫在產品描述與新聞中，例如產品描述提到 UL GREENGUARD 金級、法國 A+、FDA 食品接觸、歐盟 REACH、中國綠色產品認證。— [全站搜尋結果](https://www.carpoly.com/wap/search)
- 新聞稱超淨系列通過美國綠色衛士金級、歐盟 REACH、FDA、**中國十環**、法國 A+ 等認證，並稱是首家獲國檢集團「国检i+」氣味金級認證的塗料企業（2024-12-16，id 1257）；另一篇稱取得德國藍天使認證（2023-12-22，id 1142）；內牆無機塗料獲「绿色建材三星」認證（2025-10-31，id 1324）。— [新聞 API](https://www.carpoly.com/wwwapi/api/news/getList)
- 石藝漆頁推薦產品名稱直接寫「別墅外牆防水漿料（柔韌性）（中国十环）」。— [石藝漆](https://www.carpoly.com/wap/furnish/stone-art-paint)
- 新聞 API 中含「十环」的文章 9 篇，含「法国A+」11 篇，含「绿色建材」5 篇。— [新聞 API](https://www.carpoly.com/wwwapi/api/news/getList)

### Inferences
- 對要寫規範或送審的專業使用者來說，缺少可下載 PDF（TDS／SDS／檢測報告／認證證書）是最大短板。網站很可能預期透過業務或經銷商索取資料（**未驗證**）。
- 認證聲明分散在行銷文字中，無法確認證書編號與有效期。

### Gaps
- 未找到認證證書影像或編號的查詢頁。
- 未驗證客戶門戶／營銷平台登入後是否提供 TDS／SDS。
- 新聞詳情頁的前台網址格式未確認，因此新聞以 API 及 id 引用。

## 4. 消費者資源：色彩、門市、電商、焕新家（刷新服務）、售後

### Takeaway
家裝消費者的工具相對齊全：門市查詢（API 顯示 3,471 筆）、漆量計算、美縫選色與用量計算、真偽查詢、認證人員查詢、色彩靈感（桌面版有色號與 VR 色彩空間）、焕新家 9+1 刷新服務與線上預約、客服表單、京東／天貓連結。但行動版的焕新家與色彩靈感頁面空白，關鍵的刷新服務在手機上無法使用。

### Cited Findings
- **門市查詢**：桌面與行動版都可依地區查詢「专卖店」，每筆有地址與「地图」連結；門市 API 回傳 `count: 3471`。本次看到的第一頁全是「嘉宝莉艺术涂料体验店」，分布在山東、海南、內蒙古、江西等地。— [專賣店查詢（桌面）](https://www.carpoly.com/furnish/store)；[行動版](https://www.carpoly.com/wap/furnish/store)；[門市 API](https://www.carpoly.com/wwwapi/api/store/getList)
- **漆量計算**：可計算內牆漆用量（輸入房間建築面積，輸出面漆與底漆的公斤數）與防水產品用量。— [漆量計算](https://www.carpoly.com/wap/furnish/paint)
- **美缝选色**：可選瓷磚花紋與美縫顏色，並計算美縫劑用量（瓷磚面積單位顯示為「m³」，**單位錯誤**，應為 m²）。— [美縫選色](https://www.carpoly.com/wap/furnish/beautiful)
- **色彩靈感（桌面）**：「VR色彩空间」分現代、中式、法式、侘寂風格；「色彩探索」依色系（近白、橙、黃、中性、紫、藍、綠、紅）列出色號，如「YR 26 92 03-P 纯粹白」，格式類似色相／明度／彩度編碼；「生活灵感」文章最新一篇為 2023-04-18。— [色彩靈感（桌面）](https://www.carpoly.com/furnish/color-inspiration/index)
- **嘉寶莉VR**：連到酷家樂登入頁 `kujiale.com/vc/carpoly/login`，需要登入。— [行動首頁](https://www.carpoly.com/wap/)
- **焕新家（刷新服務，桌面）**：9+1 標準服務（随时预约、免费基检、方案定制、合同保障、遮蔽保护、一站涂装、全程掌控、清洁归位、标准验收、无忧质保「365天质保，2小时快速响应」）。服務項目有內牆、藝術塗料牆面、木器、廚衛、陽台、外牆焕新；服務範圍「20个省级行政区、62个城市、89个门店」，並有「离我最近的3家门店」與「免费预约」。— [焕新家（桌面）](https://www.carpoly.com/furnish/serve/oldroom)
- 家庭裝修頁也有 9+1 流程說明與「一站式塗裝產品體系」8 步驟（線槽處理→…→裝飾面漆），桌面版每步附「点击播放」影片。— [家庭裝修（行動）](https://www.carpoly.com/wap/furnish/decoration)；[桌面](https://www.carpoly.com/furnish/decoration)
- **電商**：頁尾有京東店鋪（mall.jd.com/index-778804）與天貓（carpoly.tmall.com）；桌面主導覽「购买」直連天貓。產品層級的電商連結很少：560 筆中只有 7 筆有天貓網址、8 筆有京東網址。— [桌面首頁](https://www.carpoly.com/)；[產品 API](https://www.carpoly.com/wwwapi/api/product/getList)
- **售後／客服**：「客服中心」表單可選服務諮詢、產品諮詢、招商諮詢、其他，填寫姓名、聯繫方式、地區；熱線 400-168-2227（週一至週五 8:30-12:00、13:30-17:30）；「人工客服」連到 Udesk 線上客服。— [客服中心（桌面）](https://www.carpoly.com/customer-service)；[聯絡我們](https://www.carpoly.com/wap/about/contact)
- **真偽查詢**：輸入產品標識碼與驗證碼，另有掃碼與電話查詢方式。— [真偽查詢](https://www.carpoly.com/wap/furnish/serve/authenticity)
- **認證人員查詢**：可查墙艺师、销售顾问、设计师、CTA中级美缝师、高端别墅外墙涂装顾问的證書，頁面說明用途是「为避免因证件假冒…核实工作人员专业证件」。頁面公開列出持證人姓名、證號與所屬門店地址。— [認證查詢（桌面）](https://www.carpoly.com/furnish/serve/certified)

### Inferences
- 焕新家、真偽查詢、認證查詢、漆量計算這些「服務型」功能，比多數塗料品牌官網更完整，適合作為**家裝服務閉環**的參考。
- 但手機是家裝消費者的主要瀏覽裝置，行動版焕新家空白會直接影響預約轉換（以觀察為基礎的推論）。
- 認證查詢公開列出個人姓名與門店，在台灣個資法的語境下可能需要另外考量（屬推論）。

### Gaps
- 焕新家線上預約表單的實際欄位與送出流程未測（不應送出測試資料）。
- 門市「地图」連結指向哪個地圖服務未確認。
- 色號是否提供 RGB／LRV、能否下載色卡：未見，但只看了第一頁色彩清單。

## 5. 設計師靈感：藝術塗料、質感、色彩、趨勢

### Takeaway
藝術塗料是官網視覺與內容最用心的一區：四大系列各有中英文名，並依室內風格提供案例圖。桌面版有依風格分類的 VR 色彩空間與色號清單。但缺少可下載的高解析材質圖、色號數值（RGB／LRV）、樣板申請流程，「生活靈感」文章也停在 2023 年。

### Cited Findings
- 藝術塗料產品有中英雙名（雅晶石 Quartz Stone、微水泥 Micro Cement、维拉特 Viraat、晶钻彩 Crystal Diamond、科尔洛 Kollo），每項有質感描述，例如微水泥「强疏水性，防霉防潮，耐晒阻燃，可全屋铺装」。— [家庭裝修（桌面）](https://www.carpoly.com/furnish/decoration)
- 藝術塗料頁有「领先篇／起源篇」影片、四系列（自然石材、織革、金屬、肌理）、依風格分類的案例（現代簡約、工業風、新中式、法式風），以及「立即预约」。— [藝術塗料](https://www.carpoly.com/wap/furnish/art-paint)
- 新聞稱藝術塗料「突破18项国家发明专利」，並曾獲「国家级制造业单项冠军」。— [新聞 API](https://www.carpoly.com/wwwapi/api/news/getList)
- 家具塗料區有「前沿趋势」與「品牌故事」子頁（furniture-frontierTrends），提供給家具業者。— [家具塗料](https://www.carpoly.com/wap/industry/furniture)
- 色彩靈感的「生活灵感」文章日期為 2022-03 至 2023-04。— [色彩靈感（桌面）](https://www.carpoly.com/furnish/color-inspiration/index)

### Inferences
- 對表面／室內設計師來說，網站適合「看效果」，但不適合「拿去做設計」（沒有素材下載、數值色碼或 BIM／材質貼圖）。

### Gaps
- 藝術塗料單品詳情頁未成功開啟（行動版產品詳情點擊未跳轉，見第 2 節）。
- 未確認是否有年度流行色發布。

## 6. 四類受眾優缺點評估，與台灣／繁體中文使用者的問題

### Takeaway
嘉寶莉官網對**中國大陸家裝消費者**與**開發商／工程商**最有用（服務工具多、案例與集採背書強）；對**建築師**最弱（沒有 TDS／SDS／規格書下載、認證無證書）；對**室內／表面設計師**是中等（藝術塗料呈現佳，但沒有素材）。對台灣使用者來說，全站簡體、搜尋不支援繁體、服務與門市只涵蓋中國大陸，基本上無法直接使用。

### Cited Findings（依受眾整理，皆為上文觀察）
**(1) 消費者／屋主**
- 優點：底部固定的「门店查询／漆量计算」，見[行動首頁](https://www.carpoly.com/wap/)；焕新家 9+1 服務與免費基檢承諾，見[桌面焕新家](https://www.carpoly.com/furnish/serve/oldroom)；真偽查詢，見[真偽查詢](https://www.carpoly.com/wap/furnish/serve/authenticity)；施工人員證書查詢，見[認證查詢](https://www.carpoly.com/furnish/serve/certified)；京東／天貓入口。
- 缺點：行動版焕新家與色彩靈感空白，見[行動焕新家](https://www.carpoly.com/wap/furnish/serve/oldroom)；產品頁很少直接連到電商（7／560 筆）；美縫計算單位標示錯誤（m³），見[美縫選色](https://www.carpoly.com/wap/furnish/beautiful)；產品詳情在行動版點擊未跳轉（未完全驗證）；「自然塗」連結失效。

**(2) 開發商／承包商**
- 優點：獨立的工程漆子站，提供產品中心、10 種場景解決方案與 100 多個工程案例，見[工程案例](https://www.carpoly.com/wap/architecture/case/index)；房企 500 強供應商獎項與 5A 供應商，見[關於工程漆](https://www.carpoly.com/wap/architecture/engineeringPaint)；7×24 小時響應、14 個工作日到貨等服務承諾，見[桌面建築頁](https://www.carpoly.com/architecture)；集採中標新聞；經銷加盟線上表單，見[招商加盟](https://www.carpoly.com/about/zsjm)。
- 缺點：沒有可下載的 TDS／SDS／報價規格；集採資訊散落在新聞中；案例主要是名稱清單與圖片，行動版沒有可分享的案例網址（無 `<a>` 連結）。

**(3) 建築師**
- 優點：有依建築類型（醫院、學校、橋隧等）的解決方案，並列出性能宣稱（如不燃 A 級、耐洗刷次數），見[解決方案](https://www.carpoly.com/wap/architecture/solution)；反射隔熱、無機塗料等產品線與綠建相關。
- 缺點：`pro_pdf` 全空，「执行标准」頁籤實測無內容，見[工程產品詳情](https://www.carpoly.com/wap/architecture/product/detail?id=750)；認證（十環、綠色建材三星、法國 A+）只寫在新聞與行銷文字中，沒有證書編號或報告；沒有 VOC 數值欄位；沒有 CAD／BIM 或規範條文（spec）範本。

**(4) 室內／表面設計師**
- 優點：藝術塗料有四大系列、中英文名、依風格分類的案例與影片，見[藝術塗料](https://www.carpoly.com/wap/furnish/art-paint)；桌面版有色號體系與 VR 風格空間，見[色彩靈感](https://www.carpoly.com/furnish/color-inspiration/index)；設計師認證制度。
- 缺點：沒有高解析材質或樣板下載，沒有 RGB／LRV；靈感文章停在 2023 年；VR 工具要登入酷家樂；行動版色彩靈感空白。

**台灣／繁體中文使用者**
- 全站只有簡體中文，沒有繁體版；行動版 `lang="en"` 標記錯誤。— [行動首頁](https://www.carpoly.com/wap/)
- 站內搜尋輸入繁體「塗料」得到 0 筆。— [全站搜尋](https://www.carpoly.com/wap/search)
- 門市、焕新家服務範圍、熱線（400 號碼）、電商（京東／天貓）都是中國大陸通路；新聞中含「台湾」的文章為 0 篇（含「香港」者 9 篇，多為案例提及）。— [門市 API](https://www.carpoly.com/wwwapi/api/store/getList)；[新聞 API](https://www.carpoly.com/wwwapi/api/news/getList)
- 唯一的外語入口是英文國際站，本環境無法開啟，是否涵蓋台灣代理商未知。— [行動首頁](https://www.carpoly.com/wap/)
- 色號、計算工具使用中國大陸慣用語（如「乳胶漆」「美缝」「腻子」），對台灣使用者需要另外對照術語（「批土」等）。— [產品列表](https://www.carpoly.com/wap/furnish/product/list?type=1)

### Inferences
- 對本次「四大塗料品牌網站比較」而言，嘉寶莉值得參考的是**服務工具化**（真偽、認證、漆量、焕新預約）與**工程子站**的組織方式；應避免的是行動版與桌面版內容不同步、技術文件無法下載、繁簡與地區化缺失。
- 從台灣使用者的角度，網站幾乎只有品牌認識用途，沒有可落地的購買或服務管道（推論，基於上列觀察）。

### Gaps
- 未取得台灣是否有代理商或通路的資料（官網與新聞都沒有提到）。
- 未測試從台灣網路連線的實際速度。
- 英文國際站內容未知。

## 附錄：公司背景（沿用前次研究，第二手資料）

- 嘉寶莉總部位於廣東省江門市；產業名錄稱其在木器塗料、建築塗料等民用塗料領域具明顯優勢 — [Coatings World 公司檔案（搜尋摘要）](https://www.coatingsworld.com/top-company-profile/carpoly)
- 旗下品牌（依 Coatings World 名錄摘要）：Wangee、Duke、Fabrico、Flaster。**本次官網觀察已確認**：萬宜（Wangee）與珐蓝邸（flaster.cn）仍出現在官網；「广东自然涂化工」聯絡信箱網域為 fabrico.com.cn — [萬宜漆](https://www.carpoly.com/wap/furnish/wangee)；[聯絡我們](https://www.carpoly.com/wap/about/contact)；Duke 在官網未見。
- 北新建材以約 40.74 億元人民幣受讓嘉寶莉化工集團 78.34% 股權；報導稱嘉寶莉 2022 年營收 36.09 億元 — [界面新聞](https://www.jiemian.com/article/10635618.html)。官網自述為「2024年…联合重组，成立了北新嘉宝莉」 — [集團介紹](https://www.carpoly.com/wap/about/introduce)
- 2025-03 業績承諾說明中，公司名稱已寫為「北新嘉宝莉涂料集团股份有限公司」 — [巨潮資訊 PDF（搜尋摘要）](https://static.cninfo.com.cn/finalpage/2025-03-27/1222913501.PDF)；與官網聯絡頁的法人名稱一致 — [聯絡我們](https://www.carpoly.com/wap/about/contact)
- 2026 年 CIFF Click2Connect 稱嘉寶莉為建築與木器塗料的國內領先品牌，並列入全球塗料 50 強 — [CIFF Click2Connect](https://click2connect.ciff-gz.com/blogs/69ec5ac7a1e2d46b1a12008e)；官網加盟頁則自稱「全球涂料35强」（兩者排名口徑與年份不同，未核對）。
- 員工數、廠區數在不同年份名錄中不一致（可能過時）— [Coatings World（搜尋摘要）](https://www.coatingsworld.com/top-company-profile/carpoly/?cyear=2015)
