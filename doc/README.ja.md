最終更新：2026-12-14

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

***

<p align="center">
  <strong>STANDARDIZE EVERY ERROR AND LOG MESSAGE WITH ONE FORMAT!</strong>
</p>

<p align="center">
<a href="https://github.com/agenvoy/skill-log-optimize/releases"><img src="https://img.shields.io/github/v/tag/agenvoy/skill-log-optimize?include_prereleases&style=for-the-badge" alt="Version"></a>
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-log-optimize?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a>
</p>

***

> 統一エラー・ログ形式、10 種の意味ラベル、go-pkg msg 連携を備えた AI エージェントスキル

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)

## 機能

> `git clone https://github.com/agenvoy/skill-log-optimize.git ~/.claude/skills/log-optimize` · [ドキュメント](./doc.ja.md)

- **統一エラー・ログ形式** — 指定範囲のエラーとログメッセージを固定ラベル・対象・具体的理由の 3 段構成へ書き換え、人とエージェントが次の対応を即座に判断できるようにします。
- **10 種の意味ラベル** — 後続対応ごとに 10 種の固定ラベルへ分類し、同義ラベルの乱立を防いで入力不正・権限拒否・タイムアウト・上流障害を明確に区別します。
- **ロジック非改変の最小変更** — メッセージ文字列とラベルのみを更新し、制御フロー・戻り値・エラー型・ログレベル・構造化属性と既存ラップ層のラベルをそのまま維持します。
- **go-pkg msg 自動連携** — Go プロジェクトが go-pkg に依存している場合は自動的に定数とヘルパー関数へ切り替え、依存がない場合は標準ライブラリのまま余計な依存を追加しません。

## アーキテクチャ

> [完全なアーキテクチャ](./architecture.ja.md)

```mermaid
graph TB
    A[対象範囲の指定] --> B[エラー・ログ呼び出しを走査]
    B --> C[発生層とラップ層を判定]
    C --> D[10 種の意味ラベルを適用]
    D --> E[go-pkg または標準ライブラリを判定]
    E --> F[フォーマット・ビルド・テスト検証]
    F --> G[変更および確認レポートを出力]
```

## ライセンス

本プロジェクトは [MIT LICENSE](../LICENSE) の下で公開されています。
