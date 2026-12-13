# skill-log-optimize - Architecture
Last updated: 2026-12-14

> Back to [README](../README.md)

## Overview

```mermaid
graph TB
    A[Command or Natural Language Trigger] --> B[Scope Resolver]
    B --> C[Error & Log Scanner]
    C --> D[Layer & Label Classifier]
    D --> E[Output Selector: go-pkg msg or Stdlib]
    E --> F[Message Rewrite with Guardrails]
    F --> G[Verification: grep / gofmt / build / test]
    G --> H[Change & Review Report]
```

## Module: Scope & Scanner

Resolves target files and directories, then locates every error constructor and logging call site in scope.

```mermaid
graph TB
    subgraph ScopeScanner[Scope & Scanner]
        S1[Parse Path Arguments] --> S2{Paths Provided?}
        S2 -- Yes --> S3[Enumerate Files Recursively]
        S2 -- No --> S4{Files Identifiable in Chat?}
        S4 -- Yes --> S3
        S4 -- No --> S5[Ask User for Target Paths]
        S3 --> S6[Scan errors.New / fmt.Errorf / slog / log]
    end
```

## Module: Layer & Label Classifier

Separates error origin sites from wrapping layers to prevent duplicate labels, then maps each origin to one of the ten fixed labels.

```mermaid
graph TB
    subgraph Classifier[Layer & Label Classifier]
        C1[Inspect Call Site & %w Wrapping] --> C2{Underlying Error Labeled?}
        C2 -- Yes --> C3[Wrap Layer: Preserve Inner Label]
        C2 -- No --> C4[Origin Layer: Assign 1 of 10 Labels]
        C4 --> C5[Set Target: Resource or Source: Func]
        C5 --> C6[Write Concrete Reason Without Filler]
    end
```

## Module: Output Selector

Inspects `go.mod` for `github.com/pardnchiu/go-pkg` to choose between `utils/msg` helpers and standard library string formatting.

```mermaid
graph TB
    subgraph Formatter[Output Selector]
        F1[Inspect go.mod] --> F2{Has go-pkg?}
        F2 -- Yes --> F3[msg.New / msg.Wrap / msg.Trace / msg.Text]
        F2 -- No --> F4[fmt.Errorf / errors.New / slog Strings]
        F3 --> F5[Preserve Control Flow, Types, Levels & Attrs]
        F4 --> F5
    end
```

## Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Skill as log-optimize
    participant Repo as Target Repository
    participant Tool as gofmt / build / test

    User->>Skill: /log-optimize <paths>
    Skill->>Repo: Scan error/log calls and inspect go.mod
    Repo-->>Skill: Call sites and dependency info
    Skill->>Repo: Rewrite message strings and labels only
    Skill->>Tool: Run grep checks, gofmt, build, and tests
    Tool-->>Skill: Verification results
    Skill-->>User: Output change table, review items, and test summary
```
