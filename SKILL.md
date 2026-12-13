---
name: log-optimize
description: 把指定範圍內的錯誤訊息與 log 訊息改成統一格式 `[<標示>] <目標>: <原因>`：只改訊息字串與標示，不動控制流程、回傳值、log 等級與 attrs。當使用者說「優化錯誤訊息」「優化 log」「統一 error 格式」「錯誤標示對齊」「/log-optimize <path>」時使用。
---

# Log Optimize

把範圍內的錯誤與 log 訊息改成 `[<標示>] <目標>: <原因>`（例：`[Not found] model: "gpt-x"`）。訊息交給 agent 與人讀，固定標示讓讀者直接判斷錯誤類別與下一步。

## Command Syntax

```
/log-optimize [<PATH>...]
```

- 給檔案或目錄 → 只處理這些範圍（目錄遞迴）
- 未給 → 以當前對話正在討論的檔案為準；對話中沒有可指認的檔案 → 反問路徑

## 成功標準

- 範圍內每一則錯誤訊息（`errors.New`、`fmt.Errorf`、自家 error 建構函式）與 log 訊息（`slog.*`、`log.*`、logger 方法）都符合格式
- 每次改動只動訊息字串與標示；控制流程、回傳值、error 型別、log 等級、log attrs 前後相同
- 改了可 build 的程式碼 → build／test 實跑通過；Go 檔已 `gofmt -w`

達成 + 輸出報告即停：不順手 refactor、不改範圍外檔案、不 commit。

## 格式

`[<標示>] <目標>: <原因>`

- 標示：只用下方清單，不新增同義標示
- 目標：出錯的對象（參數名、資源名、檔案、model）；目標為呼叫點時寫 `<來源>: <函式>`，一律冒號
  - 內部套件 → `internal/` 之後的路徑：`tools/file/boundary: Resolve`
  - 外部套件 → import alias：`go_pkg_filesystem: WriteFile`
  - 標準庫 → 套件名：`json: Unmarshal`、`os: Stat`
- 原因：具體值優先（`"gpt-x"`、`413 > 256 KiB`），不寫 `failed`、`error occurred` 這類空話

## 標示

後續處理相同的歸同一類（`Unhealthy` 歸 `Unavailable`）：

- `Invalid`：參數／格式錯、缺必填、enum 不合法
- `Not found`：目標不存在
- `Denied`：權限、沙箱、拒絕確認、缺憑證
- `Conflict`：已存在、鎖定、狀態／版本不符
- `Limit`：超過大小／數量／配額、重試耗盡
- `Unavailable`：連不上、健康檢查失敗、限流、冷卻、無可用資源
- `Timeout`：逾時
- `Upstream`：外部服務非暫時性錯誤、回應無法解析
- `Canceled`：context 取消、使用者中止
- `Internal`：自家程式未預期狀態

## 包裝層

- 往上包裝（`fmt.Errorf("X: %w", err)`）維持原樣，不再加標示：最底層標示已在 `err` 裡，重複加會變成 `[Internal] x: [Not found] y`
- 包裝時保留最底層標示，不刪不改
- 只有產生錯誤的那一層（無 `%w`、或包的是第三方／標準庫的原始 error）才加標示

## go-pkg msg

Go 專案的 `go.mod` 有 `github.com/pardnchiu/go-pkg` → 匯入 `github.com/pardnchiu/go-pkg/utils/msg`，訊息一律經它產生，不手寫 `[標示]` 字串。標示用常數（`msg.Invalid`、`msg.NotFound`、`msg.Denied`、`msg.Conflict`、`msg.Limit`、`msg.Unavailable`、`msg.Timeout`、`msg.Upstream`、`msg.Canceled`、`msg.Internal`）。

- 產生錯誤 → `msg.New(label, target, format, args...)`
- 加標示包裝底層無標示的 error → `msg.Wrap(label, fn, target, err)`（無 target 給 `""`）
- 包裝底層已帶標示的 error → `msg.Trace(fn, target, err)`
- log 訊息 → `slog.X(msg.Text(label, fn), attrs...)`

```go
// 前
return fmt.Errorf("[Not found] model: %q", name)
// 後
return msg.New(msg.NotFound, "model", "%q", name)

// 前
return fmt.Errorf("[Invalid] json: Unmarshal: %w", err)
// 後
return msg.Wrap(msg.Invalid, "json: Unmarshal", "", err)

// 前
return fmt.Errorf("load session %s: %w", id, err)
// 後
return msg.Trace("session: Load", id, err)

// 前
slog.Warn("[Internal] session/config: Save", slog.String("error", err.Error()))
// 後
slog.Warn(msg.Text(msg.Internal, "session/config: Save"), slog.String("error", err.Error()))
```

`go.mod` 沒有 go-pkg → 照下方範例用 `fmt.Errorf`／`errors.New` 手寫格式，不為此新增依賴。

## 範例

```go
// 前
return fmt.Errorf("model not found: %s", name)
// 後
return fmt.Errorf("[Not found] model: %q", name)

// 前：包第三方 error，最底層無標示
return fmt.Errorf("failed to parse config: %w", err)
// 後
return fmt.Errorf("[Invalid] json: Unmarshal: %w", err)

// 前：包自家 error，底層已帶標示
return fmt.Errorf("load session: %w", err)
// 後：不動
return fmt.Errorf("load session: %w", err)

// 前
slog.Warn("provider unhealthy", slog.String("name", p))
// 後：等級與 attrs 不動
slog.Warn("[Unavailable] provider: health check failed", slog.String("name", p))

// 前
return errors.New("timeout waiting for daemon")
// 後
return errors.New("[Timeout] daemon: no response")
```

## 不改

- 控制流程、回傳值、`errors.Is`／`errors.As` 依賴的 sentinel 與型別
- log 等級、attrs 的 key 與值
- 被測試或其他程式以字串比對的訊息 → 列入報告，由使用者決定是否連同比對端一起改
- 既有命名（camelCase 檔名、不符規則的 alias）：只在訊息字串中照規則寫目標，不改程式碼識別字

## Verify

- `grep` 範圍內的 `errors.New(`、`fmt.Errorf(`、`slog.`、`log.`，逐一確認符合格式或為包裝層
- 有 `%w` 的訊息逐一確認沒有重複加標示
- `go.mod` 有 go-pkg 時，範圍內不應再有手寫 `[標示]` 的 `fmt.Errorf`／`errors.New`／log 字串
- Go：`gofmt -w <改動檔>`，再跑專案的 build 與 test（依專案規範帶 build tag／環境變數）；專案有錯誤標示檢查測試時一併跑
- 跑不了的項目在報告說明哪項、為何

## 輸出格式

```
## 改動

| 檔案 | 則數 | 標示分布 |
|---|---|---|

## 需要確認（有才寫）

<被字串比對的訊息、無法歸類的錯誤、範圍外但相同問題的位置>

## 驗證

<gofmt、build、test 各一行>
```
