# 品牌網站編輯指南(阿公的紅糟)

網站網址:`bessbear.com/brand/`(3D 產線模擬在 `bessbear.com/factory/`)

## 最常做的事:改文字
所有文字都在 **`src/data/brand.json`**。
1. 在 GitHub 打開這個檔案,按右上角鉛筆圖示(Edit)。
2. 只改引號 `" "` 裡面的字。逗號、引號、括號都不要刪。
3. 按「Commit changes」。Cloudflare 會自動重新部署,幾分鐘後網站就更新了。

| 想改的地方 | 在 brand.json 找 |
|---|---|
| 品牌名稱 | `brandName` |
| 首頁大標題 | `hero.title`(`\n` 代表換行) |
| 品牌故事 | `story.paragraphs`(一個引號一段) |
| 產品名稱、說明、價格 | `products.items` |
| 常見問題 | `faq.items` |
| 聯絡信箱、Instagram | `contact.email`、`contact.instagram`(空白就不顯示按鈕) |

**新增一個產品**:在 `products.items` 裡複製一整組 `{ ... }`,貼在後面,兩組之間要有逗號。

## 換照片
1. 把照片放進 `public/brand/`,例如 `hongzao.jpg`(建議 4:3、寬 1200 像素以上)。
2. 到 `brand.json` 把 `"/brand/hongzao.svg"` 改成 `"/brand/hongzao.jpg"`。
3. 記得一起改 `imageAlt`,用一句話描述照片內容(給視障者和搜尋引擎)。

## 換顏色或字體
打開 **`src/styles/brand.css`**,最上面 `:root` 裡的變數都有中文註解,例如:
- `--red`:主色(首頁大色塊、按鈕)
- `--gold`:點綴色
- `--paper`:淺底色

改一個值,整個網站會一起變。

## 調整區塊順序或隱藏區塊
打開 **`src/pages/brand/index.astro`**,最下面那幾行 `<Hero />`、`<Story />`……就是頁面由上到下的順序。上下移動即可;想隱藏就把那一行刪掉。

## 檔案地圖
```
src/data/brand.json          所有文字內容 ← 最常改
src/styles/brand.css         顏色、字體、版面
src/pages/brand/index.astro  區塊順序
src/layouts/BrandLayout.astro  網頁外框(標題、導覽列、頁尾)
src/components/brand/*.astro 每個區塊的 HTML 結構(一般不用改)
public/brand/                圖片
public/factory/index.html    3D 產線模擬(單一檔案)
```

## 在自己電腦預覽(進階)
需要先安裝 Node.js 22 以上:
```bash
npm install
npm run dev      # 打開 http://localhost:4321/brand/
npm run build    # 上線前確認可以成功建置
```

## 版本控制
每次修改都是一個 Git commit,可以在 GitHub 的「Commits」看到歷史,也可以回到任何舊版本。建議改動較大時開新分支、用 Pull Request 合併。
