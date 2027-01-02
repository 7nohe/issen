# issen

English: [README.md](README.md)

AI エージェントが書いた日本語 Markdown を、高速かつ決定論的に検証するための document harness です。

名は「一閃」。刃が一度きらめけば、文書に不要なものは落ちています。

- 形態素解析は [Lindera](https://github.com/lindera/lindera) と同梱の IPA 辞書による。単一バイナリで、外部プロセスやネットワークは不要
- ルールは `textlint-rule-preset-ja-technical-writing` からの移植。日本語文書 950 件のコーパスで、実装済みルールについて textlint の報告の 97.9% を再現する（preset 13.0.0 での実測。[COMPATIBILITY.ja.md](COMPATIBILITY.ja.md)）
- 出力は 3 種類。人向けのテキスト、エージェント向けの JSON、比較用の textlint 互換 JSON

## これは何で、何ではないか

textlint は自然言語一般のための pluggable なリンターです。プラットフォーム自体に日本語の要素はありません。ルールは npm パッケージとして選んで入れるもので、英語の文章向けのプリセットも同じように存在します。issen はそのプラットフォームの移植ではありません。`textlint-rule-preset-ja-technical-writing` という 1 つのプリセットのルールを再実装したものです。textlint の JSON を出すので、互いに diff できます。

したがってプラグイン機構はなく、npm の textlint ルールは読み込めません。英語の文章向けのルールや、誰かが先週公開したルールが必要なら、textlint を使ってください。issen が向くのは、エージェントのループが単一バイナリとミリ秒の起動、そして毎回同じ答えを求める場面です。131 KB の文書で約 0.01 秒、同じマシンの textlint 16.2.6（preset 13.0.0）は約 0.48 秒でした。同じファイルは textlint 15.8.0（preset 12.0.2）では約 3.3 秒かかっていたので、textlint 自体が 7 倍ほど速くなっています。issen はプリセットのうち 17 ルールを実装しています。

## インストール

Node.js 18 以降があれば、npm からインストールできます。環境に合ったビルド済みバイナリが入ります。プロジェクトに追加して `npx issen` で実行する場合は、次のとおりです。

```bash
npm install --save-dev @7nohe/issen
```

`PATH` から `issen` を直接実行したい場合は、グローバルに入れます。

```bash
npm install -g @7nohe/issen
```

npm 版のコマンドは Node.js を経由して起動するので、1 回の実行につき約 30 ms 余分にかかります。プログラムから繰り返し実行するときは、[バイナリを直接起動](npm/issen/README.md#calling-it-in-a-loop)できます。

Node.js がない環境では、[Releases](https://github.com/7nohe/issen/releases/latest) にある macOS、Linux、Windows 向けのビルド済みバイナリを使います。macOS と Linux では、下の表から `target` を選んで次を実行します。

```bash
version=v0.1.0
target=aarch64-apple-darwin
archive=issen-$version-$target.tar.gz

curl -fL --remote-name-all https://github.com/7nohe/issen/releases/download/$version/$archive \
  https://github.com/7nohe/issen/releases/download/$version/SHA256SUMS
grep "$archive" SHA256SUMS | shasum -a 256 -c && tar -xzf "$archive"
mkdir -p ~/.local/bin
install -m 755 "issen-$version-$target/issen" ~/.local/bin/
```

`shasum` がない Linux では、`shasum -a 256 -c` を `sha256sum -c` に置き換えてください。`~/.local/bin` の代わりに、`PATH` の通った任意のディレクトリを使えます。

| 環境 | `target` |
| --- | --- |
| macOS（Apple silicon） | `aarch64-apple-darwin` |
| macOS（Intel） | `x86_64-apple-darwin` |
| Linux x86_64（glibc 2.34 以降） | `x86_64-unknown-linux-gnu` |
| Linux aarch64（glibc 2.34 以降） | `aarch64-unknown-linux-gnu` |
| Linux x86_64（Alpine、または古い glibc） | `x86_64-unknown-linux-musl` |
| Linux aarch64（Alpine、または古い glibc） | `aarch64-unknown-linux-musl` |
| Windows x86_64 | `x86_64-pc-windows-msvc` |

glibc のバージョンは `ldd --version` で確認できます。Linux でどちらも動く環境なら glibc 版を選んでください。musl 版は大量のファイルを処理するときに遅くなります。

Windows では該当する `.zip` を展開し、`issen.exe` を `PATH` の通ったディレクトリに置きます。

macOS のバイナリはまだ署名していません。npm で入れたものと、上のように `curl` で取得したものはそのまま動きます。ブラウザでダウンロードしたものは macOS に止められるので、`xattr -d com.apple.quarantine issen` で隔離属性を外してください。

Rust 1.88 以降があれば、現在の `main` をソースからビルドすることもできます。

```bash
cargo install --locked --git https://github.com/7nohe/issen
```

IPA 辞書はバイナリに埋め込まれます。そのため約 50 MB になりますが、実行時に必要なものは他にありません。

## 使い方

```bash
issen README.md
cat generated.md | issen --stdin --format json
issen docs/*.md --format textlint
issen --fix docs/*.md
cat generated.md | issen --stdin --fix > fixed.md
issen --list-rules
```

`--format textlint` は textlint と同じ形の JSON を出します。両者の diff を取るときに使います。

`--fix` は修正を適用したあとに再 lint し、直すものがなくなるまで繰り返します。上限は 10 周で、残ったものを報告します。`--stdin` と併用すると、修正後の文書は stdout に、報告は stderr に出ます。

終了コードは `gate` 設定に従い、既定ではエラーが 1 件でもあれば 1 を返します。

### エージェントから使う

```text
文書を生成 → issen --stdin --fix --format json → 残った診断を読む → 書き直す → 再実行 → exit 0
```

診断は次の形です。文書 `# T\n\nﾃｽﾄです。\n` に対する出力です。

```json
{
  "rule": "no-hankaku-kana",
  "severity": "error",
  "message": "Disallow to use 半角カタカナ: \"ﾃｽﾄ\"",
  "line": 3,
  "column": 1,
  "endLine": 3,
  "endColumn": 4,
  "range": [5, 8],
  "fix": { "range": [5, 8], "text": "テスト" }
}
```

`range` は文書先頭からの UTF-16 コードユニットの組です。エージェントは構文解析をやり直さずに、その範囲を差し替えられます。

この単位は textlint の報告と同じで、LSP の既定でもあります。絵文字や BMP 外の漢字が入るまでは文字数と一致します。`sentence-length` も同じ単位で測ります。`countBy: codepoints` を指定すると、textlint と同様に文字数へ切り替わります。rule ID は textlint と同じ名前で固定です。

## 設定

`./issen.yml` があれば自動で読みます。オプションはプリセットにキー単位で重ねるため、severity だけを指定しても閾値は保たれます。

```yaml
rules:
  sentence-length: { max: 90 }
  no-exclamation-question-mark: false        # 無効化
  ja-no-weak-phrase: { severity: warning }   # 既定は error
  no-doubled-joshi: { min_interval: 1, allow: ["も"] }
  no-mix-dearu-desumasu:
    preferInBody: ですます
    preferInList: である

  # 文書バリデータ。設定したときだけ動く。
  required-headings: { headings: [概要, 前提条件] }
  forbidden: { patterns: ["絶対に成功します", "/必ず.*します/"] }   # /…/ は正規表現
  terminology:
    terms:
      - { preferred: GitHub, avoid: [Github, github] }             # --fix で置換

gate:
  fail-on: error      # error（既定）| warning | never
  max-warnings: 3     # 超えたら exit 1。--max-warnings で上書き
```

## ルール

表には全 20 ルールを載せています。内訳は、プリセットから移植した 17 ルール（既定で有効で、`--list-rules` に出るもの）と、文書検証 3 種です。このうち 12 のルールは日本語の形態素や表記を見るため、日本語の文書にだけ働きます。残りは言語を選びません。

| rule | 対象 | 日本語専用 | 形態素解析 |
| --- | --- | --- | --- |
| sentence-length | 1 文 100 文字以下 | | |
| max-comma | 1 文にコンマ 3 つまで | | |
| no-invalid-control-character | 制御文字 | | |
| no-zero-width-spaces | ゼロ幅スペース | | |
| no-exclamation-question-mark | 感嘆符と疑問符（全角と半角） | | |
| required-headings | 必須の見出し | | |
| forbidden | 禁止する表現 | | |
| terminology | 用語の表記ゆれ | | |
| max-ten | 1 文に読点 3 つまで（名詞に挟まれた読点は数えない） | あり | あり |
| max-kanji-continuous-len | 漢字の連続は 6 文字まで | あり | |
| no-mix-dearu-desumasu | 見出し・本文・箇条書きごとの文体統一 | あり | あり |
| ja-no-mixed-period | 段落末の句点 | あり | |
| no-double-negative-ja | 二重否定 | あり | あり |
| no-dropping-the-ra | ら抜き言葉 | あり | あり |
| no-doubled-conjunctive-particle-ga | 逆接の「が」の重複 | あり | あり |
| no-doubled-conjunction | 同じ接続詞の連続 | あり | あり |
| no-doubled-joshi | 同じ助詞の連続 | あり | あり |
| no-nfd | UTF8-MAC 濁点 | あり | |
| no-hankaku-kana | 半角カナ | あり | |
| ja-no-weak-phrase | 弱い表現（`かも`、`思う`、`思います`、`可能性を示唆している`） | あり | あり |

文書バリデータの `required-headings`、`forbidden`、`terminology` は、設定に名前を書くまで何もしません。

メッセージは textlint から取っていますが、完全一致ではありません。`ja-no-mixed-period` は textlint の末尾の助言を省きます。`no-doubled-joshi` は各助詞の直前の語を示しますが、textlint は示せない場合があります。互換 fixture が見るのは rule ID とオフセットで、文言は対象外です。

未移植は次の 6 つです。

- `ja-no-redundant-expression`
- `ja-no-abusage`
- `ja-no-successive-word`
- `ja-unnatural-alphabet`
- `no-unmatched-pair`
- `arabic-kanji-numbers`

### 日本語以外の文書

エンジン自体は日本語に縛られていませんが、既定値は日本語に合わせてあります。12 のルールは日本語の形態素や表記を読みます。`sentence-length` の 100 文字という上限も、日本語の書き方の慣習です。英語の文がこの上限を守ることはまずありません。日本語のルールを切り、上限を上げてください。

```yaml
rules:
  max-ten: false
  max-kanji-continuous-len: false
  no-mix-dearu-desumasu: false
  ja-no-mixed-period: false
  no-double-negative-ja: false
  no-dropping-the-ra: false
  no-doubled-conjunctive-particle-ga: false
  no-doubled-conjunction: false
  no-doubled-joshi: false
  no-nfd: false
  no-hankaku-kana: false
  ja-no-weak-phrase: false
  sentence-length: { max: 200 }
```

残るルールも役には立ちます。文の長さ、コンマの数、不可視文字、3 つの文書バリデータです。ただしプロジェクトの主眼ではなく、fixture も用意していません。

### textlint 側のツールと組み合わせる

`--format textlint` は `loc` や `fix` まで含めた本物の textlint 結果を出します。textlint の formatter がそのまま読めるので、CI 向けの出力を issen 側で用意する必要がありません。

```bash
issen --format textlint docs/*.md > result.json
node -e '
const { loadFormatter } = require("@textlint/linter-formatter");
loadFormatter({ formatterName: "github" })      // checkstyle、junit、stylish なども可
  .then(f => console.log(f.format(require("./result.json"))));
'
```

一方、textlint の *plugin* は使えません。plugin とは textlint に新しいファイル形式を教える processor です。`textlint-plugin-latex` や `textlint-plugin-review` が該当します。issen が読むのは Markdown だけです。npm で公開されたルールも同様に読み込めません。どちらかが必要なときは、同じファイルに textlint をかけ、速いループには issen を使ってください。

## textlint との既知の差

[COMPATIBILITY.ja.md](COMPATIBILITY.ja.md) に 950 件のコーパスでの実測と各差分の説明があります。要点は次のとおりです。

- preset 12.1.0 より前の textlint と比較するときは、`column` ではなく `index` を見ること。当時の `sentence-length` は自身の index と食い違う列を返していた。13.0.0 ではどちらも一致する
- `no-dropping-the-ra` の `来れる`・`見れる` では、textlint の位置が 1 文字ずれる。1 始まりの位置をそのまま index に使っているため。issen は実際の位置を返す
- Markdown パーサがインライン HTML・自動リンクで異なるため、一部のブロックの分類が変わる
- 基本多言語面の外の文字（絵文字や `𠮷` のような漢字）があると、形態素の列から位置を取る 5 つのルールで textlint の index が 1 文字ぶん手前にずれる。issen は一貫して UTF-16 で数える
- `sentence-length` と `max-comma` は、検出内容は同じで、その中のどの文字を指すかが違う
- `range` は一致した範囲全体を指す。textlint は位置だけを渡すルールで 1 コードユニットを返す。`max-kanji-continuous-len`、`no-dropping-the-ra`、`no-double-negative-ja` などが該当する

## 形態素解析バックエンド

ルールが見るのは IPADIC（MeCab）形式の 9 素性だけで、解析器そのものには依存しません。既定のバックエンドは Lindera と同梱の IPA 辞書で、`src/tokenizer.rs` の `Morphology` trait の実装として閉じ込めてあります。別の解析器を足すときは、同じ trait を実装して `backend-*` feature を追加します。Vibrato や MeCab バインディングが候補です。

Lindera はメジャーバージョンの更新が速いため、`Cargo.toml` で完全に固定しています。上げるときは `cargo test` を通してください。`tests/compat.rs` が textlint の実出力と比較します。

## 開発

```bash
cargo build --release
cargo test
cargo fmt --check && cargo clippy --all-targets
```

`tests/fixtures/*.md` と対になる `*.textlint.json` は textlint の実出力です。生成に使ったバージョンは `tests/textlint/package.json` に固定してあり、`tests/textlint/regenerate.sh` で再現できます。互換の基準を動かすときだけ実行し、差分を読んでください。`tests/compat.rs` は rule ID とオフセットの完全一致を要求します。上に挙げた差のうち 1 件だけは個別に列挙してあります。

CI は Linux・macOS・Windows でテストを回します。あわせてフォーマットと clippy を確認し、宣言した `rust-version` でビルドします。最後にこのリポジトリ自身の日本語ドキュメントを issen にかけます。

## バージョニング

issen はセマンティックバージョニングに従います。ただし他人の CI が出力に依存するリンターとして解釈しています。バージョン番号が保護するのは、コマンドライン・`issen.yml`・JSON 出力の 3 つです。0.x の間は Rust のライブラリ API を安定させません。

- マイナーリリースは、それまで通っていたビルドを落とすことがある。既定で有効なルールの追加や、`rust-version` の引き上げが該当する。0.x の間は、コマンドライン・設定・JSON 出力の互換性のない変更もマイナーリリースで行い、変更履歴に明記する
- パッチリリースはバグを直す。issen が誤った報告をしていた場合、その修正で報告内容が変わり、検出が増えることもある
- JSON 出力へのフィールド追加は破壊的変更ではない。削除や改名は破壊的変更である

検出内容の変化をすべて意図したアップグレードとして扱いたい場合は、CI でバージョンを完全に固定してください。変更は [CHANGELOG.md](CHANGELOG.md) に記録します。

## ライセンス

issen 自体は MIT です。`LICENSE` を見てください。

既定の feature でビルドしたバイナリは IPADIC 辞書を埋め込みます。この辞書の通知は再配布物に添える必要があります。`NOTICE` がその通知と、移植元ルールの帰属をまとめています。
