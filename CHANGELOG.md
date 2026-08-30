# Changelog

## V3.9.6.2 — Security Hardening Edition

### Security

- 修復專案 ZIP 還原中的 Stored XSS / HTML attribute injection 風險。
- imageData / baseLogoData 改為嚴格圖片 Data URI 白名單。
- 禁止 SVG 圖片。
- 圖片 src 寫入前增加 attribute escaping 防護。
- 專案還原同步正規化 person / format / style ID 與字型資料。
- 新增 Content-Security-Policy。
- ZIP / XLSX 加入 20 MB 輸入限制。
- project.json / Excel XML 加入解壓後大小限制。
- 圖片加入 12 MB 限制。

### Data / Reliability

- localStorage 改用固定、不綁版本號的 key，保留舊版資料遷移。
- 保留真實 `data-wmm` / `data-hmm` 尺寸安全檢查。
- PDF 產生前會檢查文字安全區。
- 清除所有記錄後預設「紙本每頁 1 張 / A4」。

### Cleanup

- 移除已廢止的紙本摺疊預覽 / 製作檢查模式殘留 CSS。
