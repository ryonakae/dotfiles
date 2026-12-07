---
name: commit-push
description: >-
  変更を安全に stage し、作業テーマ単位の atomic commit にまとめ、必要なら push する。
  ユーザーが commit-push の実行を明示したとき、「コミットして」「コミットして push して」「commit-only で」のように
  commit 実行を明示的に頼んだとき、または他のスキルから手順の正本として参照されたときに使う。
  作業完了に伴う暗黙の commit、push だけの依頼、方法の相談や説明には使わない。
---

# commit-push

対象の特定 → ドキュメント更新（[doc-updater](../doc-updater/SKILL.md)）→ 作業テーマ単位の分割 → commit 作成 → 必要な場合の push を順に行う。コミットメッセージの runtime 別ルールは [references/commit-message-profiles.md](references/commit-message-profiles.md) を参照する。

## 起動と範囲

- **既定の範囲**: `commit-only` や「push 不要」の指定がなければ commit + push を行い、指定があれば commit だけで終える。
- **他スキルからの呼び出し**: `implement` や `t3-merge` から `commit-only` として参照された場合は commit だけを行う。push は呼び出し元が担う。
- **対象外の依頼**: push だけの依頼ではこのスキルを使わず通常の push で対応する。commit 対象や実行可否が曖昧な場合は、commit も push もせず確認する。

## 基本原則

- **index はユーザーの意思表示として扱う**: セッション外の staged 変更にはユーザーの意図がある可能性が高いため、勝手に unstage しない。unstage / restage してよいのは、今回の対象と確定した範囲のコミット分割に限る。
- **計画してから stage する**: 対象決定・混在確認・分割計画がすべて終わるまで `git add` を実行しない。先に仮 stage してから検査する手順は採らない。
- **作業テーマ単位の atomic commit**: 同じテーマの完了に必要な実装・テスト・docs・設定変更は 1 コミットにまとめ、独立して review / revert できる別テーマの変更は分ける。

## ステップ1: 状態と差分を把握する

1. `git status --short` で作業ツリーと index を確認し、変更がなければ終了する。
2. `git diff --cached` と `git diff` の両方を読み、staged / unstaged / untracked のどこに何があるか把握する。untracked が対象候補なら本文も確認する。
3. 会話とツール履歴から、このセッション内で自分が実際に作成・編集・削除したファイル集合（**セッション変更セット**）を特定する。読んだだけのファイルや変更事実を確認できないパスは含めない。

## ステップ2: 対象を決める

ユーザーや別プロセスの変更を巻き込まないよう、次の表で今回の対象候補を決める。「確認して停止」に該当する場合は stage せず末尾の形式でユーザーへ確認する。

| セッション変更セット | 作業ツリー・index の状態 | 扱い |
|---|---|---|
| あり | 対象外の staged 変更なし | セッション変更セットだけを対象候補にする。対象外の unstaged は残す |
| あり | 対象外の staged 変更あり | **確認して停止**（既存 staged を勝手に外さず、混入も防ぐため） |
| なし（専用セッション等） | staged と unstaged が混在 | **確認して停止**（全変更か staged のみかを確認する） |
| なし（専用セッション等） | 混在なし | staged のみなら staged、unstaged / untracked のみなら全変更を対象候補にする |
| いずれの場合も | 1 ファイル内に対象変更と対象外変更が混在 | **確認して停止**。path 単位の stage も推測による hunk 分割もしない |

## ステップ3: ドキュメントを更新する

ステップ2で決めた対象全体に対して **1 回だけ**実行する。コミット単位ごとには繰り返さない。

1. [doc-updater](../doc-updater/SKILL.md) を読んで inline で実行する。対象ファイル一覧（rename の旧・新パス、削除パスを含む）と、セッション中の失敗・修正から残すべき学びがあれば渡し、更新要否の判定は `doc-updater` に任せる。
2. 更新されたドキュメントを今回の対象候補へ加える。stage はステップ5で行う。
3. 更新差分を確認し、対象と無関係なドキュメントまで書き換わっている場合だけ確認して停止する。文面や細かな粒度の好みでは止めない。

## ステップ4: コミット計画を作る

1. 差分と会話の流れから、対象候補を作業テーマ単位へ分ける。
   - 同じ依頼・作業目的・会話の区切りに属し、実装・テスト・docs・設定が一体で完結するものは **1 コミット**にまとめる。ファイル種別や commit type だけで細分化しない。ステップ3で更新されたドキュメントは起因となったテーマ（複数テーマにまたがる場合は主たるテーマ）へ割り当てる。
   - 無関係な修正や、片方だけ revert しても意味が成立する別テーマは複数コミットに分ける。独立性が明らかな場合だけ自動分割し、迷う場合は分割案を示して確認して停止する。
2. 各コミット単位で stage する path を確定する。同一ファイルの hunk 分割が必要なら確認して停止する。

## ステップ5: コミット単位ごとに stage する

1. 次に作る 1 コミット分だけを stage する。対象候補に既存の staged 変更が含まれている場合は、対象候補の path だけを `git restore --staged -- <target-paths...>` でいったん外し、今回のコミット単位を `git add -A -- <commit-paths...>` で stage する。
2. `git diff --cached --name-only` と `git diff --cached` を確認し、今回の 1 コミット分だけが stage され、対象外ファイルの混入や同一ファイル内の対象外変更がないことを確かめる。混入があれば commit せず確認して停止する。

## ステップ6: メッセージ作成と commit

1. [references/commit-message-profiles.md](references/commit-message-profiles.md) を読み、profile と付与する trailer を決める。
2. `git diff --cached` の最終差分から Conventional Commits 形式（`<type>(<scope>): <subject>`）でメッセージを作る。
   - `type`: `feat|fix|docs|refactor|perf|test|build|ci|chore`
   - `scope` は明確な場合のみ付け、`subject` 末尾に句点は付けない
   - `body` は必要な場合のみ添える
   - profile の subject / body 追加ルールに従い、解決した trailer だけを付ける
3. `git commit -m "..."`（`body` や trailer がある場合は複数の `-m`）でコミットし、`git status --short` を確認する。残りのコミット単位があればステップ5〜6を繰り返す。

## ステップ7: push

- `commit-only`（または push 不要）が指定されている場合は push せず、作成した commit と push 未実行である旨を報告して終える。
- 指定がなければ `git push` を実行する。remote に未取り込みの commit があり non-fast-forward で拒否された場合は、未 push の local commit は公開前で remote の先頭へ載せ直しても他者の履歴を壊さないため、確認せず `git pull --rebase --autostash` を行ってから `git push` を 1 回だけ再試行する。
- rebase が conflict で止まった場合は `git rebase --abort` で元の状態へ戻し、競合ファイルと次の対応案を伝えて終える。その他の理由で push が失敗した場合も、エラーの要点と次の対応案を伝えて終える。

## 安全上の制約と確認形式

- `git reset`、`git clean`、`git push --force` などの破壊的操作は行わない。`rebase` はステップ7の non-fast-forward 再試行に限る。
- 対話プロンプトで止まるコマンドは避け、確認が必要な場合は次の 4 点を簡潔に示して停止する。
  - 確認が必要な理由
  - 対象ファイル
  - 推奨する扱い（例: 全変更を対象 / staged のみ / A と B に分割 / 1 コミットに統合 / 既存 staged を維持して停止）
  - 代替案
