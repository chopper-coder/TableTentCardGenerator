# Security Policy

## 支援版本

目前主要維護版本：**V3.9.6.2 Security Hardening Edition**。

## 安全設計

本工具為純前端網站，主要資料處理在瀏覽器本機完成。

目前主要安全限制：

- 專案 ZIP / XLSX：最大 20 MB
- 單張圖片：最大 12 MB
- 圖片格式：PNG、JPEG、WebP、GIF
- SVG 圖片不接受
- 圖片 Data URI 採白名單驗證
- 專案 ZIP 還原會清理可能造成 HTML attribute / CSS 注入的欄位
- Content-Security-Policy 限制外部連線、object、worker 與未授權 inline script / event handler
- Excel XML 使用瀏覽器原生 DOMParser 解析

## 回報漏洞

如果發現安全問題，請提供：

1. 受影響版本
2. 問題重現步驟
3. 最小化 PoC
4. 實際結果與預期結果
5. 瀏覽器 / 作業系統版本

若漏洞包含可執行程式碼、個資外洩或其他高風險 PoC，請避免直接把完整攻擊內容公開貼在一般 Issue；可優先使用 GitHub Repository 的 Security / Private vulnerability reporting（若儲存庫已啟用）。

## 已知安全注意事項

- 姓名、職稱、單位與匯入圖片可能存在瀏覽器 localStorage。
- 共用電腦使用後應執行「清除所有記錄」。
- 不建議匯入來源不明的專案 ZIP。
