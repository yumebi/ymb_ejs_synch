# YMB EJS差分同期ツール

![スクリーンショット](docs/screenshot.png)

EJSで管理しているサイトをビルド・公開した後、クライアントが公開済みHTMLを直接編集してしまい、EJSソースとの間に差分が生まれてしまう問題に対応するツールです。

公開後のHTMLとEJSを再ビルドした結果を比較し、

- 静的な部分(テキスト・属性・タグ追加など)の変更 → 自動的にEJSソースへ反映
- 動的な部分(`<% %>`の式やinclude絡み)の変更 → 自動反映せず、レビュー用に提示

という形でEJS側へ差分を書き戻します。

## できること / できないこと

- 対応: EJSの静的リテラル部分のテキスト・属性・タグ構造の変更
- 対応: `<%- include path %>`(括弧無しのレガシー記法)を含むinclude展開
- 対応: 公開HTMLの取得元をローカルフォルダとURL(本番サーバー等)から選択可能。Basic認証にも対応
- 未対応: `for` / `forEach` などのループ構文(現状のテンプレートに存在しないため未実装)
- 未対応: SCSSのコンパイル後CSSからSCSSソースへの自動反映(変数・ネスト・mixinの解決により安全な自動反映が困難)

## 使い方(開発モードで起動)

必要なもの: [Rust](https://rustup.rs/)(stable)、[Node.js](https://nodejs.org/) 22 以上、Windows は WebView2(Windows 11 では標準で入っています)。

```bash
npm install
npm run dev
```

起動したら、

1. EJSソースルート、公開HTMLルートをそれぞれ選択します。一度入力したパスは記憶され、次回起動時に自動で復元されます
2. 公開HTMLの取得元は「ローカルフォルダ」と「URLから取得」を切り替えられます。URLモードではベースURL(例: `https://www.example.com/site`)を指定すると、本番サーバー上のHTMLを直接取得して比較できます。Basic認証がかかっている場合はID/パスワードを入力してください(パスワードは保存されません)
3. 対象サブディレクトリを指定(空欄で全体)
4. 「スキャン実行」
5. ページ一覧から確認したいページを選択します。一覧の幅はドラッグで調整でき、幅は記憶されます(ダブルクリックで既定幅にリセット)
6. 差分は追加=緑・削除=赤(取り消し線)の文字単位ハイライトで表示されるので、変更箇所を確認しながら適用できます
7. 自動反映可能な差分はページ単位で一括適用できるほか、ツールバーの「全ページ一括適用」で差分のある全ページの自動反映可能なパッチをまとめて適用できます。要レビューの差分は内容を確認して個別に適用します
8. パッチ適用時には自動的に `.bak` バックアップが作成され、適用後は該当ページが自動で再スキャンされて「公開HTMLと完全一致」または「残り差分N件」が表示されます。適用結果に問題があれば、バックアップからワンクリックで適用前の状態に復元できます
9. パッチカードの「エディタで開く」から、VSCodeで該当ファイル・該当行を直接開けます(`code -g` を使用。VSCode未導入の場合はフォルダ表示にフォールバックします)

## 技術スタック

| 用途 | ライブラリ/ツール |
|---|---|
| フレームワーク | [Tauri v2](https://v2.tauri.app/)(2.12 系)。画面は OS の WebView(Windows は WebView2、macOS は WKWebView) |
| ファイル・通信 | Rust(reqwest + rustls)。EJS・公開HTMLのフォルダは、選んだルートの中の相対パスでしか触れない。書き込みは、同じフォルダの一時ファイルに書いてから置き換える(途中で落ちても元のファイルが壊れない)。初回だけ `.bak` を残す |
| 走査・差分・パッチの手順 | JavaScript の ES モジュール(`renderer/core/`)。入出力は Rust のコマンドを呼ぶ形で、Node の単体テストでも動く |
| 差分計算 | [diff](https://github.com/kpdecker/jsdiff)(ビルド時に `renderer/vendor/` へ取り込む) |
| EJS の `<% %>` の実行 | 隔離した枠(専用の URI スキーム `ymbsandbox`、別の出所、通信なし、Tauri の機能に触れない)の中で実行。本体の画面には `eval` を許しません |
| 画面 | HTML / CSS / バニラ JavaScript(フレームワーク不使用) |
| ビルドツール | Tauri CLI(インストーラーは約 3MB。以前の Electron 版は約 100MB) |
| CI/CD | GitHub Actions(脆弱性検査は OSV-Scanner、依存の更新は Dependabot) |

## インストーラーのビルド

```bash
npm run build                 # 実行環境のOS向けのインストーラー(Windows は NSIS、macOS は dmg)
npx tauri icon build/icon.png # アイコンを作り直すとき(初回・アイコン変更時)
```

インストーラーは `src-tauri/target/release/bundle/` に出力されます。テストは `npm test`(JavaScript)と `cargo test --manifest-path src-tauri/Cargo.toml`(Rust)です。

## セキュリティと依存関係の更新

- **脆弱性の検査**: 依存ライブラリの既知の脆弱性を、[OSV-Scanner](https://google.github.io/osv-scanner/) で、push・プルリクエスト・毎週月曜(10:00 JST)に自動で検査します(`.github/workflows/osv-scanner.yml`)。見つかるとこのワークフローが失敗します(リリースのワークフローとは独立で、リリースは止めません)。
- **更新の提案**: [Dependabot](https://docs.github.com/ja/code-security/dependabot) が、毎週月曜に依存の更新をプルリクエストで提案します(`.github/dependabot.yml`)。公開から 14 日未満のバージョンは対象にしません(供給網攻撃への備え)。
- **npm の追加の備え**: `.npmrc` の `min-release-age=14` で、npm も公開から 14 日未満のバージョンを解決しません(Rust の依存は、Dependabot の基準と、手動の確認で守ります)。
- **緊急の修正**: 実際に影響のある脆弱性の修正など、緊急性が高いものは、14 日未満でもすぐに取り込みます。
- **失敗が残る場合**: 修正版がない、または上流（Tauri の内部依存の glib、zbus 系など。Linux 向けで、Windows のインストーラーには入りません）の更新待ちの検出と、メンテナンス終了の通知（chrono）は、`src-tauri/osv-scanner.toml` に理由と期限つきで書いて、無視しています。

## ダウンロード

[Releases](https://github.com/yumebi/ymb_ejs_synch/releases) からインストーラーをダウンロードしてください。

> **インストール時に警告が表示される場合があります。** このアプリは個人配布用で、コード署名(証明書による発行者署名)を行っていません。
> これは悪意のあるソフトという意味ではなく、署名コストをかけていない未署名アプリに対する標準的な警告です。
> - **Windows**: 「Windows によって PC が保護されました」(Microsoft Defender SmartScreen)と表示された場合、「詳細情報」→「実行」を選択してください。
> - **macOS**: 「開発元が未確認のため開けません」と表示された場合、Finderでアプリを右クリック(またはControl+クリック)→「開く」を選択してください。初回のみこの操作が必要です。

## ライセンス

[MIT License](LICENSE) © 2026 ymb
