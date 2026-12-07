---
name: dotfiles-setup
description: >-
  ryonakae/dotfiles の macOS 環境を導入・更新・復元するための運用スキル。
  この dotfiles の Homebrew / Brewfile / mise 設定変更、パッケージ追加、外部スキル・plugin の取得と配置、
  setup、配置（symlink）の追加・削除、ツールの版確認・更新相談、別 Mac への復元、適用失敗への対応で使う。
  別プロジェクトの環境構築には使わない。
---

# dotfiles-setup

`ryonakae/dotfiles` の変更・適用・復旧を扱う。編集と検証の共通規則はルートの `AGENTS.md`、管理元ごとの詳細な運用条件は [references/setup.md](references/setup.md)、ユーザーへ案内する操作手順は `docs/` を正本とする。

## 基本原則

- **秘密と環境の保護**: 環境変数・設定・秘密の値を全量出力しない。
- **方針承認と実機承認の分離**: スキルの起動や計画への同意は方針の合意であり、実機を変更する許可ではない。秘密・権限・OS 設定・サービス・バックアップ・削除を伴う実機操作は、対象を示して実行直前に承認を得る。

## 着手時の確認

1. リポジトリルートの `AGENTS.md` と `git status --short` / `git diff` を確認する。
2. 依頼が「初回導入」「日常更新」「障害復旧」のどれに当たるかを切り分け、下表のユーザー向け文書と [運用条件](references/setup.md) の該当節を読む。

## ユーザーへ案内する手順

| 目的 | 正本 |
|---|---|
| 新しい Mac の導入 | [初回セットアップ](../../../docs/setup.md) |
| 設定・アプリ・runtime・macOS の更新 | [日常操作](../../../docs/usage.md) |
| 環境変数の準備・追加・更新 | [環境変数の管理](../../../docs/secrets.md) |
| 失敗の対処・配置の再開 | [トラブル対応](../../../docs/troubleshooting.md) |
| T3 Code・個別アプリ | [アプリ別設定](../../../docs/apps.md) |

## 完了報告

変更した宣言・文書、実行した検証、実機への適用有無、未検証の範囲を分けて報告する。
