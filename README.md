# sam-the-best

道騰 DT 國際 — 餐飲代訂系統（獨立網頁版）

## 用途

此頁面為**獨立靜態網頁**，透過 GitHub Pages 託管，供 Strikingly 官網以 `iframe` 方式嵌入。

> 先前直接把 HTML + JavaScript 貼進 Strikingly 的「自訂 HTML / Custom Code」，會被平台當成純文字渲染，導致首頁出現整段原始碼。這是 Strikingly 的平台限制，不是程式錯誤。改用 iframe 嵌入可完全隔離執行環境。

## 檔案

- `catering-order.html` — 完整訂購系統（單一檔案，含 HTML / CSS / JavaScript，PDF 匯出使用 html2pdf.js CDN）

## 公開網址

```
https://armand7951.github.io/sam-the-best/catering-order.html
```

## Strikingly 嵌入方式

在 Strikingly 頁面新增一個 **HTML 區塊**，貼入下列程式碼（只有這一段，不要貼整份系統原始碼）：

```html
<iframe
  src="https://armand7951.github.io/sam-the-best/catering-order.html"
  style="width:100%;height:2400px;border:0;"
  loading="lazy"
  title="道騰 DT 國際 餐飲代訂系統">
</iframe>
```

`height` 依實際內容長度調整；行動裝置若出現內部捲軸，可再加大。

## 更新方式

修改 `catering-order.html` 後 commit + push 到 `main`，GitHub Pages 會自動重新部署（約 1 分鐘生效）。
