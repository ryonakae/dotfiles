# スレッドの settle・archive

T3 Code の実装仕様（2026-10-30 確認時点）に基づく運用基準。settle・unsettle・archive・unarchive はユーザーの依頼があるときだけ `t3_thread_organize` で行う。依頼された作業を進めるために unsettle・unarchive が必要な場合は、実行前にユーザーへ確認する。

- **settle**: 完了した作業を Settled の棚へ移す。会話は継続できる。「片付けて」のように指定が曖昧なら settle を選ぶ。
- **archive**: サイドバーから外し、Settings → Archived へ移す。ユーザーが archive を明示したときだけ使う。archived のスレッドはメッセージを受け付けず、settle・unsettle・snooze・pin も拒否される（unarchive は archive の印だけを外し、settle・pin の状態は維持される）。

settle・archive のどちらでも PR の watch はすべて終了し、settled・archived 状態では新しい watch を始められない。そのため、watch を頼まれているスレッドは settle・archive しない。自動 settle は一定期間の非活動や PR の merge・close に応じてサーバーが行い、pin しても止まらない（unsettle したスレッドは新しい活動があるまで自動 settle されない）。

settle の前に次の副作用を確認し、支障があれば先にユーザーへ伝える。

- 未回答の async 質問は破棄され、入力待ちのターミナルは閉じる。
- worktree のスレッドではプロジェクトの `runOnSettle` スクリプトが走り、設定によっては後の cleanup で worktree が削除される。
- pin と snooze が外れる。

## 付随物を片付ける

settle・archive を頼まれたとき、またはプロジェクトの手順でスレッドを片付けるときは、このスレッドと子タスクが作った付随物も整理する。対象の子は、`t3_thread_list`（`includeSubagents: true`）で `parentThreadId` がこのスレッドのものと、会話に記録した `taskId`・`t3_thread_launch` のスレッドで特定する。

- **実行中の子タスク**: 不要になったものは `task_cancel` で止める。
- **子スレッド**: subagent の子スレッドは親の settle に連動して T3 が settle する。`t3_thread_launch` で作ったトップレベルスレッドは連動しないため、この作業のために作って役目を終えたものを親と同じ操作で settle・archive する。
- **ブランチ**: 子のブランチは `t3_worktree_list` に子の `threadId` を渡して調べる。呼び出し元の手順（`t3-merge` など）に個別の削除条件があればそれに従い、なければ PR の基点（PR がなければ既定ブランチ）へ取り込み済みのものをローカル・リモートから削除する。未取り込みのものは削除せず、名前と最後の commit を示して確認する。
- **worktree**: T3 の `storageCleanup` に任せ、手動では削除しない。
- **Simulator など**: このスレッドと子が作った端末だけを削除する。プロジェクトの手順やスクリプトがあればそれに従い、なければ作成時に記録した UDID で削除して、記録にない端末には触れない。

削除したものと、残したもの・その理由を報告する。
