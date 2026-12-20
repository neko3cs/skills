---
name: delegate-to-claude
description: Explicitly-invoked skill to delegate lower-level hands-on work (implementation, codebase exploration, test-fix loops, Markdown/document writing) to Claude Code CLI (`claude -p`) while the calling agent owns higher-level work (design, planning, ideation, architecture, final review). Supports `--model <family>` (e.g. Sonnet, Opus, Haiku, Fable; default Sonnet, latest alias without version numbers). ONLY run when explicitly invoked in that turn via the harness's explicit syntax (`/delegate-to-claude`, `$delegate-to-claude`, or namespaced forms); NEVER auto-invoke or continue delegating on later turns without explicit invocation. Do NOT use inside Claude Code. When combined with another lower-level task skill, skip reading it and pass its SKILL.md path to Claude Code.
disable-model-invocation: true
license: MIT
compatibility:
  - Requires `claude` CLI on PATH
  - Intended for agents other than Claude Code
---

# delegate-to-claude Skill

## 発動条件とスコープ

- **明示呼び出し限定（1ターン限り）**: このスキルは、ユーザーがそのターンで各ハーネスの明示呼び出し構文（`/delegate-to-claude`、`$delegate-to-claude`、プラグイン名前空間付きの `/skills:delegate-to-claude` 等）を指定した場合にのみ実行します。
- **後続ターンでの自動委譲を禁止**: 同一セッション内で一度このスキルを読み込んだ・実行した後であっても、後続のユーザー発言に明示的なスキル指定がなければ Claude Code を呼び出さず、呼び出し元エージェント自身が通常どおり対応します。権限拒否や確認質問などで中断した場合も同様であり、次ターンで委譲を継続するには再度スキルを明示指定してもらう必要がある旨をユーザーに案内します。
- **自己再帰の禁止**: すでに Claude Code として動作している場合は、このスキルが Claude Code 以外のエージェント専用であることを伝えて作業を拒否し、その場で中断します（委譲も自己実行も行いません）。
- **事前確認**: `claude` コマンドが利用できない場合は、未導入であることをユーザーに伝えて中断します。

## 役割分担の徹底（上位作業と下位作業の分離）

呼び出し元エージェント（あなた）と Claude Code の責務を明確に分け、それぞれが自分の領域に徹します。

- **呼び出し元エージェントが担う上位作業（Claude Code に丸投げしない）**:
  - 要件整理・目的の明確化・完了条件の定義
  - 設計・方針の考案・アーキテクチャ選定・トレードオフ判断
  - タスク分解と、Claude Code へ渡す仕様・制約の言語化
  - 成果物の最終レビューおよび採用・差し戻しの判断
- **Claude Code に委譲する下位作業（呼び出し元が直接手を動かさない）**:
  - 策定した設計・方針に沿った実装・リファクタリング
  - 大量ファイル・広範囲のコードベース調査や事実収集
  - テスト作成・テスト実行・エラー修正ループ
  - 構成・方針が定まった Markdown やドキュメントの執筆

調査が設計の前提として必要な場合も、「何を調べ、どんな観点で要約して返すか」の調査設計は呼び出し元が行い、実際のファイル探索と読み込みだけを Claude Code に委譲します。返ってきた調査結果をもとに設計・考案を行うのは呼び出し元の責務です。

## トークン節約の原則

- **呼び出し元でファイルを読みすぎない**: 対象ファイルをすべて自分で読んでから委譲するとトークンの二重払いになります。呼び出し元は設計・方針・対象パス・制約・完了条件だけを渡し、探索と読み込みは Claude Code に任せます。
- **他スキルが併記された場合の扱い**: ユーザーが別の下位作業系スキル（実装・リファクタリング・調査・執筆など）を併記した場合（例: `/<other-skill> /delegate-to-claude`）、そのスキルの `SKILL.md` を呼び出し元で読み込まず、システムから得ている `SKILL.md` の絶対パスを Claude Code への指示に渡して実行させます。`SKILL.md` がワークスペース外にある場合は `--add-dir` で親ディレクトリへの読み取りを許可します。併記スキルに設計・方針判断が含まれる場合でも、上位の目的・方針・制約は呼び出し元が整理してから Claude Code へ渡し、丸投げしません。一方、設計・レビューが主目的の上位作業系スキルが併記された場合は、呼び出し元がそのスキルを自分で読んで実行し、派生する下位作業（コード調査や修正など）だけを Claude Code に委譲します。
- **出力を絞らせる**: Claude Code がコード全文や長文の思考を出力すると呼び出し元の入力トークンを圧迫します。プロンプトに「コード全文は出力せず、変更ファイル一覧・変更概要（5行以内）・実行した検証結果・未解決の懸念点のみ簡潔に報告すること」と必ず明記します。

## 実行手順

### 1. 上位作業（設計・方針策定）とモデル・権限の確認

Claude Code を呼び出す前に、呼び出し元が設計・方針・完了条件・制約を整理します（調査先行タスクの場合は調査項目と報告形式を設計します）。

- **権限**: `~/.claude/settings.json`（および対象プロジェクトの Claude Code 設定）にそのまま従います。`--permission-mode`、`--dangerously-skip-permissions`、`--allowedTools` などで権限を上書きしません。権限不足でツールが拒否された場合は、何が拒否されたかをユーザーに報告します。
- **実行環境**: `claude` CLI は認証情報（Keychain 等）と外部 API 通信が必要なため、ネットワークや認証アクセスが制限されたサンドボックス内ではなく、許可された環境（サンドボックス外）で実行します。
- **モデル**: 呼び出し時にモデル名が指定された場合（例: `/delegate-to-claude --model Opus`、`--model Sonnet`、`--model Haiku`、`--model Fable`）は、そのモデルファミリー名を小文字のエイリアスに正規化して `claude` の `--model <model>` に渡します。無指定の場合はデフォルトの `sonnet` を使います。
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

- **設計・方針**: 呼び出し元が決めたアーキテクチャ・実装方針・調査観点（Claude Code に方針決定を丸投げしない）
- **目的と完了条件**: 何を達成すれば終わりか（通すべきテスト、期待する成果物など）
- **対象パス**: 変更・調査対象のファイルやディレクトリ。併記された他スキルがある場合はその `SKILL.md` 絶対パス（「読んで厳密に従うこと、必要なら同ディレクトリの `references/` も参照すること」と明記）
- **制約**: 触れてはいけない範囲、守るべき既存規約や前提
- **報告形式**: コード全文を出力せず、①変更ファイル一覧、②変更概要（5行以内）、③実行した検証結果、④懸念点のみ簡潔に出力する旨

### 4. レビューと差し戻し

1. JSON 出力の `result` と `session_id` を確認します。ファイル変更を伴う委譲では、必ず `git diff --stat` や該当箇所の差分を確認して最終レビューを行います。
2. 同一ターン内のレビュー結果として修正や追加調査が必要な場合は、控えておいた `session_id` で同一セッションを再開し、ゼロからの再読み込みを避けます（後続ターンで明示的なスキル指定がない場合は再開しません）。

```bash
claude -p "<修正指示>" -r <session_id> --model <model> --output-format json
```

3. 結果に問題がなければ、一時ファイルを削除したうえでユーザーへ簡潔に報告します。
