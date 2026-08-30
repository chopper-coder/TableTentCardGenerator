# GitHub Pages 上傳與部署教學

本專案是純靜態網站，不需要 Node.js、Python、資料庫或後端伺服器。

建議 Repository 名稱：

```text
TableTentCardGenerator
```

## 方法 A：使用本專案附的 GitHub Actions（推薦）

### 1. 建立 Repository

1. 登入 GitHub。
2. 右上角按 `+` → `New repository`。
3. Repository name 輸入 `TableTentCardGenerator`。
4. 建議選 `Public`（GitHub Free 的 Pages 使用最直覺）。
5. 不要勾選自動建立 README，因為本完整包已經有 README。
6. 按 `Create repository`。

### 2. 解壓 GitHub 完整包

請先在 Windows 將 ZIP 解壓縮。

要上傳的是「解壓縮後資料夾裡面的檔案」，不是把 ZIP 本身丟進 Repository。

確認至少包含：

```text
index.html
vendor/jszip.min.js
桌牌名單_Excel匯入範例.xlsx
README.md
.github/workflows/deploy.yml
```

### 3. 上傳檔案

1. Repository 首頁按 `Add file` → `Upload files`。
2. 將解壓後的檔案 / 資料夾拖入上傳區。
3. 確認 `index.html` 位在 Repository 根目錄。
4. Commit message 可填：

```text
Initial release V3.9.6.2
```

5. 按 `Commit changes`。

### 4. 開啟 GitHub Pages

1. Repository → `Settings`。
2. 左側選 `Pages`。
3. 在 `Build and deployment` 找到 `Source`。
4. 選 `GitHub Actions`。

本專案的 `.github/workflows/deploy.yml` 會在 main 分支更新時自動執行部署。

### 5. 查看部署狀態

1. Repository → `Actions`。
2. 找 `Deploy GitHub Pages`。
3. 綠色勾勾代表部署完成。
4. 完成後，Settings → Pages 也會顯示網站網址。

網址通常會是：

```text
https://你的GitHub帳號.github.io/TableTentCardGenerator/
```

## 之後更新版本

未來只要把新版：

```text
index.html
vendor/jszip.min.js
桌牌名單_Excel匯入範例.xlsx
```

以及需要更新的 README / 文件重新上傳並 Commit，GitHub Actions 就會重新部署。

## 常見問題

### 網站顯示 404

依序確認：

1. `index.html` 是否真的在 Repository 根目錄。
2. Settings → Pages → Source 是否選 `GitHub Actions`。
3. Actions 是否有紅色失敗紀錄。
4. Repository 預設分支是否叫 `main`。

### GitHub Actions 沒有執行

確認 `.github/workflows/deploy.yml` 已經成功上傳，而且路徑完全正確。

### Excel 範例按鈕下載失敗

確認：

```text
桌牌名單_Excel匯入範例.xlsx
```

與 `index.html` 位在同一層。

### JSZip 載入失敗

確認：

```text
vendor/jszip.min.js
```

檔案存在，而且資料夾名稱仍是 `vendor`。

## 不需要上傳的東西

正常發布不需要另外上傳：

- 開發測試截圖
- 臨時 ZIP
- 本機 log
- Playwright 測試輸出

`.gitignore` 已協助排除常見的本機雜項。
