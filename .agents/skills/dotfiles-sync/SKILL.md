---
name: dotfiles-sync
description: >-
  ryonakae/dotfiles の変更を commit・push し、T3 Code の Linked environment で接続された他の PC へ同期して
  HOME 側の反映まで確認する。
  「dotfiles を同期して」「コミットして push して他 PC にも反映して」などの依頼、
  またはルート AGENTS.md に従う T3 Code での commit・push 後の同期で使う。
  commit-only や同期不要の指定がある場合は使わない。
---

# dotfiles-sync

操作中の PC で `ryonakae/dotfiles` の変更をローカル反映・commit・push し、dotfiles を利用している他の Linked environment PC へ同期して HOME 側の参照まで確認する。

- commit / push の手順は [commit-push](../../../config/.agents/skills/commit-push/SKILL.md) に委譲し、ここでは重複定義しない。
- Linked environment の接続・遠隔委譲の基本規則は [linked-environments.md](../../../config/.agents/skills/use-t3-code/references/linked-environments.md) に従う。
- `commit-only` や同期不要の明示指定がある場合はそちらを優先し、他 PC への同期を行わない。

## 1. 操作中の PC で反映・commit・push

1. 新規スキルや新規配置ファイルの追加を含む場合は、対象パスだけを絞って `mise -E default dotfiles apply --dry-run <対象...>` で確認してから `mise -E default dotfiles apply --yes <対象...>` でローカルの HOME 側へ反映する（`--force` は使わない）。既存ファイルの本文編集のみなら symlink 経由で即時反映されるため不要。
2. [commit-push](../../../config/.agents/skills/commit-push/SKILL.md) の手順で commit と push を実行する。
3. push の成功を確認し、同期対象とする **目標 commit SHA**・対象ブランチ・変更ファイル一覧・変更種別（本文編集のみ / 新規配置あり / 削除・移行・パッケージ更新あり）を確定する。

## 2. 同期先 PC を特定して委譲

1. `t3_environment_links` で接続済みの別マシンを確認する。`unreachable` のマシンは無断で再登録や SSH 切り替えをせず、未完了として報告対象に残す。
2. 対象マシンの `t3_project_list` 等で dotfiles リポジトリの `projectId` とパスを確認し、`delegate_task`（`target.environmentId`・`target.projectId` を指定）で同期を委譲する。
3. 依頼文には [linked-environments.md](../../../config/.agents/skills/use-t3-code/references/linked-environments.md) の必須項目に加え、目標 commit SHA、対象ブランチ、変更ファイル一覧、変更種別、および下記「3. 同期先 PC での手順」を明記する。

## 3. 同期先 PC での手順

1. リポジトリの `origin`・現在ブランチ・`HEAD`・`git status --short` を確認する。
2. 先に目標 commit がすでにローカルに存在して `HEAD` に含まれているか（`git merge-base --is-ancestor <目標commit> HEAD`）を確認する。
   - すでに含まれていれば `git fetch`・マージは不要のため次へ進む（T3 Code の `autoPull` で取り込み済みの環境で不要な fetch を避ける）。
   - 未到達なら `git fetch origin` を実行し、対象ブランチ上で `HEAD` が目標 commit の祖先かつ作業ツリーが衝突しない場合のみ `git merge --ff-only <目標commit>` で取り込む。
   - 未コミット変更との衝突、履歴の分岐、別ブランチにいる場合は、自動 stash・reset・clean・force を行わず、既存変更を保持したまま停止して状態を報告する。
3. 変更種別に応じて HOME 側へ反映する。
   - **本文編集のみ**: 既存 symlink 経由で即時反映されるため `mise apply` は実行しない。
   - **新規スキル・新規配置の追加（`mise.default.toml` の既存 glob 対象など）**: 対象パスだけに絞って `mise -E default dotfiles apply --dry-run <対象...>` で未知の実体との衝突がないことを確認し、問題なければ `mise -E default dotfiles apply --yes <対象...>` で反映する（`--force` は使わない）。衝突や未知の実体があれば置換せず停止して報告する。
   - **削除・移動・設定移行・外部 repos / Homebrew / macOS 設定の変更**: 自動適用せず、リポジトリ取り込み結果と残る手動・確認事項を報告して停止する。
4. 対象ファイルが目標 commit と一致すること、および HOME 側の参照（`~/.agents/skills/`、`~/.claude/skills/`、`~/.gemini/config/skills/` 等）から期待どおり読めることを確認し、`HEAD`・適用結果・未確認事項を返す。

## 4. 完了報告

全 PC の結果をまとめて報告する。

- 元の PC: commit SHA、push 結果、ローカル HOME 反映結果
- 各同期先 PC: 接続状態、同期後 `HEAD`、HOME 反映と参照確認の結果
- 未完了の PC がある場合: 停止理由（接続不能、未コミット衝突、分岐、衝突する実体、要設定移行など）と再開条件
