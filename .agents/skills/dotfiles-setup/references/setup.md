# エージェント向け運用条件

管理元ごとの変更・適用・復旧の詳細条件。編集と検証の基本規則はルートの `AGENTS.md`、ユーザー向けの実行コマンドは [初回セットアップ](../../../../docs/setup.md) と [日常操作](../../../../docs/usage.md) を参照する。

## 管理元と変更範囲

| 対象 | 定義場所・管理方法 |
|---|---|
| 通常 CLI / GUI / App Store アプリ | `brew/Brewfile.{default,private,work}`（標準 Homebrew Bundle） |
| 通常設定・自作スクリプト・自作スキル | `config/` と構成別 `mise.<name>.toml` の配置宣言 |
| 共通 runtime | `config/.config/mise/config.base.toml`（mise の exact 版固定） |
| 外部スキル・fish / Yazi plugin | 構成別 `mise.<name>.toml` の `[bootstrap.repos]` と配置宣言（fish は glob、他は明示選択） |
| macOS preferences | 構成別 `mise.<name>.toml` の defaults と `scripts/macos-settings.sh` |

- Bash / fish / mise / usage は Homebrew で管理する。mise 本体は更新可能だが、共通 runtime の固定バージョンは setup で変更しない。Intel 用 Homebrew は追加しない。
- アプリは標準 `brew bundle` で導入・更新し、`--no-upgrade` や自動 cleanup は使わない。そのため `Brewfile` から宣言を消しても導入済みアプリは残る。撤去は対象を個別に指定して行い、PostgreSQL のデータ・サービスや未宣言アプリへ波及させない。

## setup を変更するとき

- `scripts/dotfiles.sh` は Command Line Tools の `/usr/bin/python3` で動く前提を維持し、初回実行時に fish・mise・Homebrew の導入済みを要求しない。
- 未指定・未知・重複の構成名は変更前に拒否し、ユーザー指定順を維持する。不明な構成から `default` へ切り替えず、`private` 単独指定を共通設定・runtime 導入へ読み替えない。
- 対象 checkout と `-E` で構成を固定し、継承された `MISE_ENV` や別 cwd からの起動による追加構成・プロジェクト設定の混入を防ぐ。
- 確認プロンプトは「最初の全体承認」と「dry-run 後の配置承認」の 2 回とし、補助スクリプトを単独実行したときの確認も残す。
- 外部 source の初回取得前には clone 先がまだ存在しないため、full dry-run の事前成功を必須にしない。
- 一括の `mise upgrade`、サービスの自動停止・再開、Dock や端末の自動再起動、cleanup は setup に追加しない。macOS 設定の画面反映は完了時に Mac の再起動を案内し、setup の再実行を無変更の冪等操作とは説明しない。

## 実機へ適用するとき

### 事前承認と保全

- 秘密・権限・OS 設定・サービス・バックアップ・削除は、対象を示して実行直前にも承認を得る。編集や計画への同意だけで実機操作を行わない。
- setup は対象ユーザーの通常の対話端末で実行し、全体を `sudo` で起動しない。
- 保全は変更・衝突する対象だけに絞り、全アプリ停止、HOME 全量バックアップ、無関係な導入物の全件棚卸しは求めない。
- 未知のファイル・リンク、既存の backup、確認後に変わったファイルは上書きしない。秘密・認証・session・DB・管理外の兄弟要素は保持する。

### sudo 認証

- 承認後、最初の昇格直前に標準 `sudo` で認証し、昇格が必要な処理の間だけキャッシュを維持して、完了・エラー・割り込み時に維持処理を終了する。パスワード保存、`expect`、`sudoers` 変更、全体 root 実行は行わない。
- cask 導入などがキャッシュを失効させて更新に失敗した場合は、警告して維持処理を止め、setup 自体は続ける。実行中の `sudo` は通常どおり入力を求め、次の `sudo` 段階は最初の昇格時と同じ標準認証で再入力する。

### 失敗と復旧

ユーザーへの案内には [トラブル対応](../../../../docs/troubleshooting.md) を使う。

- 適用は非原子的なため、終了コード・失敗段階・完了済み段階・失敗段階内の部分変更を確認する。後続段階へ進まず、自動再試行・rollback は行わない。
- 配置だけ失敗した場合は成功済みのアプリ更新や repos 更新を繰り返さない。runtime 導入だけ失敗した場合は配置も繰り返さず、対象の install だけを再開する。
- 以前の状態へ戻すときは「symlink の所有解除」と「ファイル本文・アプリ・実行状態の復旧」を分ける。構成の再適用で全状態が戻るとは扱わない。

## mise の配置

- アプリ・設定ディレクトリ単位の `symlink-each` / Git manifest を使う。自作スキルは Codex の検出仕様に合わせてスキルディレクトリ単位の symlink とし、親ディレクトリ置換は追加しない。
- Karabiner は [公式仕様](https://karabiner-elements.pqrs.org/docs/manual/misc/configuration-file-path/) に従いディレクトリ全体を symlink とし、`apply` にサーバー再起動を組み込まない。
- `symlink-each` の配布対象は Git 追跡ファイルとし、`*.example`・秘密・実行時状態は含めない。`exclude` は配布不要物と別宣言の対象に限る。所有記録の欠落・不正時には配置先全体の走査が残るため、`exclude` で初回走査が止まると仮定せず、内部状態も手動生成しない。
- glob の source は `apply` 開始時に展開される。同じ `apply` で作るリンク先を source にすると 2 回目まで反映されないため使わない。bootstrap では repos 取得後に再展開されるため、clone 済み checkout は source に指定できる。
- manifest 内の追跡ファイル増減は `apply` で反映し、新規の配置先は宣言も更新する。
- 未知の実体・リンクが自動で拒否されるとは仮定せず、dry-run と人による確認を通す。アプリがリンクを通常ファイルへ置換した場合も、保持して確認する。

## 外部・自作スキル

更新手順は [外部スキルと plugin](../../../../docs/usage.md#外部スキルと-plugin-を更新する) を参照する。

- 外部スキルは `[bootstrap.repos]` で取得元・ブランチを宣言し、`[dotfiles]` で必要なものだけ明示配置する。同一 repository は共通 checkout を使い、専用 lock・独自 updater・`npx skills` は使わない。
- 新規スキルを自動追加せず、自作スキルが所有する宛先へ二重配置しない。また、repos 宣言の削除だけではローカル checkout を削除しない。
- 自作スキルの削除や `.disabled/` 移動では、宣言変更・移動の前に共通（`~/.agents/skills/`）と Claude（`~/.claude/skills/`）の両方を個別 `unapply` し、管理外の兄弟や Claude の `synced` を保持する。
- 自作スキル内は未追跡ファイルもディレクトリ symlink 経由で参照されるため、秘密・マシン固有値・実行時状態を置かない。

## shell・ランタイム・plugin

- 対話シェルは Homebrew fish と plugin 初期化を使い、`mise` / `zoxide` の二重 activation を避ける。非対話実行や `launchd` は明示 PATH と mise shims を使い、プロジェクトごとのバージョン選択と起動 cwd を維持する。Cua installer 等の既存 PATH 追加や `~/.local/bin`・universal PATH を一括削除・変更しない。
- 宣言済み方式と別の plugin manager を重ねない。fish plugin は `~/.local/share/fish-plugins/` を glob で全配置するため repos 宣言だけで足り、Yazi plugin は共通 checkout から使うものだけ明示配置する。
- 共通 runtime の exact pin、Ruby の `compile = true` とビルド依存を維持する。AWS CLI は `aqua:aws/aws-cli`（`symlink_bins = true`、同梱 Python 使用）で管理し、Homebrew へ重複宣言せず `~/.aws` を保持する。
- ツールのバージョン確認では「上流の最新版・パスの解決先・現在の使用バージョン・管理元の提供バージョン」を区別する。更新を実行したことと希望バージョンが動作することは別なので、更新後も希望バージョンに届かない場合は対応を相談する。

## T3 Code と macOS 設定

- **T3 Code**: provider 設定（Environment variables・Launch arguments）は画面から変更し（[アプリ別設定](../../../../docs/apps.md)、[環境変数の管理](../../../../docs/secrets.md) 参照）、Sensitive の値が `settings.json` に平文で書かれていないことを Git 差分で確認する。
- **macOS 設定**: mise の named keys で意味が変わる項目は raw defaults を使い、キー・値・型を一次資料で確認する。root の preferences には書かず、補完は小さな標準 CLI スクリプトに限り `apply` 確認を維持する。Dock の手動導入項目や TCC・認証許可は変更しない。適用前に対象だけ旧値・型・未設定状態を記録し、宣言を戻すだけで設定値が戻るとは扱わない。
