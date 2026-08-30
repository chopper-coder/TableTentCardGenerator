# 桌上立牌產生器

**V3.9.6.2｜Security Hardening Edition**

純前端、可直接放在 GitHub Pages 使用的桌上立牌產生工具。主要資料處理在瀏覽器本機完成，不需要後端伺服器。

## 主要功能

- 三角紙本桌牌與壓克力插卡模式
- 紙本每頁 1 張 / 2 張 A4 排版
- 姓名、職稱、單位拖曳調整
- 自訂字型、字級、粗細與文字顏色
- 圖片 / Logo / 背景圖匯入
- 底圖亮度、模糊、透明度、暗化遮罩與焦點調整
- Excel 嚴格範本匯入與匯入前預覽
- 重複姓名提示
- PDF 完整預覽、裁切預覽與直接產生 PDF
- 單張 PNG 匯出
- 大量名單效能模式
- 專案 ZIP 備份 / 還原
- 自動復原點與版本歷史
- 文字安全區檢查與 PDF 輸出前警示
- 清除所有記錄後預設為「紙本每頁 1 張 / A4」

## 安全性

V3.9.6.2 針對專案 ZIP 還原與圖片來源做了安全強化：

- 修正專案 ZIP 還原造成的儲存型 XSS / HTML 屬性注入風險
- 圖片來源只接受 PNG / JPEG / WebP / GIF 的 base64 data URI
- 不接受 SVG 圖片
- ZIP / XLSX 最大 20 MB
- 單張圖片最大 12 MB
- `project.json` 與 Excel XML 有解壓後大小限制
- Content-Security-Policy 禁止外部連線與未授權 inline event handler
- 本機資料使用固定 localStorage key，並保留舊版遷移能力

詳細修正與測試紀錄：

- `docs/SECURITY_FIX_REPORT.txt`
- `docs/SECURITY_REGRESSION_RESULTS.json`

## GitHub Pages 部署

本儲存庫已附：

```text
.github/workflows/deploy.yml
```

上傳到 GitHub 後，請到：

**Settings → Pages → Build and deployment → Source → GitHub Actions**

之後只要 push / 上傳到 `main` 分支，GitHub Actions 就會自動部署網站。

完整操作請看：`docs/GITHUB_PAGES_DEPLOY_GUIDE.md`

## 專案結構

```text
index.html
vendor/
  jszip.min.js
桌牌名單_Excel匯入範例.xlsx
.github/
  workflows/
    deploy.yml
README.md
SECURITY.md
PRIVACY.md
CHANGELOG.md
docs/
```

## 使用提醒

- 資料會保存在目前瀏覽器的 localStorage。
- 在共用電腦上使用後，建議執行「清除所有記錄」。
- 不要匯入來源不明的 ZIP / Excel 檔案。
- 本版本雖已加入多層安全檢查，仍建議只使用自己或可信來源建立的專案備份。

## 授權

目前此 GitHub 完整包**沒有自動加入開源授權條款**。公開儲存庫不等於允許他人自由修改、散布或商業使用。

如果之後希望開源，可以再加入 MIT、Apache-2.0 等授權文件。
