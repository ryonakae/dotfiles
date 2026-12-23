# Linked environment での別マシン作業

ツールの引数や基本的な接続手順は T3 Code の指示に従い、ここでは接続先の選定基準、遠隔委譲時に渡す情報、同期時の安全条件を定める。

## 接続先を選ぶ

- `t3_environment_links` でマシンの `label`、`environmentId`、`status`、`access` を確認し、名前だけで一意に決まらない場合は操作前に対象を確認する。
- 未登録・期限切れなら `t3_environment_link` を使う。既知の `environmentId` があれば渡し、URL はユーザーが提示したものだけを使う。接続要求が `pending` の間は通知を待ち、確認のための再 link は行わない。
- 登録済みでも `unreachable` なら `lastError` を確認して報告する。無断で再登録したり SSH などの別経路へ切り替えたりしない。
- 接続できることは作業全体の承認を意味しない。依頼範囲と接続先の権限を守り、権限不足を別の接続手段で回避しない。

## 接続先の環境で操作する

別マシンを T3 ツールで操作するときは `environmentId` を指定する。project・thread・device の ID とパスはマシンごとに異なるため、ローカルの値を流用せず接続先の `t3_project_list` などで確認する。

別マシンでのシェル・ファイル作業は、ローカルのシェル実行では届かないため、`delegate_task` の `target.environmentId`（プロジェクト指定時は接続先の `target.projectId` も）を指定して委譲する。provider・モデル・思考レベルは [既存の選定方針](../SKILL.md#サブエージェントのモデル思考レベル) と `orchestrator_capabilities` に従う。

## サブエージェントへ渡す内容

checkout、未コミット変更、絶対パス、導入済みツールはマシン間で共有されない（`isolation: "shared"` も接続先マシン内の共有であり、マシン間のファイル共有ではない）。[依頼と結果の確認](delegation.md#依頼と結果の確認) に加え、次を依頼文に明記する。

- 対象マシン、作業の目的、対象 repository・branch・commit
- 子自身がすでに接続先マシン上で直接実行されているため、linked environment ツールではなくローカルのシェル・ファイル操作を使うこと
- 調査・変更してよい範囲、禁止する操作、保持すべき未コミット変更
- 接続先で確認すべきパス・ツール・前提条件
- 完了条件、必要な検証、報告する HEAD・ファイル一致・残作業

必要な変更は commit・push など依頼で認められた方法で接続先へ渡し、秘密は依頼文に含めない。

## 完了を確認する

- 戻り値の `taskId` と `remoteChild` を保持する。`childThreadId` が `null` でも `remoteChild` に接続先の情報があればその値を使い、スレッドを読むときは `t3_thread_read` に `remoteChild.environmentId` と `remoteChild.threadId` を渡す。
- 子の実行終了だけで成功とせず、ローカルでの push 成功と接続先での取り込み・適用成功を分けて完了条件と照合する。

## 例：dotfiles のスキル本文を別 Mac へ同期する

既存スキルの本文だけを更新した場合の同期手順。配置宣言の変更や別プロジェクトの運用にはそのまま適用しない。

1. 元のマシンで対象変更を commit し、push の成功を確認してから、同期先へ目標 commit を渡す。
2. 接続先で repository の origin・branch・HEAD と未コミット変更を確認する。
3. fetch 後、目標 commit が現在の HEAD に含まれていれば何もしない。対象 branch 上で現在の HEAD が目標 commit の祖先なら `git merge --ff-only <目標commit>` で取り込む。
4. 未コミット変更との衝突、履歴の分岐、別 branch にいる場合は、自動 stash・reset・clean・force を行わず、無関係な変更を保持したまま止めて状態を報告する。
5. 対象ファイルが目標 commit と一致し、HOME 側の既存スキル参照からも同じ内容が読めることを確認する。想定と違う実体・リンクがあれば置換せず確認する。

本文の更新だけなら既存のディレクトリ symlink を通じて即時反映されるため、通常は setup や `mise apply` は不要。パッケージや外部 repository の更新、installer、サービス再起動を同期に混ぜない。
