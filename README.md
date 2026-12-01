# 文化創意產業學系系網

純 HTML、CSS、JavaScript 的靜態網站，無需安裝套件或建置。包含系所介紹、響應式版面與可搜尋／篩選／查看詳情的歷屆學生作品榮譽牆。

## 本機預覽

直接用瀏覽器開啟 `index.html`，或在專案資料夾執行：

```bash
python -m http.server 8000
```

再瀏覽 `http://localhost:8000`。

## 更新作品

編輯 `index.html` 底部的 `works` 陣列。每筆作品包含 `title`、`year`、`category`、`authors`、`desc`、`image`、`keywords`。圖片可改成自己的圖床網址，或新增圖片資料夾後使用相對路徑。把範例校名、聯絡信箱與地址改為系上正式資料後即可公開。

## 部署到 GitHub 與 Render

1. 在 GitHub 建立一個空白 repository，將本資料夾 commit 並 push。
2. 在 Render 選 **New → Static Site**，連接剛建立的 GitHub repository。
3. Render 會讀取 `render.yaml`：靜態發布路徑為專案根目錄，無需 build command。確認設定後建立網站。
4. 後續 push 到連接的分支，Render 會自動重新部署。

也可以在 Render Blueprint 流程直接選擇 repository，套用 `render.yaml`。
