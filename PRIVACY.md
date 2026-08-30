# 隱私與本機資料說明

桌上立牌產生器主要在瀏覽器本機執行。

## 可能保存在瀏覽器中的資料

依使用情況可能包含：

- 姓名
- 職稱
- 單位
- 版面設定
- 圖片 / Logo 的 Data URI
- 常用版面
- 復原點與版本歷史

這些資料可能寫入瀏覽器 localStorage，以提供自動儲存與復原功能。

## 網路連線

目前版本的 Content-Security-Policy 設定 `connect-src 'none'`，工具本身不透過 fetch / XHR 將桌牌資料送往外部網站。

## 共用電腦

如果在共用或公共電腦使用：

1. 完成工作後匯出需要的 PDF / PNG / 專案 ZIP。
2. 執行「清除所有記錄」。
3. 必要時再清除瀏覽器網站資料。

## GitHub Pages

GitHub Pages 負責提供網站靜態檔案。瀏覽器端所建立的桌牌資料與圖片不會因為網站部署在 GitHub Pages 就自動上傳到 GitHub repository。
