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
  style="width:100%;height:1400px;border:0;"
  loading="lazy"
  title="道騰 DT 國際 餐飲代訂系統">
</iframe>
```

### 關於高度

實測頁面高度（視窗寬 1280px）：

| 狀態 | 頁面高度 |
|---|---|
| 未勾選任何廠商 | 1290 px |
| 勾選全部 8 家廠商 | 9193 px |

落差達 7 倍，固定高度無法同時滿足兩端。上方採 `1400px`：初始畫面完整不留白，勾選廠商後於 iframe 內部捲動瀏覽菜單。

若要讓 iframe 隨內容自動長高（消除內部捲軸），需在本頁加入 `postMessage` 高度回報，並於 Strikingly 端加入對應的接收 script。

## 更新方式

修改 `catering-order.html` 後 commit + push 到 `main`，GitHub Pages 會自動重新部署（約 1 分鐘生效）。
