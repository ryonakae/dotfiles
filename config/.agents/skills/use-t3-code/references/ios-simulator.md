# iOS Simulator

`device_list`・`device_open`・`device_screenshot` などの基本操作は T3 Code の指示に従い、ここでは worktree ごとの専用端末の用意、UDID による特定、並行操作の防止を定める。

## 端末の用意

- worktree ごとに `{機種名} ({リポジトリ名} / {ブランチ名})` の専用端末を使う（primary checkout も同じ形式で区別し、worktree のディレクトリ名は使わない）。T3 Code は worktree 作成直後に仮ブランチ `t3/<id>` を付け、十数秒後に正式名へ変えるため、ブランチ名が `t3/` で始まる間は作成を待つ。
- プロジェクトに専用端末の作成スクリプトや手順があればそれに従う。
- スクリプトがない場合だけ `xcrun simctl create` で作成し、直後に同じ UDID で `xcrun simctl boot` と `xcrun simctl shutdown` を 1 回だけ実行してから `device_open` で開く。T3 の Device Hub は `device.plist` に `lastUsedAt` または `lastBootedAt` がない作成直後の端末を一覧から除外するため、一覧へ登録する目的で行う例外手順であり、以降の起動・操作はすべて `device_open` と返されたコマンドで行う。

## 特定と並行操作の防止

- 端末は名前ではなく UDID で特定する。作成時の UDID を `git rev-parse --git-path` で得られる worktree の Git ディレクトリ内ファイルまたは作業記録に残し、ブランチ名が変わったら `xcrun simctl rename` で表示名を合わせる。他の worktree や他リポジトリの端末は代用しない。
- 同じ worktree の親・子エージェントは操作担当を交代し、1 台の端末を同時に操作しない。並行検証が必要な場合だけ、担当を識別できる専用端末を追加する。
- スレッドを片付けるときは [thread-lifecycle.md](thread-lifecycle.md#付随物を片付ける) の「付随物を片付ける」に従って削除する。

## 操作と検証

- `device_open` が返す `agentDevice.command` は端末とセッションに紐付いているため、`--udid` などの対象指定を足さずそのまま実行する。実行パスとセッションは開くたびに変わるため、文書やスクリプトに固定しない。
- Device パネルの接続中に `xcrun simctl shutdown`・`boot` を直接実行しない。映像だけが復帰し、パネルのタップが届かなくなることがある。再起動が必要なら、先に `device_close` を `shutdown: true` で実行する。テストなどで端末が停止・再起動した場合も、下の手順でつなぎ直す。
- UI 動作検証や `.ad` テストの配置・初期状態・実行方法は、対象アプリの既存規約を優先する。

## タップが効かないときの復旧

映像は動くのにパネルのタップが届かない場合や、`agent-device` が `no usable touchscreen HID service` を返す場合は、タップの再試行やパネルの開き直しを繰り返さず、端末ごと再起動する。端末を他のエージェントが操作していないことを確認してから行う。

1. `device_close` を `shutdown: true` で実行する。
2. `xcrun simctl bootstatus <UDID> -b` で起動し、完了を待つ。起動完了を待つための例外手順であり、以降の操作は `device_open` が返すコマンドで行う。
3. 12〜15 秒待ってから `device_open` でつなぎ直し、アプリを起動する。
4. `agent-device` でタップし、画面の変化を確認する。パネルの手動タップは入力経路が異なるため、これだけで復旧済みと報告せず、ユーザーに確認を依頼する。
