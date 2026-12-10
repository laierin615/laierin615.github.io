# Erin Lai

個人入口網站。單一檔案 `index.html`，放在 GitHub Pages 上，每次開啟時向 GitHub 查詢 `laierin615` 的公開 repo，凡是開了 Pages 的都會自動列出。

## 新網站怎麼自動加入

1. 照平常方式建立 repo 並開啟 GitHub Pages。
2. 在 repo 的 **About → Description** 寫一句說明（會變成卡片文字；`｜` 或 `：` 前面那段會變成標題）。
3. 在 **About → Topics** 加一個分類標籤：

| Topic | 分類 |
|---|---|
| `talk` | 演講分享 |
| `teaching` | 教學 |
| `project` | 工作專案 |
| `study` | 自學筆記 |

沒加 topic 時，會依說明文字裡的關鍵字猜分類（簡報／研習 → 演講分享，教檢／複習 → 自學筆記，工具／計畫 → 工作專案，其他 → 教學）。

瀏覽器會快取 30 分鐘，新網站最慢半小時後出現。

## 預覽圖

每張卡片上方會自動顯示網站截圖，來源是 WordPress 的免費截圖服務 mshots。新網站第一次被看到時，截圖要幾秒到幾十秒才會產生，這段時間先顯示依網站名稱產生的點陣波形封面。

想換成自己挑的圖：把圖片放進該網站的 repo（例如 `preview.png`），再在 `index.html` 的 `OVERRIDES` 加上
`image: 'https://laierin615.github.io/<repo>/preview.png'`。

## 需要手動改 `index.html` 的情況

都在 `<script>` 最上方的「設定區」：

- `OVERRIDES`：替某個 repo 指定標題、說明、分類、類型籤。
- `HIDDEN_REPOS`：不想顯示的 repo（測試頁、舊版本）。
- `EXTRA_SITES`：不在 GitHub 上的網站（Google Sites、已公開的 Claude 頁面）。
- `SNAPSHOT`：GitHub 連不上時顯示的內建清單。

## 限制

- 只會列出公開 repo；私人 repo 的 Pages 不會出現。
- GitHub 未登入查詢每小時每個 IP 60 次，超過時會暫時顯示內建清單。
- 頁尾的「私人區」連到 Claude 內的私人頁，只有 Erin 的帳號打得開。
