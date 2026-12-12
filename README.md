# 個案服務開案計劃表（網頁填寫版）

居家服務個案開案計劃表的網頁版，手機與電腦皆可填寫。純前端、單一 `index.html`，無需安裝或後端。

## 功能
- 完整對應原 Word 表單欄位，含「問題需求」與「個別化照顧服務計畫」範例參考
- 手機／電腦響應式排版，支援深色模式
- 填寫內容自動暫存於本機瀏覽器（localStorage）
- 輸出到 Notion：複製貼上（Markdown）或下載 CSV 後匯入資料庫

## 部署到 GitHub Pages
1. 在 GitHub 建立新 repository（建議設為 **Private**，若方案支援私有 Pages；否則請勿放入真實個案資料）
2. 上傳 `index.html` 與 `README.md`
3. Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main`、資料夾 `/ (root)`，儲存
4. 約 1 分鐘後網址為 `https://<帳號>.github.io/<repo名稱>/`

## 個資提醒
本頁不會上傳任何填寫內容，資料只存在使用者裝置與使用者自己貼上或匯入的 Notion。請勿把含真實個案資料的檔案提交到 GitHub。
