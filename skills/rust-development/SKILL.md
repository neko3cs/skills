---
name: rust-development
description: Use before writing or changing any Rust code — load it at the start of the task, not after the first compile error. Applies whenever you write, modify, or fix `.rs` files or work in a Cargo project (a `Cargo.toml` is present), even if the request never says "Rust" (e.g. "このCLIにオプションを追加して" in a Rust repo), and for "Rustで実装して", "Rustのコードを修正して", "コンパイルエラーを直して", "クレートを追加して", "write this in Rust", "fix the borrow checker error". Prevents hallucinated crate APIs and non-idiomatic code by enforcing a cargo loop (check, clippy -D warnings, doc, test, fmt) until the change introduces no errors or warnings, and by reading the cached crate source instead of guessing.
license: MIT
---

# rust-development Skill

## 概要

Rust は他言語より学習データが少なく、AI が書くとクレート API のハルシネーションや他言語風の冗長なコード（不要な `.clone()` など）が出やすくなります。このスキルでは、推測ではなくコンパイラ・Clippy・実際のクレートのソースを根拠にしてコードを書きます。

## 大原則

- **自分の変更で出たエラーと警告がゼロになるまで完了しない。** ログを貼って終わりにせず、自分で直して再実行する。元からあったものには手を出さず、報告にとどめる。
- **API は推測しない。** 分からなければ、ローカルにあるクレートのソースか docs.rs を確認してから書く。
- **検証を通すためにコードの意図を曲げない。** ロジックの削除、`todo!()` / `unimplemented!()` への置き換え、テストの削除や弱体化、`#[allow(...)]` で警告を消すことは禁止。

## 1. 実装前の確認

1. `Cargo.toml` を読み、次を把握する。
   - `edition`（2021 / 2024 など）と `rust-version`。その Edition で使えない構文を書かない。
   - 既存の依存クレートと方針（例：エラー型は `anyhow` か `thiserror` か、非同期ランタイムは `tokio` か）。同じ役割のクレートを別に持ち込まない。
   - ワークスペースかどうか（`[workspace]`）。ワークスペースなら、以下の cargo コマンドに `--workspace` を付ける。
2. プロジェクト独自の設定を確認し、自分の好みより優先する。
   - `clippy.toml` / `.clippy.toml`、`rustfmt.toml` / `.rustfmt.toml`
   - `Cargo.toml` の `[lints]` / `[workspace.lints]`
   - CI の設定（`.github/workflows/` など）で cargo に渡しているオプション（`--all-features`、`--features <name>`、`--target` など）。検証ループでも同じオプションを付ける。付けないと、feature の内側にあるコードはチェックされない。
3. 実際に解決されたバージョンは `Cargo.lock` で確認する。`Cargo.toml` の `"1"` のような指定だけではマイナーバージョン間の API 差分が分からない。
4. 使う外部クレートの API に少しでも自信がなければ、書く前に「4. API の調べ方」で確認する。

### ツールチェーンの確認

`cargo clippy --version` と `cargo fmt --version` で、clippy と rustfmt が入っているか確認する。無ければ `rustup component add clippy rustfmt` で入れる。入れられない場合は、そのコマンドを飛ばさずにユーザーに報告して止まる。

### 基準線の記録

コードを変更する前に、検証ループのコマンドを一度実行して結果を記録する。ただし `cargo fmt` は整形せず、`cargo fmt --check` で確認だけする。

- 元からある警告・エラー・失敗しているテスト、`cargo fmt --check` で崩れている箇所を控えておく。これらは「3. 検証ループ」で直す対象にしない。
- そもそもビルドが通らない場合は、着手前にユーザーに報告して判断を仰ぐ。

## 2. 依存クレートの追加

- `Cargo.toml` を手で書き換えず、必ず `cargo add` を使う。バージョンと feature を正しく解決させるため。
  - 例：`cargo add serde --features derive`、`cargo add tokio --features full`、開発用は `cargo add --dev <crate>`
- 追加後、そのクレートの API を「4. API の調べ方」で確認してから使う。feature で有効になる API は、feature を付け忘れると存在しない扱いになる点に注意する。

## 3. 検証ループ

コードを新規作成・変更したら、完了報告の前に次を**この順で**実行します。Bash でも PowerShell でも同じコマンドで実行できます。

```shell
cargo check --all-targets                  # 型・所有権・存在しない API の早期検出
cargo clippy --all-targets -- -D warnings  # Rust らしい書き方への矯正（警告もエラー扱い）
cargo doc --no-deps                        # doc コメントの構文エラー・intra-doc link 切れの検出
cargo test                                 # ロジックの正しさの確認
cargo fmt                                  # 最後に標準フォーマットへ整形
```

- どれかでエラー・警告が出たら、直して**最初の `cargo check` からやり直す**。
- 自分の変更で出たエラー・警告・テストの失敗がゼロになったときだけ完了とする。
- 基準線の時点で元からあったものは、頼まれない限り直さない。直すと差分が膨らみ、何を変えたのか分からなくなる。完了報告で一覧にして伝える。
- 元から警告がある場合、`-D warnings` を付けるとそのクレートで止まり、それに依存するクレートがチェックされなくなる。そのときは `-D warnings` を外して実行し、基準線と比べて新しく増えた警告をすべて直す。
- 基準線で `cargo fmt --check` が通らなかった場合は、`cargo fmt` でプロジェクト全体を整形しない。変更したファイルだけを `rustfmt --edition <edition> <file>...` で整形する（`--edition` を省くと 2015 として扱われる）。
- `cargo doc` は依存クレートのドキュメント生成を避けるため、必ず `--no-deps` を付ける。
- テストが失敗したら、テストではなく実装を疑う。テストの期待値を変えてよいのは、仕様の誤りが明らかな場合だけで、その場合はユーザーに理由を報告する。

### 同じエラーが続くとき（推測の書き直しを止める）

同じコンパイルエラー（特に `no method named ...`、`cannot find ... in ...`、`mismatched types`、trait 境界を満たさないエラーなど、外部クレート由来のもの）が **2 回連続**したら、推測での書き直しを止め、次の手順に切り替えます。

1. `Cargo.lock` でそのクレートの実際のバージョンを確認する。
2. 「4. API の調べ方」でそのバージョンのソースを読み、正しいメソッド名・型・trait・必要な feature を特定する。
3. 特定した API に合わせて直す。

ソースを確認しても解決できない場合は、ループを続けずに、試したことと残っているエラーをユーザーに報告して判断を仰ぎます。

## 4. API の調べ方

優先順位は次のとおりです。

1. **ローカルキャッシュのソース（最優先）**：`Cargo.lock` と同じバージョンのソースが確実に手元にある。

   **Bash:**
   ```bash
   cargo fetch   # 未取得なら取得する
   ls "${CARGO_HOME:-$HOME/.cargo}"/registry/src/*/ | grep '^<crate>-'
   grep -rn "fn <method>" "${CARGO_HOME:-$HOME/.cargo}"/registry/src/*/<crate>-<version>/src
   ```

   **PowerShell:**
   ```powershell
   cargo fetch   # 未取得なら取得する
   $cargoHome = if ($env:CARGO_HOME) { $env:CARGO_HOME } else { Join-Path $HOME '.cargo' }
   Get-ChildItem (Join-Path $cargoHome 'registry/src/*/<crate>-*') -Directory | Select-Object -ExpandProperty Name
   Get-ChildItem (Join-Path $cargoHome 'registry/src/*/<crate>-<version>/src') -Recurse -Filter *.rs |
       Select-String 'fn <method>'
   ```
   - trait のメソッドは `pub fn` ではなく `fn` だけで定義されるため、`pub` を付けずに検索する。見つからなければ `impl .* for` や `pub trait` も検索する。
   - `#[cfg(feature = "...")]` で囲まれていないかも確認する。
   - `examples/` と `tests/` は実際の使い方の確認に役立つ。
2. **docs.rs**：バージョンを指定して見る（`https://docs.rs/<crate>/<version>/<crate>/`）。`latest` は使っているバージョンと違う可能性がある。

## 5. コードの書き方

### エラー処理

- テストコード（`#[cfg(test)]`）以外で `.unwrap()`、`.expect()`、`panic!()` を安易に使わない。`Result` を返し、`?` で伝播させる。
- エラー型はプロジェクトの方針に従う（アプリケーションなら `anyhow`、ライブラリなら `thiserror` が多い）。方針が無い場合はユーザーに確認する。
- 論理的に起こりえないことが明らかな箇所に限り `.expect("<なぜ失敗しないか>")` を使ってよい。理由のない `.unwrap()` は書かない。

### 所有権と借用

- コンパイルを通すためだけに `.clone()` を足さない。まず引数を参照（`&str`、`&[T]`、`&T`）で受けられないか、所有権を移動できないかを考える。
- 引数は所有権が要らなければ `String` ではなく `&str`、`Vec<T>` ではなく `&[T]` で受ける。
- `Rc<RefCell<_>>` / `Arc<Mutex<_>>` で借用エラーを回避する前に、データの持ち方を見直す。

### 警告の抑制

- `#[allow(...)]` で Clippy やコンパイラの警告を消さない。指摘の内容に従って直す。
- 誤検知などでどうしても抑制が必要な場合だけ、対象を最小の範囲に絞り、`#[expect(<lint>, reason = "<理由>")]` を使う（`rust-version` が 1.81 未満なら `#[allow]` に理由のコメントを添える）。抑制したことは完了報告に書く。

## 完了報告

完了時には次を報告します。

- 検証ループの各コマンドで、自分の変更によるエラー・警告・テストの失敗がゼロになったこと
- 基準線の時点から元々あって、直さずに残した警告・エラー・テストの失敗
- 追加したクレートとバージョン
- 警告を抑制した箇所があれば、その場所と理由
