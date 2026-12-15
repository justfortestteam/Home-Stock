# 屋企存貨

記錄屋企買咗乜、幾錢、幾時過期。App 會用買入紀錄估計幾時用完，自動整理要買清單同快過期清單，亦可以匯出 Excel。

資料存喺 Firebase Firestore，用 Google 帳戶登入。每個人只睇到自己嘅資料，除非主動分享。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | App 本身 |
| `firebase-config.js` | 你個 Firebase 項目嘅設定（要自己填） |
| `firestore.rules` | 資料庫保安規則（貼入 Firebase Console） |

## 設定步驟

1. **開 Firebase 項目**：去 https://console.firebase.google.com ，撳「新增項目」，名就叫 `home-stock`。Google Analytics 可以唔開。
2. **開資料庫**：去 Build > Firestore Database > 建立資料庫。地區揀 `asia-east2`（香港），模式揀「正式版」。
3. **貼保安規則**：喺 Firestore 嘅「規則」分頁，將 `firestore.rules` 全部內容貼入去，再撳「發布」。
4. **開 Google 登入**：去 Build > Authentication > 開始使用 > Sign-in method，將 Google 設為啟用。
5. **攞設定**：去項目設定（齒輪）> 一般 > 你的應用程式，撳 `</>` 新增網頁應用程式。複製 `firebaseConfig` 嘅內容，貼入 `firebase-config.js`。
6. **上載去 GitHub**：開一個新 repo（例如 `home-stock`），上載以上 4 個檔案。
7. **開 GitHub Pages**：去 repo 嘅 Settings > Pages，Source 揀 `Deploy from a branch`，branch 揀 `main`、`/ (root)`，然後撳 Save。等一兩分鐘，個網址會係 `https://你的帳戶.github.io/home-stock/`。
8. **授權網域**：返去 Firebase > Authentication > 設定 > 授權網域，加入 `你的帳戶.github.io`。冇做呢步，登入會失敗。

## 分享畀朋友睇

1. 喺 App 最底「分享畀朋友睇」輸入朋友嘅 Google 電郵，揀「只可以睇」或者「可以改」，再撳「加入」。
2. 朋友用嗰個電郵登入同一條網址，頂部會多咗一個選單，揀「（你個名）嘅紀錄」就睇到。
3. 想轉權限，撳朋友電郵旁邊嘅權限掣；想停止分享，撳「移除」。
4. 「可以改」嘅朋友可以新增、修改同刪除你嘅紀錄，而且冇復原功能，只畀信得過嘅人。

## 備註

- `firebase-config.js` 入面嘅 apiKey 公開放喺 GitHub 冇問題，因為保護資料嘅係保安規則（第 3 步），唔係呢條 key。
- 免費 Spark 計劃每日有 50,000 次讀取、20,000 次寫入，個人用遠遠用唔晒。
- 呢個版本冇每週推送提醒。
