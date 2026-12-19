---
name: delegate-to-claude
description: Delegate hands-on implementation, code exploration, testing, or Markdown/document writing to the Claude Code CLI (`claude -p`) to save context and tokens in the calling agent (Antigravity, Codex, Copilot CLI, etc.). Supports optional model selection via `--model <family>` (e.g. Sonnet, Opus, Haiku, Fable; defaults to Sonnet, always using the latest alias without version numbers). Do NOT use when already running inside Claude Code. When combined with another task skill (e.g. "/some-skill /delegate-to-claude"), read only this skill first and pass the other skill's SKILL.md path to Claude Code instead of reading it yourself. Use when the user invokes /delegate-to-claude or /use-claude (optionally with `--model`), or asks to offload work to Claude Code ("Claudeに任せて", "Claude Codeで実装して", "Claudeに書いてもらって", "OpusでClaudeに任せて", "delegate to Claude", "offload to Claude Code").
license: MIT
compatibility:
  - Requires `claude` CLI on PATH
  - Intended for agents other than Claude Code
---

# delegate-to-claude Skill

## 目的と適用条件

呼び出し元エージェント（あなた）が司令塔（要件整理・タスク設計・最終レビュー）に徹し、実装・大量ファイルの調査・テスト修正ループ・Markdown 執筆など「手を動かす／トークンを多く消費する作業」を Claude Code CLI（`claude -p`）に委譲します。

- **自己再帰の禁止**: すでに Claude Code として動作している場合は、このスキルが Claude Code 以外のエージェント専用であることを伝えて作業を拒否し、その場で中断します（委譲も自己実行も行いません）。
- **事前確認**: `claude` コマンドが利用できない場合は、未導入であることをユーザーに伝えて中断します。
- **範囲の判断**: プロンプトの内容から、どこまでを Claude Code に任せ、どこを自分が握るかを自律的に判断します。

## トークン節約の原則

- **呼び出し元でファイルを読みすぎない**: 対象ファイルをすべて自分で読んでから委譲するとトークンの二重払いになります。呼び出し元は対象パス・目的・制約・完了条件だけを渡し、探索と読み込みは Claude Code に任せます。
- **他スキルが併記されたら丸ごと委譲する**: ユーザーが別の作業系スキルを併記した場合（例: `/<other-skill> /delegate-to-claude`）、そのスキルの `SKILL.md` を自分で読み込まず、システムから得ている `SKILL.md` の絶対パスを Claude Code への指示に渡して実行させます。`SKILL.md` がワークスペース外にある場合は `--add-dir` で親ディレクトリへの読み取りを許可します。
- **出力を絞らせる**: Claude Code がコード全文や長文の思考を出力すると呼び出し元の入力トークンを圧迫します。プロンプトに「コード全文は出力せず、変更ファイル一覧・変更概要（5行以内）・実行した検証結果・未解決の懸念点のみ簡潔に報告すること」と必ず明記します。

## 実行手順

### 1. 権限とモデルの扱い

- **権限**: `~/.claude/settings.json`（および対象プロジェクトの Claude Code 設定）にそのまま従います。`--permission-mode`、`--dangerously-skip-permissions`、`--allowedTools` などで権限を上書きしません。権限不足でツールが拒否された場合は、何が拒否されたかをユーザーに報告します。
- **実行環境**: `claude` CLI は認証情報（Keychain 等）と外部 API 通信が必要なため、ネットワークや認証アクセスが制限されたサンドボックス内ではなく、許可された環境（サンドボックス外）で実行します。
- **モデル**: 呼び出し時にモデル名が指定された場合（例: `/delegate-to-claude --model Opus`、`--model Sonnet`、`--model Haiku`、`--model Fable`、または「Opus で任せて」などの自然言語指定）は、そのモデルファミリー名を小文字のエイリアスに正規化して `claude` の `--model <model>` に渡します。無指定の場合はデフォルトの `sonnet` を使います。
  - **モデル番号は指定しない**: `sonnet` / `opus` / `haiku` / `fable` のようにバージョン番号を含まないエイリアスのみを渡し、`claude` CLI にそのファミリーで利用可能な最上位バージョンを選択させます（バージョン付きのフルモデル ID には展開しません）。

| ユーザーの指定 | `claude` に渡す `--model` |
| :--- | :--- |
| 指定なし | `sonnet`（デフォルト） |
| `--model Sonnet` / `sonnet` | `sonnet` |
| `--model Opus` / `opus` | `opus` |
| `--model Haiku` / `haiku` | `haiku` |
| `--model Fable` / `fable` | `fable` |
| その他のモデルファミリー名 | 小文字にしたファミリー名エイリアス（バージョン番号なし） |

### 2. Claude Code の呼び出し

`<model>` には手順 1 で決めたモデルエイリアス（無指定時は `sonnet`）を入れます。

短い指示はそのまま渡します。

```bash
claude -p "<指示>" --model <model> --output-format json
```

仕様が長い場合は、シェル引数のエスケープ崩れやコマンド承認の不一致を避けるため、一時ファイル（例: `/tmp/claude-brief-<識別子>.md`）に仕様を書き出し、`--add-dir /tmp` を添えて参照させます。完了後に一時ファイルを削除します。

```bash
claude -p "Read /tmp/claude-brief-task.md and follow the instructions." --model <model> --add-dir /tmp --output-format json
```

他スキルの `SKILL.md` を渡す場合も、その親ディレクトリを `--add-dir` に追加します。

```bash
claude -p "Read /tmp/claude-brief-task.md and follow the instructions." --model <model> --add-dir /tmp --add-dir /path/to/skills --output-format json
```

### 3. 指示に含める項目

- **目的と完了条件**: 何を達成すれば終わりか（通すべきテスト、期待する成果物など）
- **対象パス**: 変更・調査対象のファイルやディレクトリ。併記された他スキルがある場合はその `SKILL.md` 絶対パス（「読んで厳密に従うこと、必要なら同ディレクトリの `references/` も参照すること」と明記）
- **制約**: 触れてはいけない範囲、守るべき既存規約や前提
- **報告形式**: コード全文を出力せず、①変更ファイル一覧、②変更概要（5行以内）、③実行した検証結果、④懸念点のみ簡潔に出力する旨

### 4. レビューと差し戻し

1. JSON 出力の `result` と `session_id` を確認し、必要に応じて `git diff --stat` や該当箇所の差分だけをレビューします。
2. 修正や追加作業が必要な場合は、控えておいた `session_id` で同一セッションを再開し、ゼロからの再読み込みを避けます。

```bash
claude -p "<修正指示>" -r <session_id> --model <model> --output-format json
```

3. 結果に問題がなければ、一時ファイルを削除したうえでユーザーへ簡潔に報告します。
