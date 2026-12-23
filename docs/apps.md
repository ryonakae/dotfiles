# アプリ別の設定

[README](../README.md) / アプリ別の設定

必要なアプリの項目だけを使う。

- [T3 Code](#t3-code)
- [Claude Code](#claude-code)
- [OpenCode](#opencode)
- [CuaDriver](#cuadriver)
- [Cua Spaces](#cua-spaces)
- [Unity CLI](#unity-cli)
- [Karabiner](#karabiner)
- [Hammerspoon](#hammerspoon)
- [macOS とその他のアプリ](#macos-とその他のアプリ)

## T3 Code

エージェントは T3 Code から起動する。worktree・ターミナル・通知も T3 Code の機能を使う。

設定（`~/.t3/userdata/settings.json`）は dotfiles で管理せず、Mac ごとに設定画面で合わせる。キーバインドは既定のまま使う。

新しいスレッドの権限モードは Auto を既定にしている（**Settings → General → New threads → Permissions**）。Claude は自動承認の分類器、Codex は workspace-write の sandbox と自動レビューで危険な操作を止める。

エージェントに渡す API キーは[環境変数の管理](secrets.md#t3-code-のエージェントに渡す)で登録する。

iOS Simulator の Device パネルとエージェントからの操作は全プロジェクトで有効にしている。一覧には一度起動したシミュレーターだけが出るので、新しく作った・入れ直した機種は先に DeviceHub（`open -a DeviceHub`。Xcode 27 に Simulator.app はない）か `xcrun simctl boot <UDID>` で起動する。

Zed は `zed` コマンドが PATH にあれば、T3 Code の「エディタで開く」に表示される。

## Claude Code

[Cua Spaces](#cua-spaces) を使う Mac だけで設定する。`cua` コマンドがない Mac で設定すると、MCP サーバーの起動エラーになる。

dotfiles 管理の MCP 定義 `~/.claude/mcp.json` を読ませるため、T3 Code の **Settings → Providers → Claude** の **Launch arguments** に `--mcp-config` と絶対パスを指定する。`~` は展開されない。

```text
--mcp-config /Users/USER/.claude/mcp.json
```

`USER` はユーザー名に置き換える。ターミナルから起動する場合も `claude --mcp-config ~/.claude/mcp.json` を使う。

## OpenCode

本体は Homebrew、グローバル設定は [config/.config/opencode/opencode.json](../config/.config/opencode/opencode.json) で管理する。`default` 構成で `~/.config/opencode/opencode.json` に配置する。既存リンクの本文変更は再配置不要。

OpenCode Zen の DeepSeek V4.1 Flash 1017（`opencode/deepseek-v4.1-flash`）を既定にする。`opencode auth login` で接続する。T3 Code のモデル一覧では、Zen と Nous Portal の両方で DeepSeek V4.1 Flash 1017 と GLM 5.3 Flash を選択できる。Gemini は Google provider（Google AI Pro の GDP クレジットを充当する Gemini API キー）の Gemini 4 Neon / Hydrogen だけを表示する。Antigravity はサブスク枠で使い、Nous Portal には Gemini を定義せず、Zen の Gemini は T3 Code 側で非表示にする。キーは各マシンで `opencode auth login google` を実行して登録する。モデル表示は `providerModelPreferences.opencode.hiddenModels` で調整する。

```fish
opencode models
opencode
```

### Nous Portal

[Nous Portal の API キー](https://portal.nousresearch.com/api-keys)を発行し、OpenCode の対話プロンプトに入力する。API キー経由の利用には従量課金のクレジットが適用される。[Nous Portal の課金仕様](https://portal.nousresearch.com/compare)

```fish
opencode auth login nous --method key
```

T3 Code では **Settings → Providers → OpenCode → Refresh provider status** を実行し、モデル一覧の **Nous Portal** からモデルを選択する。表示されない場合は、OpenCode で推論と一覧更新をせずに 30 秒待ち、再度更新する。[T3 Code の更新手順](https://github.com/pingdotgg/t3code/blob/v0.1.10/docs/user/providers-opencode.md#refresh-models-commands-and-skills)

## CuaDriver

本体は Homebrew 管理。初回のアクセシビリティ・画面収録の許可と daemon 起動は[公式 Quickstart](https://cua.ai/docs/cua-driver/quickstart)に従う。

## Cua Spaces

`cua` は Cua Spaces アプリ同梱の CLI を使う。アプリの「Install the Cua CLI」でシンボリックリンクとして導入し、アプリの更新に追従させる。`command -v cua` と `cua --version` で利用可能か確認する。アプリ本体の導入・認証は別途行い、`cua agents setup` によるスキル・MCP の自動配置は使わない。

Linux の Space は `cua spaces create ghcr.io/trycua/linux:24.04-slim --kind microvm` で作り、中で日本語環境を整える。

- イメージは翻訳ファイルを入れない設定のため、`/etc/dpkg/dpkg.cfg.d/excludes` から `/usr/share/locale/*/LC_MESSAGES/*.mo` の除外を外し、Xfce のパッケージを再インストールする。
- `fonts-noto-cjk`、`language-pack-ja`、`language-pack-gnome-ja` を入れ、`ja_JP.UTF-8` を生成して `/etc/default/locale` に設定し、タイムゾーンを `Asia/Tokyo` にする。
- デスクトップも cua 経由で起動したアプリも、イメージの `LANG=C.UTF-8` と `TZ=Etc/UTC` を引き継ぐ。デスクトップは `~/.config/xfce4/xinitrc` で `/etc/default/locale` と `TZ` を読み込んでから `/etc/xdg/xfce4/xinitrc` を実行し、Chromium は `/etc/chromium.d/` に `LANG`・`TZ` と `--accept-lang=ja,en-US` を設定する。
- Chromium のメニューは日本語リソースがないため英語のまま。サイトの表示言語は `--accept-lang` で日本語になる。
- イメージの Chromium ポリシー `/etc/chromium/policies/managed/cua.json` はパスワード保存を無効にしている。保存できるようにするため、`PasswordManagerEnabled` を削除する。保存したパスワードは Space を操作するエージェントも自動入力に使える。

`private` 構成では、Space の自動起動と relay への再登録を LaunchAgent で行う。[スクリプト](../config/.local/bin/cua-relay-keepalive.example)と [plist](../config/Library/LaunchAgents/com.ryonakae.cua-relay-keepalive.plist.example) の example を元に、Space ID、`cua spaces relay-register` が返す relay ID、ホームのパスを埋めた実ファイルを `~/.local/bin/`（実行権限付き）と `~/Library/LaunchAgents/` に置き、読み込む。

```fish
launchctl bootstrap gui/(id -u) ~/Library/LaunchAgents/com.ryonakae.cua-relay-keepalive.plist
```

Claude Code・OpenCode・Antigravity CLI の MCP 定義は dotfiles 管理。新規ファイルは[設定ファイルの配置](usage.md#設定ファイルを変更する)、公式 `cua-spaces` スキルは[外部 repos の更新と配置](usage.md#外部スキルと-plugin-を更新する)で反映する。

Codex の `~/.codex/config.toml` は管理外。MCP 定義もこの実ファイルで設定する。

Claude Code は [Launch arguments の `--mcp-config`](#claude-code) で `~/.claude/mcp.json` を読み込む。

反映後は各エージェントの MCP 一覧に `cua`、スキル一覧に `cua-spaces` があることを確認する。プロジェクト内でも既存の MCP・スキルが残っていることを確認する。

## Unity CLI

本体は `brew upgrade --cask unity-cli` で更新する。公式 installer や `unity self-update` は併用しない。Editor と追加モジュールはプロジェクトに必要な版を CLI / Hub で管理する。

`brew uninstall --zap unity-cli` は使わない。Hub のデータも削除対象になる。[公式の導入方法](https://docs.unity.com/en-us/unity-cli/use-unity-cli#install-with-a-package-manager)と[cask の削除対象](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/u/unity-cli.rb)を参照する。

## Karabiner

設定は `config/.config/karabiner/karabiner.json` を編集する。アプリ側の変更も Git 差分になる。

既存設定がある Mac は、配置前に必要な JSON を保全する。

ディレクトリの配置場所が変わった後は、[公式手順](https://karabiner-elements.pqrs.org/docs/manual/misc/configuration-file-path/)に従って `Karabiner-Console-User-Server` を一度再起動する。再起動までは新しい場所の変更が自動検知されない。

## Hammerspoon

設定は `config/.hammerspoon/init.lua` を編集する。トラックパッドの4本指クリックを `Cmd+W`、3本指クリックをミドルクリック、3本指の左スワイプを `Ctrl+Tab`、右スワイプを `Ctrl+Shift+Tab` に変える。その他のスワイプは macOS の defaults で設定し、[macOS の部分操作](usage.md#macos-設定を適用する)で反映する。

初回起動時に、システム設定の「プライバシーとセキュリティ > アクセシビリティ」で Hammerspoon を許可する。ログイン時の起動は Hammerspoon の Preferences で有効にする。

## macOS とその他のアプリ

mise 管理の設定を GUI で変えても、次の defaults apply で宣言値へ戻る。継続して変える設定は構成別 `mise.<name>.toml` と `scripts/macos-settings.sh` を編集し、[macOS の部分操作](usage.md#macos-設定を適用する)で反映する。

次の項目は自動復元されないため、必要なものだけ手動で準備する。

- Apple Account・iCloud・Touch ID、アクセシビリティ・画面収録・自動化などの許可
- Xcode の SDK / Simulator、署名証明書・provisioning profile、VPN 認証
- Docker の初期設定、volume
- 入力ソース、宣言外の標準ショートカット、アプリ別ショートカット、Karabiner 管理外のデバイス設定、宣言外の電源設定
- Dock に登録した Chrome 製アプリなどの実体
- `Dropbox/App` に保存した、Git 管理外のアプリ設定
