# Jung-Chi Chang 張鎔麒

Personal academic website: https://jungchichang.github.io/

## 如何更新

在 GitHub 上點開檔案，按右上角的鉛筆圖示，修改後按 Commit changes。約一分鐘後網站會更新。

| 內容 | 英文 | 中文 |
| --- | --- | --- |
| 首頁 | `index.html` | `zh.html` |
| 論文 | `publications.html` | `zh-publications.html` |
| 履歷 | `cv.html` | `zh-cv.html` |
| 臨床專區 | `clinical.html` | `zh-clinical.html` |

- 照片：用同檔名 `portrait.jpg` 上傳即可替換。
- 底色：每個 `.html` 第二行的 `data-pal="navy"` 可改成 `sky`、`white`、`sage` 或 `lilac`。
- `h-*.json` 是衛教單張的頁面圖檔。

新增論文：在兩個論文頁找到年份，複製一個 `<li>…</li>`，改標題、作者、期刊與連結。
`data-t` 決定篩選分類，可用 `first`、`autism`、`adhd`、`brain`、`gut`、`trial`，以空格分隔。
論文總數、第一作者篇數與 PubMed 篇數也要一起改。
