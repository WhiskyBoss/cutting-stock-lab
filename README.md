# 裁切下料欄生成實驗室 — Cutting Stock Lab

單一自包含 `index.html`（零外部相依），實作 Gilmore–Gomory 欄生成求解一維裁切下料問題。

## 功能

- 主問題 LP 鬆弛 `min Σxⱼ s.t. Ax ≥ d, x ≥ 0`，以對偶形式 `max dᵀπ s.t. Aᵀπ ≤ 1, π ≥ 0`
  用自寫單形法（tableau）求解；主問題解 x 由最終 tableau 的鬆弛變數係數讀出（強對偶）。
- 定價子問題為無界背包 `max Σπᵢaᵢ s.t. Σlᵢaᵢ ≤ L`，以動態規劃精確求解；
  reduced cost `1 − Σπᵢaᵢ < 0` 的圖樣加入主問題，迭代至證明 LP 最佳。
- 四種範例情境（經典造紙、鋼材、小例子、緊湊訂單）與需求倍率；單步定價或跑到最佳。
- 圖樣視覺化（每列一捲、廢料灰色）、對偶價格表、迭代紀錄、
  LP 下界／⌈LP⌉／進位整數方案／整數間隙／廢料率。
- `window.__app` 暴露核心函數供測試：`solveDualLP`、`solveMaster`、`priceKnapsack`、
  `createState`、`stepCG`、`runCG`、`integerSolution` 等。

## 免責聲明

非營利教育用途。訂單與規格均為範例資料（示意／教學模型）。
整數方案為 LP 解無條件進位的啟發式結果，未必為整數最佳解（真正最佳需分支定價）；
實際下料請以專業排程與現場條件為準。
