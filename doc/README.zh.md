最後更新：2026-12-14

> [!NOTE]
> 此 README 由 [SKILL](https://github.com/agenvoy/skill-readme-generate) 生成。

***

<p align="center">
  <strong>STANDARDIZE EVERY ERROR AND LOG MESSAGE WITH ONE FORMAT!</strong>
</p>

<p align="center">
<a href="https://github.com/agenvoy/skill-log-optimize/releases"><img src="https://img.shields.io/github/v/tag/agenvoy/skill-log-optimize?include_prereleases&style=for-the-badge" alt="Version"></a>
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-log-optimize?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a>
</p>

***

> AI agent 技能，具備統一錯誤日誌格式、十種語意標示與 go-pkg msg 整合

## 目錄

- [功能特點](#功能特點)
- [架構](#架構)
- [授權](#授權)

## 功能特點

> `git clone https://github.com/agenvoy/skill-log-optimize.git ~/.claude/skills/log-optimize` · [完整文件](./doc.zh.md)

- **統一錯誤與日誌格式** — 將指定範圍內的錯誤與日誌訊息改寫為固定標示、目標與具體原因的三段結構，讓人員與 agent 一眼判讀下一步。
- **十種語意分類標示** — 依後續處理方式歸納十種固定標示，避免同義標籤分散並清楚區分參數錯誤、權限拒絕、逾時與上游異常。
- **無侵入最小改動** — 只修改訊息字串與標示，保留原有控制流程、錯誤型別、日誌等級與結構化欄位，且不在包裝層重複疊加標示。
- **go-pkg msg 自動整合** — 偵測到 Go 專案依賴 go-pkg 時自動改用常數與建構函式輸出，無相依時維持標準庫寫法不新增額外依賴。

## 架構

> [完整架構](./architecture.zh.md)

```mermaid
graph TB
    A[指定目標範圍] --> B[掃描錯誤與日誌呼叫]
    B --> C[判斷底層或包裝層]
    C --> D[套用十種標示與格式]
    D --> E[相依偵測：go-pkg 或標準庫]
    E --> F[格式檢查、建置與測試驗證]
    F --> G[輸出改動與確認報告]
```

## 授權

本專案採用 [MIT LICENSE](../LICENSE)。
