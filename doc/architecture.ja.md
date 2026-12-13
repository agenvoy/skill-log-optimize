# skill-log-optimize - アーキテクチャ
最終更新：2026-12-14

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    A[コマンドまたは自然言語トリガー] --> B[対象範囲リゾルバ]
    B --> C[エラー・ログ走査]
    C --> D[層とラベルの判定]
    D --> E[出力方式選択：go-pkg msg または標準ライブラリ]
    E --> F[ガードレール付きメッセージ書き換え]
    F --> G[検証：grep / gofmt / build / test]
    G --> H[変更および確認レポート]
```

## モジュール：対象範囲と走査

対象のファイルとディレクトリを特定し、範囲内のすべてのエラー生成およびログ呼び出し箇所を抽出します。

```mermaid
graph TB
    subgraph ScopeScanner[対象範囲と走査]
        S1[パス引数を解析] --> S2{パス指定あり?}
        S2 -- はい --> S3[ファイルを再帰的に列挙]
        S2 -- いいえ --> S4{会話から対象を特定可能?}
        S4 -- はい --> S3
        S4 -- いいえ --> S5[ユーザーにパスを質問]
        S3 --> S6[errors.New / fmt.Errorf / slog / log を走査]
    end
```

## モジュール：層とラベルの判定

エラー発生層とラップ層を区別して二重ラベルを防ぎ、各発生箇所を 10 種の固定ラベルへ割り当てます。

```mermaid
graph TB
    subgraph Classifier[層とラベルの判定]
        C1[呼び出し箇所と %w ラップを検査] --> C2{下位エラーはラベル済み?}
        C2 -- はい --> C3[ラップ層：下位ラベルを維持]
        C2 -- いいえ --> C4[発生層：10 種のラベルから選択]
        C4 --> C5[対象を設定：リソース名または ソース: 関数]
        C5 --> C6[曖昧語を省き具体的な理由を記述]
    end
```

## モジュール：出力方式選択

`go.mod` に `github.com/pardnchiu/go-pkg` が含まれるかを確認し、`utils/msg` ヘルパーと標準ライブラリ形式を使い分けます。

```mermaid
graph TB
    subgraph Formatter[出力方式選択]
        F1[go.mod を確認] --> F2{go-pkg あり?}
        F2 -- はい --> F3[msg.New / msg.Wrap / msg.Trace / msg.Text]
        F2 -- いいえ --> F4[fmt.Errorf / errors.New / slog 文字列]
        F3 --> F5[制御フロー・型・ログレベル・attrs を維持]
        F4 --> F5
    end
```

## データフロー

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant Skill as log-optimize
    participant Repo as 対象リポジトリ
    participant Tool as gofmt / build / test

    User->>Skill: /log-optimize <paths>
    Skill->>Repo: エラー・ログ呼び出しと go.mod を確認
    Repo-->>Skill: 呼び出し一覧と依存情報
    Skill->>Repo: メッセージ文字列とラベルのみを書き換え
    Skill->>Tool: grep・gofmt・ビルド・テストを実行
    Tool-->>Skill: 検証結果
    Skill-->>User: 変更表・要確認項目・検証サマリーを出力
```
