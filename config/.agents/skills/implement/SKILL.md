---
name: implement
description: >-
  確定した要件を実装し、検証、atomic commit、独立レビュー、計画アーカイブ、最終 push までを一貫して行う。
  ユーザーが implement スキルの実行を明示したとき、「この Plan を実装して」のように承認済み Plan の実行を指示したとき、
  または「計画を作らずそのまま実装して」と明示したときに使う。
  一般的な小規模修正、要件・設計が未確定の依頼、調査、レビュー、計画作成・説明だけには使わない。
compatibility: Git リポジトリと、tdd・commit-push スキル、独立した reviewer を起動できる実行環境を前提とする。
---

# Implement

確定した要件を、検証と独立レビューを通過した状態で remote へ反映する。テスト駆動の進め方は `tdd`、staging・commit・文書更新は [commit-push](../commit-push/SKILL.md) に委譲し、このスキルは実行順序、承認範囲、reviewer との契約、停止条件、完了報告を定める。

## 原則

- **commit は成果物ごとに local で積み、push は最後に 1 回行う。** 途中で push すると、レビューで直すべき commit が公開済みになって取り消せず、修正 commit が積み重なって履歴が汚れる。
- **修正が効いていなければ、自動修正を重ねずユーザーに確認する。** 直したはずの指摘が残る、新たな重大問題が出る、同じ不変条件への指摘が形を変えて繰り返される状態は、今のアプローチが噛み合っていない証拠であり、自動修正を続けても手戻りが増える。
- **修正サイクルで新しい設計を足さない。** レビュー対応の圧力の下で場当たり的に足した設計は誰も検証していない。解消に新しい設計判断が要る指摘は、仕様・設計の論点として止めて確認する。
- **reviewer の重要度判定は Requirements と照合して採否を決める。** 計画にない互換性や設計の好みをそのまま受け入れると、未合意の作業が膨らむ。
- **仕様や変更の所有権が不確定なら、編集や push の前に止める。** 推測で進めた作業はそのまま手戻りになる。

## 承認範囲

このスキルの起動は次の操作への承認として扱う。

- 検証済みの成果物単位で local atomic commit を作ること
- スコープ内の `blocking/high` を修正して correction commit を作ること（前の修正が収束していない場合を除く）
- 全ゲート通過後、Plan mode の archive commit を含む commit 列を current branch へ 1 回 push すること

force push、amend、rebase、squash、履歴の書き換え、破壊的な削除、要件外の変更、ユーザーや別プロセスの変更の取り込み、feature branch の作成は承認に含まれない。default branch 上でも同じゲートを適用する。

## 開始モード

ユーザーが選んだ経路に従い、変更規模を理由にエージェント判断で計画を省略しない。

- **Plan mode**: 対象 Plan は (1) ユーザー指定パス、(2) 現在の会話で作成・選択した Plan、(3) `docs/plans/` 直下に未アーカイブが 1 件だけある場合のそのファイル、の順で特定し、複数候補があれば確認する。Plan に記載された要件、決定事項、対象外、公開契約、Tasks、検証方法を実装仕様とする。見出しの分け方は問わず、省略された任意の節や対応表を実装前に補う必要はない。
- **Direct mode**: ユーザーが計画を作らず実装すると明示した場合。会話、`dig` の合意、ユーザーの完了条件を実装仕様とする。計画ファイルや進捗専用の文書は作らず、アーカイブも行わない。途中で複数領域への波及や新しい設計判断が判明したら停止して `plan` を提案する。

## 着手前の確認（Preflight）

編集を始める前に次を確認する。

1. 対象ファイルに適用される `AGENTS.md` などの指示。
2. Plan 全体、または Direct mode の決定事項・対象外・契約。
3. `git status --short`、`git diff --cached`、`git diff`。ここでは編集を始めてよいかだけを確認し、staging 方法は `commit-push` に委ねる。既存の staged 変更がある場合や、unstaged / untracked が編集対象と重なる場合は開始せず確認する。重ならない無関係な変更はそのまま残し、commit 対象から外す。
4. upstream、ahead/behind、push 対象範囲。upstream が未設定・曖昧、diverged、または開始前から未 push commit がある場合は、無関係な commit を一緒に push しないよう先に確認する。
5. review 用の base commit を記録する。Plan mode では Plan の `Tasks`（独立した進捗欄があればそちら）、Direct mode では会話に控え、独立レビューの入力と完了報告に使う。
6. 必須 validation が remote CI やデプロイ環境でしか実行できず、扱いが未合意なら編集前に確認する。

## 成果物ごとの実装

Plan の Task、または Direct mode のレビュー可能な成果物単位ごとに繰り返す。原則 1 Task = 1 commit とし、大きすぎる場合は分割、不可分な隣接 Task は統合してよい。

1. **実装と検証**: 自動テストで観測できる振る舞いは `tdd` を読み、Red → Green を vertical slice ごとに進める。合意済みの test seam は確認済みとして扱い、seam の選択が公開 interface やテスト範囲を変える場合は確認する。文書・設定・生成物には Red を強制せず、構文検査や差分比較など最も近い検証を使う。
2. **self-review**: 同じ context で要件適合、スコープ逸脱、明白な欠陥、テスト漏れを見直し、必要な refactor をここで行う。独立レビューへ整理前のコードを持ち込むと、reviewer の注意が要件適合から逸れる。
3. **focused validation**: 成果物に最も近い検証を 1 回実行し、入力が変わっていない成功済み検証は再実行しない。小規模な成果物では self-review と focused validation をまとめて行ってよい。
4. **Plan の更新（Plan mode）**: 変更ファイル、判断に影響する軽微な差分、validation 結果だけを該当 Task に反映し、チェック状態を更新する。`Requirements`、`Out of Scope`、`Contract` はユーザー承認なしに変更しない。
5. **local commit**: [commit-push](../commit-push/SKILL.md) の `commit-only` を使い、この成果物、`commit-push` が `doc-updater` 経由で更新した文書、Plan 更新だけを local atomic commit にする。実装・focused validation の完了と独立レビューの完了は区別して記録する。
6. **段階的な独立レビュー**: 機能の一区切りやコンポーネント間の契約が成立したまとまりで独立レビューへ出す。小さな関連 commit はまとめてよく、全実装完了まで先送りしない。

Direct mode には Plan の進捗欄がないため、成果物が複数あって順序や完了状態を追う必要があれば todo を使う。進捗記録だけの文書は作らない。

## 独立レビュー

対象単位の focused validation と local commit を終え、実装由来の residue（一時ファイル、デバッグ出力、未追跡の生成物、commit 漏れの変更）がないことを確認してから、対象の base/head を固定して reviewer へ渡す。

- **必須範囲**: Plan mode では必須。Direct mode でも、実行されるコード・設定・スクリプトや契約・運用手順を含む変更では必須とし、省略できるのは非実行の prose / comment のみの変更に限る。事前 validation と residue 確認はどちらのモードでも省略しない。
- **実行方式**: 非同期委譲が使える環境では原則それを使い、レビュー対象や検証環境と競合しない範囲で後続作業や全体 build/test を並行してよい。非同期に対応しない環境では、同じレビュー単位と依存関係を保って順次実行する。結果に依存する工程へ進む前に指摘を確認・反映し、未レビューの契約に依存する実装は積み上げない。レビュー中の対象は不用意に変更せず、後続変更が対象へ波及した場合はその差分と影響経路を追加レビューする。レビュー記録の追記だけでは再レビューしない。
- **reviewer の条件**: 実装を担当していない **read-only の context** を使う（model や thinking level は固定しない）。re-review は差分に絞るため、可能なら同じ reviewer context を再利用し、再利用できない環境では finding 履歴と correction 範囲を引き継いだ新しい read-only reviewer を使う。差し替え回数に上限は設けない。

reviewer に渡す入力:

- Plan、または Direct mode で合意した Requirements・Contracts・Out of Scope
- 固定した対象の base/head、diff、commit 一覧（後続作業の HEAD や作業ツリーと区別する）
- 実行済みの validation と結果、および無関係な既存 worktree 変更の一覧
- 調査をリポジトリ内に限定し、外部確認が要る事項は「未検証」と報告させる指示

reviewer には指摘を `blocking/high` / `decision required` / `medium/low` / `pre-existing unrelated` の 4 分類で返させる。`blocking/high` には「違反する Requirement・Contract・Out of Scope または重大な安全性 invariant」「対象箇所」「具体的な失敗経路」「今回の diff が導入または到達可能にした根拠」を必須とし、仕様不足で正解を決められない論点は推測で補わず `decision required` に分類させる。出力が証拠形式を満たさない場合は 1 度だけ補足を求め、なお満たさなければ停止する。

### 指摘の仕分け

- **スコープ内の `blocking/high`**: 根拠を満たすものは採用し、同一レビューで出た分をまとめて修正する。ただし解消に `Implementation Decisions`（Direct mode では合意済みの設計）にない要素の追加や実現方法の変更が要る場合は、修正に着手せず `decision required` へ移す。
- **`decision required`**: 修正前に停止し、1 件ずつユーザーへ確認する。
- **不採用**: 根拠不足、未合意の互換性・将来要件、設計上の好みは採用せず、理由を記録する。
- **`medium/low` / `pre-existing unrelated`**: 修正せず完了報告に残す。ただし今回の diff が悪化または到達可能にした既存問題は今回の finding として扱う。

## 修正サイクル

1 サイクルは「採用した `blocking/high` の一括修正 → 影響範囲の validation → local correction commit → scoped re-review」の一巡とする。修正は `Implementation Decisions` の範囲内にとどめ、途中で範囲を出ることが判明した場合もその場で打ち切って `decision required` として扱う。`scoped re-review` の範囲は、対象 finding の解消確認、correction diff、修正が直接影響する経路に絞る。

`scoped re-review` で「対象 finding がすべて解消され、新たな `blocking/high` もない」と確認できたら残りの実装または最終検証へ進む。次のいずれかに該当する場合は、次の自動修正・再レビュー・commit・push を行わず停止する。

- 修正したはずの finding が未解決のまま残っている
- `scoped re-review` で新たな `blocking/high` が出た
- 一度修正した invariant への指摘が、別の経路や入力で繰り返されている

停止時は、未解決および新規の finding とその根拠、対応案を提示する。対応案には同じアプローチで修正を続ける案だけでなく、**Requirement や受け入れ範囲を狭める案**を必ず含める。

- **ユーザーが修正続行を選んだ場合**: 指示の範囲で 1 サイクル実行し、同じ収束判定を行う。
- **ユーザーが Requirement / Contract の変更を承認した場合**: Plan または合意を更新して影響範囲を実装・validation し、新仕様に対する **full review** をやり直す。
- **`decision required` に回答を得た場合**: 未決仕様の確定であり変更ではないため、full review は行わず、確定内容を Plan または合意へ反映して続ける。

## 最終検証と納品

全成果物の実装後、有効な途中レビューを再利用しつつ、未レビュー差分・単位間の統合・後続変更が波及した箇所だけを追加レビューする。`blocking/high` と `decision required` がすべて解消されたら最終検証へ進む。

- Plan やプロジェクト標準の local validation（test、lint、typecheck、build のうち非対話・非破壊のもの）が揃っていることを確認し、入力と対象挙動が変わっていない成功済みの結果は再利用する。最終 HEAD の検証が通っていれば完了とし、頼まれていない比較・ベンチマーク・再検証ループは行わない。
- 未実施の必須 validation、変更で無効になった検証、承認範囲内の外部・手動確認を実行する。実装内容の修正が必要になった場合は「修正サイクル」と同じ手順・停止条件で扱う。
- full suite の失敗が base commit でも再現し今回の変更と無関係と分かっても、勝手に自動修正・N/A 化・成功扱いにせず、受入条件の扱いをユーザーへ確認する。

すべての必須レビューと validation が最終 HEAD に対して有効で、実装由来の residue がないことを確認したら納品する。

1. **Plan archive（Plan mode のみ）**: review 対象 commit、採用した finding と correction commit、未解決なしの旨を gate summary として Plan に追記し、同名のまま `docs/plans/archived/` へ移す。[commit-push](../commit-push/SKILL.md) の `commit-only` で移動と summary を **1 つの archive commit** にまとめ、その後に管理用 commit を足さない。
2. **最終作業ツリー確認**: `git status --short`、`git diff --cached`、`git diff` を確認し、実装由来の residue があれば検証・レビューへ戻す。
3. **単一 push**: 着手前の確認（Preflight）で把握した push 範囲と upstream を再確認し、通常の `git push` で commit 列全体を 1 回だけ push する。push が成功するまで完了扱いにせず、失敗時は local commit を戻さずエラーと再実行条件を報告する。

## 停止して確認する条件

次のいずれかに当たるときは未完成の変更を push せず、未 commit の変更は local に保ったまま停止して確認する。Plan mode では原因、失敗した validation、未完了範囲、再開に必要な判断を Plan に残す。

- `Requirements`、`Contract`、`Out of Scope`、合意済み test seam の変更が必要になったとき
- `decision required`（`Implementation Decisions` 外の設計判断を含む）が生じたとき
- 「修正サイクル」の収束失敗条件に該当したとき
- reviewer 出力が補足要求後も証拠形式を満たさないとき
- 変更の所有権や upstream が衝突するとき（既存 staged、対象と重なる unstaged、開始前の未 push commit、曖昧・diverged な upstream）
- 受入条件を満たせない validation 失敗が残ったとき

## 完了報告

1. 完了または未完了の結論
2. 実装した成果物と主要 commit
3. validation 結果（実行・再利用・未実行）
4. 独立レビューの結果、採用した finding と修正サイクルの経過、残した `medium/low`
5. Plan mode では archive 先パス、Direct mode では Plan なしで完了した旨
6. push 結果
7. 保持した無関係な worktree 変更、または未解決の blocker
