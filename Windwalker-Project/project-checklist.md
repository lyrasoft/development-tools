## 測試站狀態

- [ ] 測試站已建立 (尚可刷新資料)，網址：
- [ ] 測試站 DB Freeze (不可再修改 migration，只能新增)
- [ ] 測試站開始上架正式資料 （不可再刷 mig:reset）
- [ ] 正式主機已架設
- [ ] 正式站已上線，網址：
- [ ] PM 已依照下方上線前檢核表完成檢核
- [ ] 工程師已依照下方上線前檢核表完成檢核

## 上線前檢核表

完整說明請見 [[SOP-0028] 網站上線前檢核工作](https://lyrasoft.atlassian.net/wiki/spaces/PMKnowledge/pages/1755152679/SOP-0028+PM)

### 網站功能層面

- [ ] 手機與平板上顯示正常。
- [ ] 測試**所有** **CTA 按鈕**，確保每個連結都能正常運作。
- [ ] 網站要強制使用 `https://`，避免用戶存取 `http://` 的版本。
- [ ] 如果有 Email 註冊表單，一定要測試收件是否正常，並確保信件不被當成垃圾郵件。
- [ ] 表單需要有 [Captcha 功能](https://lyrasoft.atlassian.net/wiki/spaces/PMKnowledge/pages/1755152679/SOP-0028+PM#%E8%A1%A8%E5%96%AE%E9%A9%97%E8%AD%89%E5%8A%9F%E8%83%BD)避免垃訊息。
- [ ] 開 `dev.php` 測試，確認工程師有把公司 IP 加入可以正常打開。
- [ ] Favicon 正確換成客戶公司 icon
- [ ] 確認有製作404頁面
- [ ] 正式站安排並完成 金流 / Email / 簡訊 / 各類外部 API 正式環境測試

### SEO 層面

- [ ] 將網頁[登錄到 Google Search Console](https://lyrasoft.atlassian.net/wiki/spaces/PMKnowledge/pages/754057217)，確保 Google 收錄 (或是請客戶把我們的帳號加進去管理)
- [ ] 使用 SEO 外掛檢查頁面，[見文件](https://lyrasoft.atlassian.net/wiki/spaces/PMKnowledge/pages/1755152679/SOP-0028+PM#SEO) 
- [ ] 網站首頁的標題都要正常顯示，內頁也有正確更換頁面標題，並附加網站名稱。
- [ ] 網站首頁標題有正確出現公司或品牌名稱
- [ ] 網站首頁與內頁的 Metadata 要確定都有正常放置或抓取內容。
- [ ] Facebook OG Image 有正常設定，分享時可以看見圖片。可用 [此工具檢查](https://developers.facebook.com/tools/debug/) 
- [ ] 網站有正確放置 GA 或 GTM (須詢問客戶是否有提供)
- [ ] 檢查頁面上幾個大圖片，是否超過 1MB 以上，要請工程師壓縮。可以用 [PageSpeed 工具](https://pagespeed.web.dev/) 檢查 (分數請無視)，或是這頁介紹的 [SEO 外掛](https://lyrasoft.atlassian.net/wiki/spaces/PMKnowledge/pages/1755152679/SOP-0028+PM#%E5%9C%96%E7%89%87%E6%AA%A2%E6%9F%A5)也可以檢查。

### 資料與上架層面

- [ ] 後台管理員帳號要改掉預設密碼，並登錄 1password: [文件說明](https://lyrasoft.atlassian.net/wiki/spaces/knowledge/pages/1745256461/1password) 
- [ ] 檢查後台上傳的圖片，必須是客戶的空間，不要出現 `lyratest` 之類的我們的測試圖片空間
- [ ] 確保客戶沒有在測試機上架正式資料

### 行銷與結案層面

- [ ] 是否有舊網站截圖？如果來得及，將舊網站的重要介面做整頁截圖，讓行銷人員有素材可用
- [ ] 確認網站 Footer 正確放上夏木樂連結，必須開新視窗（目前預設都會放，除非有跟客戶談好要撤掉），放置方式與文字內容請見： [文件說明](https://lyrasoft.atlassian.net/wiki/spaces/PMKnowledge/pages/1755152679/SOP-0028+PM#%E9%A0%81%E5%B0%BE%E9%80%A3%E7%B5%90%E6%94%BE%E7%BD%AE%E6%96%B9%E5%BC%8F) 

## 工程師額外檢查表

完整檢查表見 [[SOP] 正式網站上線前步驟注意事項 (工程師用)](https://lyrasoft.atlassian.net/wiki/spaces/SRE/pages/1662484503/SOP)

- [ ] `.env` 的 allow ips 填寫公司 IP
- [ ] 確認 CRON 與 Queue 是否有正確設定
- [ ] 已建立網站自動備份（Linode & [Portal](https://lyrasoft.atlassian.net/wiki/spaces/SRE/pages/629964827/Portal+php)）
- [ ] 確認客戶是否有買儲存空間，網站的上傳設定是否有改用正式站的 S3 設定
- [ ] 如果客戶有採購主機或維運，確認是否正確串接好 SendGrid
- [ ] 填寫主機登入資訊到 1password
- [ ] 社群登入 / 金流 等各類外部 API，全部啟用並切換到正式模式，並回填認證資訊

-----

> [!important]
> 通知主管 (Simon / Yinmin / Bebe) 補充這個專案必要的檢查項目
