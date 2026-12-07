# コミットメッセージ profile 一覧

`commit-push` がコミットメッセージ生成時に参照し、現在の実行環境に合う profile を 1 つ選ぶための定義。

## 選択順

1. 環境変数（env marker）で確定できる profile
2. 実行中エージェントが自身の runtime identity から確信を持てる profile
3. `generic-fallback`

## trailer の解決

現在適用されている上位指示に完全な commit trailer（または一意に導出できる生成規則）がある場合はその値だけを使い、ない場合だけ選択した profile の fallback commit trailer を使う。

上位指示の trailer と fallback trailer は併用せず、自動付与する attribution trailer は最大 1 件とする。上位指示の trailer を使う場合でも、選択した profile の subject / body 追加ルールは適用する。

## 書式

1 profile につき 1 見出しとし、適用条件・fallback commit trailer・subject/body 追加ルール・適用例を記載する。`generic-fallback` は常に残す。

## `claude-code`

- 適用条件: 環境変数 `CLAUDECODE=1` が設定されている
- fallback commit trailer: `Co-Authored-By: Claude Code <noreply@anthropic.com>`
- subject/body 追加ルール: なし
- 適用例: Claude Code のセッション中に `/commit-push` を実行したとき

## `codex`

- 適用条件: env marker では確定できないが、実行中エージェントが自身を Codex と確信できる
- fallback commit trailer: `Co-Authored-By: Codex <codex@users.noreply.github.com>`
- subject/body 追加ルール: なし
- 適用例: Codex から共通スキルを実行したとき

## `github-copilot`

- 適用条件: env marker では確定できないが、実行中エージェントが自身を GitHub Copilot と確信できる
- fallback commit trailer: `Co-authored-by: Copilot <198982749+Copilot@users.noreply.github.com>`
- subject/body 追加ルール: なし
- 適用例: GitHub Copilot Coding Agent から共通スキルを実行したとき

## `generic-fallback`

- 適用条件: 他の profile に確信を持って一致しないとき
- fallback commit trailer: なし
- subject/body 追加ルール: 実行環境の固有名詞を commit message に含めない
- 適用例: attribution 規則を持たない runtime から呼び出したとき
