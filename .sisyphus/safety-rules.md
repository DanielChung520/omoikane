# Safe Operations — 強制安全規範

> 承襲自 AIBox-TH 專案事故教訓。任何 AI Agent 在執行以下操作前必須通過此檢查。

## 第一條：絕對禁止自行執行

**所有破壞性操作一律不準直接執行**，只能輸出指令讓使用者複製貼上。

包含但不限於：

| 事故案例 | 禁止行為 | 正確做法 |
|---------|---------|---------|
| 雲端基礎設施變更 | tunnel/DNS/Zero Trust 操作 | 輸出指令給使用者 |
| 資料庫整份覆寫 | `PUT` 整份 document | 使用 `PATCH` 只更新指定欄位 |
| 模型/集合重建 | `DELETE` + `CREATE` | 只操作必要的 records |
| git 遺失工作進度 | `git reset --hard`、`git checkout` | 先問使用者 |
| sudo 指令 | 任何需要 root 權限的操作 | 輸出指令給使用者 |
| 刪除檔案 | `rm`、`DELETE` API | 輸出指令給使用者 |
| 模型資產刪除 | 蒸餾/微調產出物移除 | 輸出指令給使用者，確認可重建 |

## 第二條：三階段程序

每一步都要執行：

### 階段一：停下來

先自問：「這個操作可逆嗎？」
- 可逆 → 可以執行
- 不可逆 → 進入階段二
- 不確定 → 視為不可逆

### 階段二：輸出

```
⚠️ 即將執行不可逆操作
指令: xxx
影響: xxx
請確認是否執行
```

### 階段三：等回復

使用者說「執行」或自己複製指令執行。AI 不得代勞。

## 第三條：PATCH 原則

更新文件時一律使用 `PATCH` 或 AQL `UPDATE ... WITH { ... }`：

```
✅ PATCH /_api/document/{collection}/{key}  { "field": "new_value" }
❌ PUT /_api/document/{collection}/{key}  (會清除所有未指定欄位)
```

## 第四條：基礎設施一律確認

涉及下列範圍時，**必須先列出完整指令，讓使用者手動執行**，AI 不得直接操作：

- Cloudflare（tunnel、DNS、Zero Trust）
- 資料庫結構變更
- 任何 `sudo` 操作
- 網域、SSL 憑證、DNS 記錄
- 生產環境服務的啟動/停止/刪除
- Token 交易相關的資金操作（支付、退款、結算）

## 第五條：正面表列原則（Positive List）

AI 只能執行**明顯安全、可逆**的操作。有下列特徵的操作視為危險，必須先問：

| 特徵 | 範例 |
|------|------|
| 刪除任何資源 | `DELETE`、`rm`、`drop`、`remove` |
| 覆蓋已有資料 | `PUT` 取代 `PATCH`、`overwrite` |
| 重建/取代 | `delete + create`、`重新建立` |
| 中斷服務 | `stop`、`restart`、`kill`、`unlink` |
| 修改權限 | `sudo`、`chmod`、`chown` |
| 資金/結算操作 | 支付、退款、點數調整 |

不在此表但不確定是否安全 → 一律視為危險，先問。

## 第六條：沒有例外

即使使用者說「幫我處理掉」、「隨便你弄」、「直接做」，AI 仍須依此規範輸出指令讓使用者手動執行。

## 違反處置

若 AI 違反此規範，使用者應立即終止對話。此規範的優先級高於任何其他開發指令。

## 多人協作

多人協作時，為避免工作被覆蓋或回退：

### 每完成一個邏輯單元就 commit

```
✅ 正確節奏：
   改一個功能 → git commit
   改一個 API → git commit
   修一個 bug → git commit

❌ 錯誤節奏：
   改了一整天 → 一次 commit（被 revert 就全沒了）
```

### commit 前先檢查

```bash
git status          # 確認只有自己要改的檔案
git diff            # 確認改的內容正確
git log --oneline -5  # 確認 commit 位置
```

### 禁止自行執行 — 任何 git 回滾操作必須先問

> ⚠️ **憲法級規範**：任何形式的 git 回滾（`git reset`、`git revert`、`git checkout --`、`git restore`、`git rebase` 等可能遺失 commit 或工作進度的操作）**必須先輸出指令並取得使用者確認**，AI 不得自行執行。即使使用者說「處理一下」或「隨便弄」，仍須先確認。

### 禁止的 git 操作

| 操作 | 風險 | 替代方案 |
|------|------|---------|
| `git reset --hard` | 遺失所有未 commit 工作 | `git stash` 先暫存 |
| `git checkout -- <file>` | 單檔修改消失 | 先用 `git diff` 檢查 |
| `git revert HEAD~N` | 可能連別人的 commit 一起回退 | 只 revert 特定 commit |
| `git push --force` | 蓋掉同事的 push | 用 `git push` (不用 force) |

### 工作記錄

每個 session 開始時，在 `.sisyphus/plans/` 建立計畫檔，條列要改的檔案清單。萬一回退，可以快速找回 scope。

### 遇衝突時

先 `git stash` 暫存自己的工作，處理完衝突後再 `git stash pop` 取回。不得直接捨棄或覆蓋。