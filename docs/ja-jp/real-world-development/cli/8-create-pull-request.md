---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、命令、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、命令の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、1 つのブランチに保存されています。全体をレビューして、プル リクエストを作成しましょう。星評価のプル リクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にマージ処理を任せます。

> [!NOTE]
> 通常は機能、命令の更新、スキルの更新、QA エージェントをいくつかの PR に分けます。このワークショップでは、手順を簡略化するため、フィルタリングと品質確認の作業を 1 つの会話とブランチにまとめています。

このレッスンでは、次のことを行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びます。
- 機能全体の変更と検証の根拠を確認します。
- フィルタリングの PR を作成します。
- レビュー後に限り Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルタリングのワークフローを通じて、Copilot で機能を計画、実装、検証しました。Tailspin Toys では、開発者がマージを承認する権限を保ったまま、PR に関する残りの作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、プル リクエストをマージするために残っている作業を自動化します。有効にすると、Copilot は CI チェックの失敗の修正、レビュー コメントへの対応、必要な場合のリベースなど、PR をブロックしている項目に取り組みます。その後、リポジトリで許可されていれば GitHub の自動マージを有効にします。

これまでは自分で **プル リクエストをマージ**を選択しました。Agent Merge にその作業を任せることもできますが、有効にする前に変更をレビューして、マージ可能な状態であることを確認してください。

## Agent Merge で PR を管理する

コードがすべてそろったら、全体をレビューして PR を作成し、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. リストから **Default** を選んで <kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべて成功するとマージを実行します。
7. Copilot から「PR #14 was squash-merged successfully.」のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、必要な権限を回避しません。処理がブロックされた場合は理由を確認し、リポジトリで許可される場合はレビュー済みの PR を手動でマージします。

## まとめと次のステップ

コード生成、テストと検証、プル リクエストの処理など、開発プロセスの複数の作業を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びました。
- 機能全体の変更と検証の根拠を確認しました。
- フィルタリングの PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、任意のクラウド委任に役立つ [Copilot CLI のスラッシュ コマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI でプル リクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
