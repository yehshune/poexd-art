# poexd-art

PoeXD-Extension 的 PoB 購物清單用的《流亡黯道 2》物品圖片（webp），以 GitHub Pages 發布。

- 網址：`https://yehshune.github.io/poexd-art/poe2/<路徑>.webp`，`<路徑>` 對應 poexd-data
  `item-art.json` 的圖片路徑（遊戲內 `Art/2DItems/` 之後、去掉副檔名）。
- 圖片由 [poexd-data](https://github.com/yehshune/poexd-data) 自遊戲檔轉出：
  `pnpm build:art ../poexd-art/poe2`。`poe2/manifest.json` 記錄每張圖來源的
  sha256，重跑時只轉換新增或變更的圖片，並刪掉不再使用的圖。
- 藥劑圖是遊戲原本的三格 sprite（外殼、玻璃背面、液體），由擴充端疊成一張。
- 只放 PoE2：PoE1 的圖片官方 CDN 有固定網址，擴充直接使用官方網址。

## 版權聲明 / Disclaimer

本 repo 中的所有圖片均為 Grinding Gear Games 的財產，著作權屬於 Grinding Gear Games。本專案為非官方的
粉絲專案，與 Grinding Gear Games 無關，也未受其認可或贊助。圖片僅供 PoeXD-Extension 顯示物品之用，
不另行授權。如權利人要求，將立即移除。

All images in this repository are the property of Grinding Gear Games. This is an unofficial
fan project; it is not affiliated with, endorsed or sponsored by Grinding Gear Games. The images are
used only to display items in PoeXD-Extension and are not licensed for any other use. They will be
removed promptly upon request from the rights holder.
