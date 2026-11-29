# トラブル対応

[README](../README.md) / トラブル対応

失敗した段階とエラーを確認してから再開する。

| 症状 | 読む場所 |
|---|---|
| Xcode・App Store の認証で止まる | [Xcode・App Store](#xcodeapp-store) |
| 権限不足・Homebrew・macOS 設定の失敗 | [setup の失敗](#setup-が失敗する) |
| 適用は成功したが、設定が配置されない | [設定配置だけ再開](#設定配置だけ再開する) |
| 設定配置後の `mise install` が失敗する | [ランタイム導入だけ再開](#ランタイム導入だけ再開する) |
| fish が起動しない | [fish](#fish-に切り替わらない) |
| インストールした版が選ばれない | [バージョンの確認](#期待したバージョンが使われない) |

## Xcode・App Store

- ライセンス未同意：Xcode を開いて同意・初期設定を済ませる。
- Command Line Tools 未導入：`xcode-select --install` で導入する。これだけでは Xcode のライセンス同意は済まない。
- mas が進まない：App Store を開き、サインイン・利用規約・購入確認の画面を確認する。
- 購入パスワードが何度も出る：システム設定の「Apple Account → メディアと購入」で、要求頻度を任意で調整する。

原因を解消し、現在の処理が終了してから再開する。

## setup が失敗する

ログの `Setup stopped at` と `Completed`、終了コードを確認する。原因を解消してから、標準コマンドで必要な部分だけ再開する。

| エラー | 対処 |
|---|---|
| `Could not write domain com.apple.universalaccess` | 実行元アプリの[フルディスクアクセス](setup.md#2-ターミナルにフルディスクアクセスを許可する)を確認し、端末を開き直す |
| `brew bundle` の失敗 | 失敗した formula / cask と理由を確認する。無効化された cask は Brewfile を直し、失敗した構成だけ `brew bundle` を再開する |
| repos の dirty / origin 不一致 | 対象 checkout の変更と取得元を確認する |
| macOS / 電源設定の失敗 | 変更済みの対象キー・構成を確認し、[macOS の部分操作](usage.md#macos-設定を適用する)を使う |
| その他の衝突 | 該当ファイル・リンク・変更済み範囲を確認する |

## 設定配置だけ再開する

選択したアプリ・repos の準備が済み、mise の配置が未完了の場合に使う。外部の配置元がまだなければ、先に[repos の取得・更新](usage.md#外部スキルと-plugin-を更新する)を行う。

衝突や timeout の原因を解消してから通常端末で進める。以下は家用の例。ルートと選択構成の宣言を確認して、それらだけを trust する。同じ内容を trust 済みなら不要。

```fish
/opt/homebrew/bin/mise trust ~/dotfiles/mise.toml
/opt/homebrew/bin/mise trust ~/dotfiles/mise.default.toml
/opt/homebrew/bin/mise trust ~/dotfiles/mise.private.toml
/usr/bin/python3 -c 'import os, subprocess; subprocess.run(["/opt/homebrew/bin/mise", "-C", os.path.expanduser("~/dotfiles"), "-E", "default,private", "dot", "apply", "--dry-run"], timeout=60, check=True)'
```

60秒以内に成功し、配置予定に不明な実体・別リンクがなければ適用する。

```fish
/opt/homebrew/bin/mise -C ~/dotfiles -E default,private dot apply
ls -l ~/.config/fish/config.fish ~/.config/mise/config.toml
```

リンク先が `~/dotfiles/config/` の正本なら配置完了。必要なら[ランタイム導入](#ランタイム導入だけ再開する)へ進む。

## ランタイム導入だけ再開する

setup の `Completed` に `link verification` があり、共通 runtime 導入で失敗した場合に使う。ダウンロードやコンパイルのエラーを解消してから、通常端末で必要な runtime を指定する。

```fish
env MISE_ENV= /opt/homebrew/bin/mise -C ~ install node python ruby bun aqua:aws/aws-cli
```

設定済みの版を導入する。setup 時と同じ `MISE_DATA_DIR` を使い、カスタム指定がある場合は保持する。成功しても後続の macOS 設定は未実施なので、次の手順へ進む。

### runtime 復旧後の残りを完了する

`Completed` を確認し、未完了の段階だけを順に実行する。

[macOS の部分操作](usage.md#macos-設定を適用する)で、当初選択した構成の defaults と電源設定を完了する。`default` を選択していた場合は、ログインシェルも `mise -C ~/dotfiles -E default bootstrap user apply` で変更する。

残りの段階が完了してから、[初回セットアップの再起動以降](setup.md#6-mac-を再起動する)へ戻る。

## fish に切り替わらない

setup のログインシェル変更が失敗した場合は、`/opt/homebrew/bin/fish` の導入と `/etc/shells` の登録を確認し、`mise -C ~/dotfiles -E default bootstrap user apply` を再実行する。

変更後も zsh が開く場合は、端末アプリの起動設定を「デフォルトのログインシェル」にする。独自の起動コマンドが設定されていると `chsh` だけでは変わらない。

## 期待したバージョンが使われない

`type -a` と対象の version 表示で、実行先を確認する。

- Homebrew：formula / cask の提供版と実際の解決先を確認する。
- mise：共通設定の exact pin と `mise which` を確認する。

## 会社が管理するアプリをスキップする

この Mac の `brew --prefix` 配下の `etc/homebrew/brew.env` に、除外する cask 名を設定する。Zoom の例：

```text
HOMEBREW_BUNDLE_CASK_SKIP=zoom
```

既存ファイルと除外名を保持し、複数名は空白区切りにする。
