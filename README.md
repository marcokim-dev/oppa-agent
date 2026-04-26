# 📈 투자 AI 본부 — 設定指南

## 老公你好！以下係設定步驟：

---

## 🗂️ 檔案清單 (共 10 個檔案)
```
oppa_agent/
├── index.html              ← 主頁面（AI辦公室動畫）
├── report_news.html        ← 📡 全球新聞報告
├── report_technical.html   ← 📊 技術分析報告
├── report_portfolio.html   ← 💼 投資組合報告
├── report_risk.html        ← ⚠️ 風險評估報告
├── report_macro.html       ← 🏦 宏觀經濟報告
├── report_regulation.html  ← ⚖️ 監管政策報告
├── report_sentiment.html   ← 💬 市場情緒報告
├── report_summary.html     ← 📋 綜合報告
└── README.md               ← 呢個文件
```

---

## 🚀 設定步驟

### 第一步：開 GitHub 帳號
1. 去 https://github.com 開新帳號
2. 建議用戶名例如：`oppa-invest-ai` 或你自己名

### 第二步：開新 Repository
1. 登入後 click「New repository」
2. Repository name 填：`oppa-agent`
3. 選 **Public**（免費 GitHub Pages 需要 Public）
4. 不需要 tick 任何其他選項
5. Click「Create repository」

### 第三步：上傳所有檔案
1. 喺新 repo 頁面，click「uploading an existing file」
2. 將 `oppa_agent` 文件夾內**所有 10 個檔案**拖入上傳
3. Click「Commit changes」

### 第四步：開啟 GitHub Pages
1. 去 repo 的「Settings」→「Pages」
2. Source 選「Deploy from a branch」
3. Branch 選「main」，folder 選「/ (root)」
4. Click「Save」
5. 等 1-2 分鐘後，你的網址會係：
   `https://[你的用戶名].github.io/oppa-agent/`

---

## 💡 想要聊天 AI 功能？

喺 `index.html` 搵到呢行：
```
body:JSON.stringify({model:'claude-sonnet-4-20250514'...
```
需要 Anthropic API Key 先可以用 chat 功能。
報告頁面唔需要 API key 都有靜態內容顯示。

---

## 🎨 介面特色
- 🏙️ 深海軍藍主題（老婆個係深紫色）
- 👥 8 個韓文 AI 角色走來走去
- 📡 即時股票/加密貨幣報價 ticker
- 🔔 Toast 通知 + 音效
- 📊 8 個分析報告頁面
- 💬 聊天框可問 AI 問題
