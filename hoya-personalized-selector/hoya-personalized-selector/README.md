# HOYA 個人化鏡片參數選擇（Vercel 版）

僅使用檔案內的規則建立的 Next.js + Tailwind 單頁應用。

## 本機執行
```bash
npm i
npm run dev
# open http://localhost:3000
```

## 一鍵部署到 Vercel
1. 將此專案上傳到你的 GitHub（例如 `Brian-web-hoya/hoya-personalized-selector`）。
2. 到 https://vercel.com 新建 Project，選取該 GitHub Repo。
3. Framework 選 Next.js（預設即可），點 Deploy。
4. 完成後即可取得專屬網域（.vercel.app），或綁定自訂網域。

> 已包含：`use client`（避免水合錯誤）、Tailwind 設定、基礎 ESLint 與 TypeScript 設定。

## 規則說明（來自檔案）
- 水平（遠方視覺需求％）：15,20,25,30,35,40,45,50,55,60
- 垂直（近方視覺需求％）：25,30,35,40,45
- 對照表代碼：近→百位（25%→1xx、30%→2xx、35%→3xx、40%→4xx、45%→5xx）；遠→末兩位（15%→x01、20%→x02、…、60%→x10）
- 中距離視覺需求：100% - 遠 - 近
- 備註：中距離百分比越高，周邊晃動感越低
- 快速帶入（戴過的品牌）：ZEISS → 407；Essilor → 408；HOYA → 303

## 測試（最小）
打開瀏覽器 DevTools 可見 `console.assert` 測試；若有失敗將顯示警告。

