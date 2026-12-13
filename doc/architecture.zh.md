# skill-log-optimize - 架構
最後更新：2026-12-14

> 返回 [README](./README.zh.md)

## 概覽

```mermaid
graph TB
    A[使用者指令或自然語言觸發] --> B[範圍解析器]
    B --> C[錯誤與日誌掃描]
    C --> D[層級與標示判定]
    D --> E[輸出介面選擇：go-pkg msg 或標準庫]
    E --> F[訊息改寫與邊界保護]
    F --> G[驗證：grep / gofmt / build / test]
    G --> H[改動與確認報告]
```

## 模組：範圍與掃描

決定處理的檔案與目錄集合，並找出所有錯誤建構與日誌輸出呼叫點。

```mermaid
graph TB
    subgraph ScopeScanner[範圍與掃描]
        S1[解析指令參數路徑] --> S2{是否指定路徑?}
        S2 -- 是 --> S3[遞迴列舉目標檔案]
        S2 -- 否 --> S4{對話中有可指認檔案?}
        S4 -- 是 --> S3
        S4 -- 否 --> S5[反問使用者路徑]
        S3 --> S6[掃描 errors.New / fmt.Errorf / slog / log]
    end
```

## 模組：層級與標示判定

區分原始錯誤產生層與往上包裝層，避免重複加標示，並將錯誤歸入十種固定標示之一。

```mermaid
graph TB
    subgraph Classifier[層級與標示判定]
        C1[檢視呼叫點與 %w 包裝] --> C2{底層是否已帶標示?}
        C2 -- 是 --> C3[包裝層：保留底層標示，不重複加標示]
        C2 -- 否 --> C4[產生層：對應十種固定標示]
        C4 --> C5[決定目標：資源名或 來源: 函式]
        C5 --> C6[填寫具體原因，去除空泛措辭]
    end
```

## 模組：輸出介面選擇

依目標 Go 專案 `go.mod` 是否包含 `github.com/pardnchiu/go-pkg` 決定使用 `utils/msg` 或標準庫格式。

```mermaid
graph TB
    subgraph Formatter[輸出介面選擇]
        F1[檢查 go.mod] --> F2{含 go-pkg?}
        F2 -- 是 --> F3[msg.New / msg.Wrap / msg.Trace / msg.Text]
        F2 -- 否 --> F4[fmt.Errorf / errors.New / slog 字串]
        F3 --> F5[保留控制流程、型別、log 等級與 attrs]
        F4 --> F5
    end
```

## 資料流

```mermaid
sequenceDiagram
    participant User as 使用者
    participant Skill as log-optimize
    participant Repo as 目標程式碼庫
    participant Tool as gofmt / build / test

    User->>Skill: /log-optimize <paths>
    Skill->>Repo: 掃描錯誤與日誌呼叫並檢查 go.mod
    Repo-->>Skill: 呼叫清單與相依資訊
    Skill->>Repo: 僅改寫訊息字串與標示
    Skill->>Tool: 執行 grep 檢查、gofmt、build 與 test
    Tool-->>Skill: 驗證結果
    Skill-->>User: 輸出改動統計、需確認項目與驗證摘要
```
