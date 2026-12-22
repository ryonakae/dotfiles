# サブエージェント用モデル一覧と更新手順

`use-t3-code` でサブエージェントへ委譲するときに参照する可変層のモデル表。委譲の判断・ティア選定・プロバイダ固有制約は [delegation.md](delegation.md) を参照する。

## モデル表

実行時の `providerInstanceId`、`model`、option 名は `orchestrator_capabilities` の出力を正とする。親になり得るモデルも掲載し、親自身のティア判定に使う。根拠欄の数値は採用時の決定記録であり、次回更新時の直接比較には使わない。

| `providerInstanceId` | `model` | 系統 | ティア | effort option | 既定 / 引き上げ / 打ち止め | 根拠（決定記録） | 確認日 |
|---|---|---|---|---|---|---|---|
| `codex` | `gpt-6-luna` | GPT | 軽量 | `reasoningEffort` | `medium` / `high` / `—` | 価格比 0.043。単体 low→medium で FrontierCode 2→13 | 2026-12-22 |
| `codex` | `gpt-6.1-terra` | GPT | 標準 | `reasoningEffort` | `medium` / `high` / `—` | 価格比 0.169。単体 medium で 35 / 32 | 2026-12-22 |
| `codex` | `gpt-6.2-sol` | GPT | 最上位 | `reasoningEffort` | `medium` / `high` / `high` | 価格比 0.393。Codex high で 38 / 54、max で 42 / 58 | 2026-12-22 |
| `codex` | `gpt-6.3-astra` | GPT | 最上位 | `reasoningEffort` | `medium` / `high` / `high` | 価格比 1。Codex high で 44 / 67、max で 45 / 66 | 2026-12-22 |
| `claudeAgent` | `claude-opus-5-6` | Claude | 最上位 | `effort` | `medium` / `high` / `high` | 価格比 0.352。Claude Code high で 54 / 65、max で 53 / 69 | 2026-12-22 |
| `claudeAgent` | `claude-sonnet-5-6` | Claude | 標準 | `effort` | `medium` / `high` / `—` | 価格比 0.161。Claude Code medium で 43 / 57、high で 51 / 58 | 2026-12-22 |
| `claudeAgent` | `claude-haiku-5-5` | Claude | 軽量 | `effort` | `low` / `medium` / `—` | 価格比 0.100。単体 low で 8 / 13、177 秒/task | 2026-12-22 |
| `claudeAgent` | `claude-fable-5-2` | Claude | 最上位 | `effort` | `medium` / `high` / `high` | 価格比 1。Claude Code medium→high で FrontierCode 36→49 | 2026-12-22 |
| `antigravity` | `gemini-4-neon` | Gemini | 標準 | `thought_level` | `medium` / `high` / `—` | 価格比 0.290。単体 medium で 37 / 55、記事執筆・構成検討用 | 2026-12-22 |
| `antigravity` | `gemini-4-carbon` | Gemini | 最上位 | `thought_level` | `medium` / `high` / `high` | 価格比 1。単体 high で 41 / 66、最大 effort は high | 2026-12-22 |
| `antigravity` | `gemini-4-hydrogen` | Gemini | 軽量 | `thought_level` | `medium` / `high` / `—` | 価格比 0.1199。単体 low→medium で FrontierCode 9→32 | 2026-12-22 |
| `antigravity` | `gemini-helium` | Gemini | 標準 | `thought_level` | `high` / `xhigh` / `—` | 価格比 0.1208。単体 medium→high で 24 / 39→37 / 58 | 2026-12-22 |

根拠欄のスコアは FrontierCode-AA 2.0 / Terminal-Bench 4.1 の順。価格比はモデル単体の Intelligence Index の medium の USD/task から丸め前に判定する。文章用の思考レベルは[文章スロット](#文章スロット)を優先する。

### `delegate_task` の指定例

通常・難所委譲の例（`medium` 開始、複雑な設計判断や原因不明の不具合のみ `high` を指定）:

```json
{ "providerInstanceId": "codex", "model": "gpt-6.1-terra", "options": { "reasoningEffort": "medium" } }
```

```json
{ "providerInstanceId": "claudeAgent", "model": "claude-opus-5-6", "options": { "effort": "medium" } }
```

```json
{ "providerInstanceId": "claudeAgent", "model": "claude-fable-5-2", "options": { "effort": "high" } }
```

読者向け文章を別プロバイダから委譲する例:

```json
{
  "task": "以下の仕様を基に、初めて利用する人が導入手順を確認できるよう、README の導入セクションを構成し、簡潔な敬体で本文案だけを返してください。ファイル編集とシェルコマンド実行は行わず、反映は親が担当します。",
  "runtimeMode": "approval-required",
  "target": {
    "providerInstanceId": "antigravity",
    "model": "gemini-4-neon",
    "options": { "thought_level": "medium" }
  }
}
```

- 追加 option（`serviceTier`、`ultracode`）や、表に根拠のない思考レベル（Codex の `ultra` / `persistent`、Claude の `ultrathink` など）は、ユーザーの指定がある場合だけ渡す。

## 文章スロット

読者向けの文章の新規作成・構成整理・推敲では Gemini 系を優先する。適用対象と Antigravity 権限モードの制約は [delegation.md の読者向けの文章の優先方針](delegation.md#読者向けの文章の優先方針) に従う。

| 用途 | `providerInstanceId` | `model` | `thought_level` |
|---|---|---|---|
| 掲載内容や構成の判断を伴う記事・README・ドキュメントの執筆 | `antigravity` | `gemini-4-neon` | `medium` |
| 既存文章の構成・論旨の再検討 | `antigravity` | `gemini-4-neon` | `high` |
| 内容と構成を維持した推敲・リライト | `antigravity` | `gemini-4-hydrogen` | `medium` |
| 内容が確定した UI 文言・短いコピーの作成や推敲 | `antigravity` | `gemini-4-hydrogen` | `low` |

- **自動更新対象外**: このスロットはベンチマーク指標ではなくユーザーによる文章品質の評価に基づくため、モデル更新時に指標の点数だけを理由に別系統へ置換せず、ユーザー判断でのみ変更する。

## 更新手順

モデル表の更新時だけ参照し、通常タスクの実行時には読まない。

### 更新契機

- ユーザーからモデル表の更新を依頼されたとき
- `orchestrator_capabilities` の結果で、表に記載した `model` ID が消失・利用不能になったとき（無断で切り替えず更新を提案する）

### 比較ルールと参照元

- **候補の限定**: `orchestrator_capabilities` を `refresh: true` で再取得し、対象環境の T3 Code で表示・選択できるモデルだけを候補、価格比の分母、指定例に使う。非表示・利用不能のモデルは除外する。`omittedModels` がある場合は `search` で省略分を確認する。
- **同日再取得**: 指標のバージョン（例: Terminal-Bench 4.0 → 4.1）が変わるため、根拠欄の保存値と新モデルの値を直接比較しない。更新時は現行の代表モデルも同日に同じ比較ページから再取得し、同一条件で比較する。未掲載値の補間や他世代からの流用はしない。
- **参照元**: [Artificial Analysis](https://artificialanalysis.ai/)（[評価方法](https://artificialanalysis.ai/methodology/intelligence-benchmarking)、[Claude Code と Codex の比較](https://artificialanalysis.ai/agents/coding-agents/comparisons/claude-code-vs-codex)）
- **effort 別比較ページの URL 規則**: リリースページ URL の末尾を `<m>`（例: `gpt-6-1-terra`、`claude-fable-5-2`、`gemini-4-neon`）とする。比較ページの列は URL の順序ではなく見出しの順に並ぶ点に注意する。
  - Codex・Claude: `https://artificialanalysis.ai/models/comparisons/<m>-low-vs-<m>-medium`（low・medium）、`<m>-high-vs-<m>-xhigh`（high・xhigh）、`<m>-vs-<m>-low`（max）
  - Gemini 系: `<m>-low-vs-<m>-medium`（low・medium）、`<m>-high-vs-<m>`（high・xhigh、Neon・Hydrogen・Helium）、`<m>-vs-<m>-medium`（high・medium、Carbon）

### 選定基準

- **作業種別と重視指標**:
  - リポジトリの変更: **FrontierCode**（Codex・Claude Code でのハーネス評価があれば優先確認）
  - ターミナル・環境操作そのものが難所の作業: **Terminal-Bench**
  - 揃った資料の読解・統合: **GDP.pdf**
  - 補助指標: **AutomationBench**（外部 SaaS・API 操作）、**AA-Briefcase**（大量資料の探索・統合）。Intelligence・Omniscience は主指標に使わない
- **計測条件の注意**:
  - Codex・Claude Code ハーネス評価とモデル単体評価は計測条件が異なるため混同しない。
  - Gemini 系は Google モデル単体の値であり、Antigravity 経由の実測ではない。
  - USD/task は provider ごとに使用量枠が異なるため、同一 provider 内の価格比にのみ使う。
- [評価問題数](https://artificialanalysis.ai/agents/coding-agents) は FrontierCode-AA 2.0 が 132 問、Terminal-Bench 4.1 が 66 問（半幅は約 8.5 点・12.1 点）。
- **ぶれ幅**: 評価ページに信頼区間がないため、問題数 $N$ を独立標本数とみなし、得点率 50% の二項分布 95% 区間の半幅（$1.96 \times 50 / \sqrt{N}$）で概算する。ぶれ幅未満の点差は同等とみなす。
- **ティア境界**: 各モデルの medium の USD/task を、比較対象のうち同一 provider で最も高いモデルの値で割った価格比で分類する。
  - 軽量: `0.12 未満`（ぶれ幅を超える下限を満たす候補から秒/task が最小のものを採用）
  - 標準: `0.12 以上 0.3 未満`
  - 最上位: `0.3 以上`
- **effort 選定**: 開始レベル（軽量＝`low`、標準・最上位＝`medium`）を基準とし、軽量・標準で 1 段上にぶれ幅を超える伸びがあれば 1 段上を既定にする。最上位ティアは過剰思考とレイテンシを抑えるため通常作業の既定を `medium` とし、複雑な設計判断・原因調査や不足時の引き上げ先を「引き上げ」列へ、伸びが頭打ちになる水準を「打ち止め」列へ記録する。
