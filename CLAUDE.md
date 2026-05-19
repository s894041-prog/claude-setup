# 🛠️ 志益小工具開發懶人包範本

> 版本：v2.0（已配置全局 Claude Code 環境）
> 更新日期：2026-05-19
> 作者：蔡志益（配合 Claude Code 使用）
> 📌 **使用方式**：
> - 方式 1（推薦）：在 Claude Code 開發完成後，說「幫我推到 GitHub」Claude 會自動知道你的設定
> - 方式 2：如需詳細操作，參考下方 7 個步驟

---

## 🎉 全局配置已完成！

> ✅ **已在 `~/.claude/` 下設置全局配置**
> - **CLAUDE.md**：個人資料和工作流（自動讀取）
> - **workflows/github-push.md**：標準推送流程
>
> **從現在開始，你只需說：**
> - 「幫我推到 GitHub」→ Claude 自動執行推送
> - 「加到 Notion」→ Claude 自動更新課程資料庫
>
> **不需要重複說明個人資料！**

---

## 這個懶人包會幫你做什麼？

幫你快速建立一個新的小工具，包括：

- 建立本地端專案資料夾
- 寫好程式碼
- 測試功能是否正常
- 推到 GitHub（已自動化）
- 上線到 GitHub Pages（如果是網頁工具）

---

## 先備條件

確認以下都已完成：

- Claude Code 已安裝（`claude --version` 可以跑）
- GitHub 已連接（`gh auth status` 顯示已登入）
- Git 已設定（`git config --global user.name` 有顯示名字）

---

## 我的基本資料（已存放在 ~/.claude/CLAUDE.md）

- **GitHub 帳號**：s894041-prog
- **GitHub 網址**：https://github.com/s894041-prog
- **工具存放位置**：~/Desktop/志益小工具/
- **程式碼語言偏好**：JavaScript 或 TypeScript
- **說明語言**：繁體中文
- **程式碼規則**：
  - 所有註解用繁體中文
  - 變數名稱用英文
  - 敏感資訊用 .env 處理
  - 輸出文件用 Markdown 格式

---

## 新工作流（使用全局配置）

### 步驟 1：開發工具

在 Claude Code 中正常開發你的工具（步驟與下方傳統工作流相同）

### 步驟 2：完成後說「推到 GitHub」

```
你：「幫我推到 GitHub」

Claude 自動執行：
✅ 初始化 git init
✅ 添加檔案 git add .
✅ 提交 git commit -m "初版：[工具說明]"
✅ 創建並推送 gh repo create --public --source=. --push
✅ 提醒更新 Notion
```

### 步驟 3：可選 - 上線 GitHub Pages

```
你：「幫我上線到 GitHub Pages」

Claude 自動執行並告訴你網址：
https://s894041-prog.github.io/[工具名稱]/
```

### 步驟 4：更新 Notion 課程資料庫

```
你：「幫我加到 Notion」

Claude 自動：
✅ 打開課程資料庫
✅ 新增項目
✅ 填入 GitHub 連結和展示連結
```

---

## 傳統工作流（7 步驟詳細版）

如果需要手動控制，參考以下 7 個步驟：

### 步驟一：環境檢查

> 請 Claude 在開始前先確認以下項目，有問題先告訴我再繼續。

1. 確認 Node.js 已安裝：`node --version`
2. 確認 Git 已安裝：`git --version`
3. 確認 GitHub CLI 已登入：`gh auth status`
4. 確認網路連線正常

全部通過後告訴我：「✅ 環境檢查完成，開始建立工具！」

### 步驟二：建立專案

1. 在 `~/Desktop/志益小工具/` 資料夾下建立新資料夾
2. 資料夾名稱：**[工具名稱-英文]**（例如：grade-report、order-form）
3. 進入資料夾
4. 初始化專案（`npm init -y` 或直接建立 HTML）
5. 建立 `README.md`，用繁體中文說明這個工具是做什麼的

### 步驟三：開發工具

> 根據工具類型選擇以下其中一種：

**類型 A：網頁工具（HTML/CSS/JavaScript）**

- 建立 `index.html`
- 所有功能在單一 HTML 檔案完成
- 介面要簡單，老師能直接用
- 測試方式：在瀏覽器打開 `index.html` 確認功能正常

**類型 B：Python 腳本（資料處理）**

- 建立 `main.py`
- 輸入：Excel 或 CSV 檔案
- 輸出：整理好的報表或 PDF
- 測試方式：用測試資料跑一次確認結果正確

**類型 C：TypeScript 工具**

- 建立 `src/index.ts`
- 編譯後執行
- 測試方式：`npm test` 或直接執行確認

### 步驟四：測試

> 🖐️ **需要手動操作**：Claude 會告訴你怎麼測試，你執行後告訴它結果。

1. Claude 提供測試步驟
2. 我執行測試
3. 如果有問題，告訴 Claude 錯誤訊息，它幫我修復
4. 確認功能正常後繼續

### 步驟五：推到 GitHub（已自動化）

```bash
git init
git add .
git commit -m "初版：[工具功能說明]"
gh repo create [工具名稱] --public --source=. --push
```

> 告訴我 GitHub 網址，讓我確認推上去了。

### 步驟六：上線（如果是網頁工具）

```bash
gh api repos/s894041-prog/[工具名稱]/pages -X POST -f build_type=workflow -f source.branch=main -f source.path=/
```

> 等 1-2 分鐘後告訴我 GitHub Pages 網址。
> 網址格式：`https://s894041-prog.github.io/[工具名稱]/`

### 步驟七：自動更新 Notion 研習課程資料庫

完成後，請 Claude 直接將以下資料寫入 Notion 的「🎓 退休研習課程資料庫」：
https://www.notion.so/f6b4301656814fbc866915546d2f6ab1

- 專案名稱
- 分類（🤖 n8n自動化 / 🏫 教學工具 / 🍽️ 生活工具 / 💊 健康管理）
- 程式語言（JavaScript / TypeScript / HTML / Python）
- GitHub 連結
- 線上展示連結
- 難度（⭐ 初級 / ⭐⭐ 中級 / ⭐⭐⭐ 進階）
- 適合對象
- 課程時數
- 是否完成：✅

不需要手動填寫，Claude 會透過 Notion MCP 直接寫入。

---

## 我的工具分類

| 類型 | 說明 | 例子 |
|------|------|------|
| 🤖 n8n自動化 | 連接外部服務自動觸發 | 公文機器人、天氣預報 |
| 🏫 教學工具 | 課堂直接使用 | 抽籤分組、成績單 |
| 🍽️ 生活工具 | 家庭生活使用 | 訂餐菜單、健康管理 |
| 📄 文件產出 | 一鍵產出固定格式文件 | 秩序冊、成績單 |

---

## 遇到問題怎麼辦

對 Claude Code 說：
「出現錯誤了，幫我看看哪裡有問題」

Claude 會：
1. 讀取錯誤訊息
2. 找出問題
3. 修復並重新測試

---

## 使用紀錄

| 日期 | 工具名稱 | GitHub 連結 | 狀態 |
|------|----------|-------------|------|
| 2026-04-21 | 班級抽籤分組 | https://github.com/s894041-prog/class-helper | ✅ 完成 |
| 2026-04-21 | 公文便簽自動化 | https://github.com/s894041-prog/document-bot | ✅ 完成 |
| 2026-04-21 | 家庭訂餐菜單 | https://github.com/s894041-prog/family-order | ✅ 完成 |
| 2026-04-21 | 健康飲食管理 | https://github.com/s894041-prog/health-helper | ✅ 完成 |
| 2026-04-21 | 餐點健康選擇 | https://github.com/s894041-prog/zhi-yi-health | ✅ 完成 |
| 2026-04-21 | 常用小工具集合 | https://github.com/s894041-prog/my-tools | ✅ 完成 |
