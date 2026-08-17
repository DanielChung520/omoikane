---
lastUpdate: 2026-08-17 10:20:00
author: Daniel Chung / Sisyphus
version: 1.0.0
---

> ⚠️ **絕對遵守**：所有破壞性操作（刪除、重建、覆寫、還原）一律參照 `.sisyphus/safety-rules.md` 的安全規範，**先輸出指令，經確認後由使用者手動執行**。AI 不得自行執行。
>
> ⚠️ **git 回滾鐵則**：`git reset`、`git revert`、`git checkout --`、`git restore`、`git rebase` 等任何可能遺失 commit 或工作進度的操作，**一律先輸出完整指令，經使用者確認後才可執行**。違反此原則等同違反安全規範。

# AGENTS.md — Omoikane 專案規範

> 本文件精神承襲自 AIBox-TH 專案（AGENTS.md v2.3.0），抽離跨專案通用的產品開發原則，並針對 Omoikane 的商業模式（AI Token 交易、模型蒸餾、微調、企業 Agent 服務）客製化。

## Project Overview

- **Name**: Omoikane（思兼神）
- **Brand Story**: 思兼神 —「思慮兼備」，在世界陷入黑暗時想出重現光明之策。對應 Omoikane 的使命：當企業 AI 導入陷入混亂時，提供整合、蒸餾、微調與 Agent 服務的解方。
- **Business Pillars**:
  1. **Token Trade** — AI Token 買賣／轉售平台
  2. **Distillation** — 模型蒸餾（大模型壓縮為小模型，性能不減）
  3. **Fine-tuning** — 針對企業特定場景微調模型
  4. **Agent Services** — 提供企業場景的 Agent 服務與模型
- **Tech Stack**: TBD（初始化階段，待定）
- **Naming**: 思兼（おもいかね, Omoikane）— 智慧之神

---

## 開發原則

### 0. 產品思維（Product Mindset）

這是**產品專案開發**，不是臨時方案。所有程式碼與設計必須符合產品標準：

- **標準化** — 遵循專案既有慣例與風格，不為求快走捷徑
- **正規化** — 架構設計要完整，不偷工減料
- **參數化** — 配置一律放資料庫或環境變數，嚴禁 hardcode
- **產品觀** — 開發環境的程式碼品質 = 上線標準，沒有「先求有再求好」

### 1. Product Development Principles

- **避免硬編碼**：所有配置性內容應存放於資料庫或環境變數（API keys、模型名稱、價格、Provider 端點等一律參數化）
- **適當解耦**：模組間保持低耦合，透過介面/接口通訊
- **標準化**：遵循現有程式碼風格與專案慣例
- **可維護性**：程式碼應具有可讀性與可擴展性

### 1.1 Token 交易邊界原則（憲法級規範）

Token 交易相關邏輯（訂單、價格、餘額、結算）與 AI 服務邏輯（蒸餾、微調、推論）必須分層隔離，嚴禁在交易邏輯中混入模型邏輯，反之亦然。

### 1.2 Agent 選擇規範（視覺/樣式工作）

所有 UI、樣式、CSS、前端視覺相關的工作，必須委託 `visual-engineering` agent 處理。

### 1.3 LLM Provider 解析標準

所有 LLM 呼叫（推論、蒸餾、微調）統一透過集中式 resolver 解析，嚴禁各服務自行實作。Provider 清單（OpenAI、Anthropic、Google、開源模型等）參數化存放，不硬編碼。

### 1.4 模型資產管理原則（憲法級規範）

- 蒸餾／微調產出的模型必須有統一的中繼資料（來源模型、蒸餾參數、資料集、版本、授權）
- 模型版本一律語意化版本管理（semver），禁止覆寫既有版本
- 模型清單集中管理，嚴禁 hardcode 模型路徑或名稱於程式碼

### 2. Code & File Header Standards

所有程式碼檔案必須包含表頭註解，格式如下：

```typescript
/**
 * @file        檔案說明概要
 * @description 詳細說明（可選）
 * @lastUpdate  YYYY-MM-DD HH:MM:SS
 * @author      更新者名稱
 * @version     1.0.0
 */
```

> 時間戳使用 `date "+%Y-%m-%d %H:%M:%S"` 取得

### 3. Duplicate Prevention Check

新增任何程式碼或檔案前，必須：
1. 查看 `README.md` 與 `AGENTS.md` 確認現有結構
2. 搜尋現有功能
3. 確認複用可能性

### 3.5 Module Size Guidelines

| 語言 | 單檔上限 | 建議上限 |
|------|---------|---------|
| Rust | 500 行 | 300 行 |
| TypeScript | 400 行 | 250 行 |
| Python | 400 行 | 250 行 |

### 1.6 Temporary Files Management

所有臨時檔案統一放置於 `.tmp/` 目錄，禁止散落在專案根目錄。

### 1.7 跨服務修改鐵則（憲法級規範）

> **歷史教訓**（承襲 AIBox-TH）：數次 session 因前端直接呼叫後端服務 port、擅自調整啟動腳本而導致系統數小時無法使用。

當修改涉及**服務間呼叫**時：

1. **禁止前端直接呼叫後端內部 port**。瀏覽器不得直連非公開端點，需經由 API Gateway 轉發。
2. **新增路由時，一律在 Gateway 層註冊**，不另開捷徑。
3. **修改影響整個開發/部署流程的設定檔前必須取得使用者授權**（如 proxy config、啟動腳本）。這類檔案不應由 AI 單方面決定。
4. **不要猜測 port/連線問題** — 先用 `curl` 測試 API 是否正常回應，不要不斷殺 process 或切換服務。這只會讓問題更複雜。

違反此原則的 PR 不予合併。

### 1.8 Skills 統一管理原則（憲法級規範）

所有可複用的業務邏輯技能（Skills）必須集中管理，並遵循登記與呼叫規範。此原則承襲自 AIBox-TH 的 BPA 架構精神，適用於 Omoikane 的企業 Agent 服務。

#### 1.8.1 Skills 目錄結構

```
skills/
├── skills.json               ← 技能登記與發現 registry（必要）
├── <skill_name>/             ← 每個技能一個子目錄
│   └── skill.py              ← 主要實作（必要，統一介面）
```

#### 1.8.2 登記規則（skills.json）

每個技能必須在 `skills.json` 中登記：

| 欄位 | 必填 | 說明 |
|------|:----:|------|
| `name` | ✅ | 技能唯一名稱（ snake_case ） |
| `description` | ✅ | 功能說明，供 LLM 工具發現使用 |
| `version` | ✅ | 語意版本號 |
| `source` | ✅ | 相對路徑 |
| `intent_hints` | ❌ | 意圖輔助判斷：`{triggers, keywords[], example_phrases[]}` |
| `input` | ✅ | 輸入參數規格 |
| `output` | ✅ | 輸出屬性規格 |
| `dependencies` | ❌ | 依賴的外部服務或模組 |

#### 1.8.3 呼叫介面規範

所有 skill 必須實作統一的非同步進入點：

```python
async def execute(params: dict) -> dict:
    """統一呼叫介面。

    Args:
        params: 依 skills.json 定義的 input 規格

    Returns:
        依 skills.json 定義的 output 規格
    """
```

#### 1.8.4 Skill 開發規範

1. **單一職責**：一個 skill 只做一件事
2. **無狀態**：skill 不應有內部狀態，所有配置透過 params 傳入
3. **可複用**：不寫死特定 agent 名稱或業務邏輯，透過參數化支援不同情境
4. **自包含**：每個 skill 目錄完整，不依賴其他 skill 的內部實作
5. **錯誤處理**：所有異常必須捕捉並回傳 `{"error": "描述"}`，不可拋出未處理例外
6. **文件**：每個 skill.py 必須包含 Skill 規範區塊（用途、輸入、輸出、依賴）

#### 1.8.5 違反此原則的處理

- 在 `skills/` 之外建立可複用技能 → 不予合併
- Skill 缺少 `skills.json` 登記 → 不予合併
- Skill 未實作 `execute(params) -> dict` 統一介面 → 不予合併
- Skill 將特定業務邏輯寫死在程式碼中 → 退回重構

### 1.9 企業 Agent（BPA）定義

企業 Agent（Business Process Agent）具備以下特性：

- **內部知識與資料交互**：需頻繁讀寫企業內部系統（ERP、CRM、資料庫等），不是單純的對話型 Agent
- **嚴格的安全管理**：因涉及企業資料，system prompt 與技能調用需經過審查，禁止未經授權的資料存取
- **受控的資料邊界**：每個 Agent 的資料存取範圍應明確定義，不同企業客戶的資料必須隔離
- **技能組合**：Agent 透過組合多個 skills 完成任務，而非直接在 LLM 呼叫中處理業務邏輯

---

## 文件索引

| 文件 | 內容 |
|------|------|
| `.sisyphus/safety-rules.md` | **安全規範** — 破壞性操作 SOP |
| `DESIGN.md` | UI/UX 設計規範、視覺風格、色彩 Token 原則 |
| `AGENTS.md` | 本文件 — 專案規範與開發原則 |
| `README.md` | 專案簡介與啟動說明 |

---

## 修改歷程

| 日期 | 版本 | 更新者 | 變更內容 |
|------|------|--------|----------|
| 2026-08-17 | 1.0.0 | Sisyphus | 初始版本 — 承襲 AIBox-TH 精神，客製化 Omoikane 規範 |