# skill-log-optimize - ドキュメント
最終更新：2026-12-14

> [README](./README.ja.md) に戻る

## 前提条件

- `SKILL.md` に対応する AI コーディングエージェント（Agenvoy、Claude Code または互換ツール）
- Go プロジェクトでは変更後の検証用に `gofmt` およびビルド・テスト環境
- 対象 Go プロジェクトが `github.com/pardnchiu/go-pkg` に依存している場合、`utils/msg` を自動使用します

## インストール

### Git Clone で導入

```bash
git clone https://github.com/agenvoy/skill-log-optimize.git ~/.claude/skills/log-optimize
```

### 手動配置

本リポジトリをエージェントの skills ディレクトリ（例：`~/.claude/skills/log-optimize/` または `~/.config/agenvoy/skills/log-optimize/`）に配置し、ルートに `SKILL.md` があることを確認します。

## 使い方

### 基本

単一のファイルまたはディレクトリを指定し、対象範囲内のエラーとログメッセージを再帰的に統一します。

```text
/log-optimize internal/agents/sudo/password.go
```

```text
/log-optimize internal/tools/file
```

### 応用

複数のパスを同時に指定するか、自然言語で起動します（パス未指定時は会話中の対象ファイルを使用し、特定できない場合はパスを質問します）。

```text
/log-optimize internal/agents internal/runtime/routes
```

```text
このパッケージのエラーとログメッセージを統一する
```

### 書き換え例（標準ライブラリ）

```go
// 変更前
return fmt.Errorf("model not found: %s", name)
// 変更後
return fmt.Errorf("[Not found] model: %q", name)

// 変更前：ラベルなしの外部エラーをラップ
return fmt.Errorf("failed to parse config: %w", err)
// 変更後
return fmt.Errorf("[Invalid] json: Unmarshal: %w", err)

// 変更前：すでにラベルを持つ内部エラーをラップ
return fmt.Errorf("load session: %w", err)
// 変更後：重複ラベルを避けるためそのまま維持
return fmt.Errorf("load session: %w", err)

// 変更前：構造化ログ
slog.Warn("provider unhealthy", slog.String("name", p))
// 変更後：ログレベルと attrs は維持
slog.Warn("[Unavailable] provider: health check failed", slog.String("name", p))
```

### 書き換え例（`github.com/pardnchiu/go-pkg` を持つ Go プロジェクト）

```go
import "github.com/pardnchiu/go-pkg/utils/msg"

// ラベル付きエラーを生成
return msg.New(msg.NotFound, "model", "%q", name)

// ラベルなし下位エラーをラップ（target なしは ""）
return msg.Wrap(msg.Invalid, "json: Unmarshal", "", err)

// ラベル付き下位エラーをラップ
return msg.Trace("session: Load", id, err)

// 構造化ログを出力
slog.Warn(msg.Text(msg.Internal, "session/config: Save"), slog.String("error", err.Error()))
```

## CLI リファレンス

### 呼び出し構文

| コマンド | 説明 |
|---|---|
| `/log-optimize <PATH>...` | 指定されたファイル・ディレクトリのみ処理（再帰） |
| `/log-optimize` | 会話で扱っているファイルを対象とし、不明な場合はパスを質問 |

### メッセージ形式ルール

すべてのメッセージは `[<ラベル>] <対象>: <理由>` に従います。

| 要素 | ルール | 例 |
|---|---|---|
| `<ラベル>` | 以下の 10 種の固定ラベルのみ使用し、同義語を追加しない | `[Not found]` |
| `<対象>` | パラメータ・リソース・ファイル、または呼び出し元（`<ソース>: <関数>`） | `model`、`tools/file/boundary: Resolve`、`json: Unmarshal` |
| `<理由>` | 具体的な値を優先し、`failed` や `error occurred` などの曖昧な語を避ける | `"gpt-x"`、`413 > 256 KiB` |

### 10 種の固定ラベル

| ラベル | `go-pkg/utils/msg` 定数 | 適用場面 |
|---|---|---|
| `Invalid` | `msg.Invalid` | 引数・形式不正、必須欠落、不正な enum |
| `Not found` | `msg.NotFound` | 対象が存在しない |
| `Denied` | `msg.Denied` | 権限・サンドボックス・確認拒否・認証情報不足 |
| `Conflict` | `msg.Conflict` | 既存重複・ロック・状態やバージョンの不整合 |
| `Limit` | `msg.Limit` | サイズ・件数・クォータ超過、リトライ上限 |
| `Unavailable` | `msg.Unavailable` | 接続不可・ヘルスチェック失敗・レート制限・クールダウン・リソース不足 |
| `Timeout` | `msg.Timeout` | タイムアウト |
| `Upstream` | `msg.Upstream` | 外部サービスの非一時的エラー・応答パース不能 |
| `Canceled` | `msg.Canceled` | context キャンセル・ユーザー中断 |
| `Internal` | `msg.Internal` | 自社コードの想定外状態 |

### 非変更境界と検証

- **変更しないもの**：制御フロー、戻り値、`errors.Is`/`errors.As` が依存する sentinel や型、ログレベルと attrs、既存のコード識別子やファイル名。
- **要確認項目**：テストや他処理で文字列一致に使われるメッセージはレポートへ列挙し、ユーザーの判断に委ねます。
- **検証**：対象範囲の `errors.New(`、`fmt.Errorf(`、`slog.`、`log.` を `grep` で全件確認し、`%w` の二重ラベルを防止します。Go プロジェクトでは `gofmt -w`、ビルド、テストを実行して報告し、余計なリファクタリングやコミットは行いません。
