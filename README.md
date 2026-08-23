# Sam

道騰 DT 國際 — 官網嵌入用獨立網頁

## 用途

此 repo 的頁面皆為**獨立靜態網頁**，透過 GitHub Pages 託管，供 Strikingly 官網以 `iframe` 方式嵌入。

> 先前直接把 HTML + JavaScript 貼進 Strikingly 的「自訂 HTML / Custom Code」，會被平台當成純文字渲染，導致首頁出現整段原始碼。這是 Strikingly 的平台限制，不是程式錯誤。改用 iframe 嵌入可完全隔離執行環境。

## 頁面清單

| 檔案 | 說明 | 網址 |
|---|---|---|
| `index.html` | 工具總覽首頁 | https://daoteng-international.github.io/Sam/ |
| `catering-order.html` | 餐飲代訂系統（含 PDF 匯出，使用 html2pdf.js CDN） | https://daoteng-international.github.io/Sam/catering-order.html |
| `vip-venue-calc.html` | DT Space VIP 活動場地試算預約（零外部相依） | https://daoteng-international.github.io/Sam/vip-venue-calc.html |
| `virtual-office-pricing.html` | DT Space 虛擬辦公室方案價格（零外部相依） | https://daoteng-international.github.io/Sam/virtual-office-pricing.html |

## Strikingly 嵌入方式

在 Strikingly 頁面新增一個 **HTML 區塊**，只貼入對應的 `<iframe>` 標籤（不要貼整份系統原始碼）。

### 餐飲代訂系統

```html
<iframe
  src="https://daoteng-international.github.io/Sam/catering-order.html"
  style="width:100%;height:1400px;border:0;"
  loading="lazy"
  title="道騰 DT 國際 餐飲代訂系統">
</iframe>
```

### VIP 場地試算預約

```html
<iframe
  src="https://daoteng-international.github.io/Sam/vip-venue-calc.html"
  style="width:100%;height:1500px;border:0;"
  loading="lazy"
  allow="clipboard-write"
  title="DT Space VIP 活動場地試算預約">
</iframe>
```

> `allow="clipboard-write"` 為必要屬性。頁面的「複製完整訊息並聯絡秘書」按鈕使用 `navigator.clipboard.writeText()`，而 Permissions Policy 對 `clipboard-write` 的預設允許範圍是 `self`；跨網域 iframe 若未經此屬性授權會被拒絕，按鈕會跳出「複製失敗，請手動全選文字複製」。

### 虛擬辦公室方案價格

```html
<iframe
  src="https://daoteng-international.github.io/Sam/virtual-office-pricing.html"
  style="width:100%;height:1000px;border:0;"
  loading="lazy"
  title="DT Space 虛擬辦公室方案價格">
</iframe>
```

此頁高度**不隨使用者操作改變**（切換 1／2／3 年繳只換數字，版面高度固定），但手機版三張方案卡改為直向堆疊，高度會來到 1982 px。若要讓手機也不出現內部捲軸，改貼下列版本：

```html
<style>
  #dt-vo-frame { width:100%; height:2050px; border:0; }
  @media (min-width: 768px) { #dt-vo-frame { height:1000px; } }
</style>
<iframe
  id="dt-vo-frame"
  src="https://daoteng-international.github.io/Sam/virtual-office-pricing.html"
  loading="lazy"
  title="DT Space 虛擬辦公室方案價格">
</iframe>
```

## 關於 iframe 高度

實測頁面高度：

| 頁面 | 狀態 | 桌機 (1280px) | 手機 (390px) |
|---|---|---|---|
| `catering-order.html` | 未勾選任何廠商 | 1379 px | 2195 px |
| `catering-order.html` | 勾選全部 8 家廠商 | 9568 px | 10714 px |
| `vip-venue-calc.html` | 初始畫面 | 1391 px | 1845 px |
| `vip-venue-calc.html` | 解鎖 VIP 區塊 | 2367 px | 2963 px |
| `vip-venue-calc.html` | 全部展開＋試算結果 | 3279 px | 4193 px |
| `virtual-office-pricing.html` | 固定（切換期距不改變高度） | 959 px | 1982 px |

內容高度隨使用者操作大幅變動的頁面，固定高度無法同時滿足所有狀態。上方建議值以「初始畫面不留白」為準，展開後於 iframe 內部捲動。

若要讓 iframe 隨內容自動長高（消除內部捲軸），需在頁面加入 `postMessage` 高度回報，並於 Strikingly 端加入對應的接收 script。

## 更新方式

修改檔案後 commit + push 到 `main`，GitHub Pages 會自動重新部署（約 1 分鐘生效）。

推送後若瀏覽器仍顯示舊版，是本地快取；用 `?v=時間戳` 參數或強制重新整理即可確認。

## 版本紀錄

- `catering-order.html` 於 2026-08-23 更新至 **Aug2026 版**：新增廠商 A／B／C 休息日檢查（A 週六休息、B 與 C 週六日不配送），廠商 A、D 菜單品項增加，明細表空白列問題已由原始碼端以 `data-vendor-id` 判斷修正。網址未變，Strikingly 端不需調整。

## 歷史

本 repo 內容原先託管於 `armand7951/sam-the-best`，已於 2026-08-17 完整移轉至本組織 repo（含 commit 歷史）。舊網址仍可存取，正式對外請一律使用上方 `daoteng-international.github.io/Sam/` 網址。
