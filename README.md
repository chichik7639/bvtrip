# BV.trip

Blue Vista Dive 遠征行程網站（bvtrip.bluevistadive.com）。純 HTML，不需要建置。

- `/` 首頁，`/ogasawara`、`/yonaguni`、`/amami`、`/minamidaito` 各行程頁，素材放在各自的資料夾。
- 推到 `main` 會由 GitHub Actions 自動部署到 Cloudflare Pages 專案 `bvtrip`（需要 repo secret `CLOUDFLARE_API_TOKEN`）。
- Cloudflare Pages 單一檔案上限 25 MB，影片請先壓縮。
