# skill-log-optimize - 技術文件
最後更新：2026-12-14

> 返回 [README](./README.zh.md)

## 前置需求

- 支援 `SKILL.md` 的 AI coding agent（如 Agenvoy、Claude Code 或相容工具）
- Go 專案建議備妥 `gofmt` 與專案建置／測試環境（用於改動後驗證）
- 若目標 Go 專案使用 `github.com/pardnchiu/go-pkg`，將自動採用 `utils/msg` 套件產生訊息

## 安裝

### 透過 Git Clone

```bash
git clone https://github.com/agenvoy/skill-log-optimize.git ~/.claude/skills/log-optimize
```

### 手動安裝

將本 repository 放置於 agent 的 skills 目錄（例如 `~/.claude/skills/log-optimize/` 或 `~/.config/agenvoy/skills/log-optimize/`），並確認根目錄包含 `SKILL.md`。

## 使用方式

### 基本用法

指定單一檔案或目錄路徑，遞迴掃描並統一該範圍內的錯誤與日誌訊息：

```text
/log-optimize internal/agents/sudo/password.go
```

```text
/log-optimize internal/tools/file
```

### 進階用法

同時指定多個範圍，或在對話中直接以自然語言觸發（未給路徑時依當前對話討論的檔案為準；無可指認對象時會先反問路徑）：

```text
/log-optimize internal/agents internal/runtime/routes
```

```text
優化錯誤訊息並對齊標示格式
```

### 改寫範例（標準庫）

```go
// 改寫前
return fmt.Errorf("model not found: %s", name)
// 改寫後
return fmt.Errorf("[Not found] model: %q", name)

// 改寫前：包裝第三方原始 error（最底層無標示）
return fmt.Errorf("failed to parse config: %w", err)
// 改寫後
return fmt.Errorf("[Invalid] json: Unmarshal: %w", err)

// 改寫前：包裝自家已帶標示的 error
return fmt.Errorf("load session: %w", err)
// 改寫後：維持原樣，不重複加標示
return fmt.Errorf("load session: %w", err)

// 改寫前：日誌訊息
slog.Warn("provider unhealthy", slog.String("name", p))
// 改寫後：保留原本等級與 attrs
slog.Warn("[Unavailable] provider: health check failed", slog.String("name", p))
```

### 改寫範例（`go.mod` 含 `github.com/pardnchiu/go-pkg`）

```go
import "github.com/pardnchiu/go-pkg/utils/msg"

// 產生新錯誤
return msg.New(msg.NotFound, "model", "%q", name)

// 加標示包裝無標示底層 error（無 target 時傳入 ""）
return msg.Wrap(msg.Invalid, "json: Unmarshal", "", err)

// 包裝已帶標示的底層 error
return msg.Trace("session: Load", id, err)

// 輸出結構化日誌訊息
slog.Warn(msg.Text(msg.Internal, "session/config: Save"), slog.String("error", err.Error()))
```

## 命令列參考

### 呼叫語法

| 指令 | 說明 |
|---|---|
| `/log-optimize <PATH>...` | 只處理指定的檔案或目錄（目錄遞迴掃描） |
| `/log-optimize` | 未指定路徑時沿用對話中討論的檔案；若無則反問路徑 |

### 訊息格式規則

統一格式為 `[<標示>] <目標>: <原因>`：

| 組成 | 規則 | 範例 |
|---|---|---|
| `<標示>` | 僅限下方十種固定標示，不新增同義詞 | `[Not found]` |
| `<目標>` | 參數、資源、檔案或呼叫點（`<來源>: <函式>`，一律冒號） | `model`、`tools/file/boundary: Resolve`、`json: Unmarshal` |
| `<原因>` | 具體值優先，不寫 `failed`、`error occurred` 等空話 | `"gpt-x"`、`413 > 256 KiB` |

### 十種固定標示

| 標示 | `go-pkg/utils/msg` 常數 | 適用情境 |
|---|---|---|
| `Invalid` | `msg.Invalid` | 參數／格式錯、缺必填、enum 不合法 |
| `Not found` | `msg.NotFound` | 目標不存在 |
| `Denied` | `msg.Denied` | 權限、沙箱、拒絕確認、缺憑證 |
| `Conflict` | `msg.Conflict` | 已存在、鎖定、狀態／版本不符 |
| `Limit` | `msg.Limit` | 超過大小／數量／配額、重試耗盡 |
| `Unavailable` | `msg.Unavailable` | 連不上、健康檢查失敗、限流、冷卻、無可用資源 |
| `Timeout` | `msg.Timeout` | 逾時 |
| `Upstream` | `msg.Upstream` | 外部服務非暫時性錯誤、回應無法解析 |
| `Canceled` | `msg.Canceled` | context 取消、使用者中止 |
| `Internal` | `msg.Internal` | 自家程式未預期狀態 |

### 不變動邊界與驗證

- **不改動**：控制流程、回傳值、`errors.Is`／`errors.As` 依賴的 sentinel 與型別、log 等級與 attrs、既有的程式碼識別字與檔名。
- **需確認項**：若訊息被測試或其他程式以字串比對，會列入報告的「需要確認」由使用者決定是否同步修改。
- **完成驗證**：以 `grep` 檢查範圍內所有 `errors.New(`、`fmt.Errorf(`、`slog.`、`log.` 並確認無重複標示；Go 檔案執行 `gofmt -w`、專案 build 與 test 後輸出改動報告，不順手 refactor 也不自動 commit。
