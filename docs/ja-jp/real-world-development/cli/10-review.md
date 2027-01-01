---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用可能なカスタマイズ、関連リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローに取り組みました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを調べて、用意されていたフィルタリングの issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- フィルタリングの issue から始め、Plan モードで方針を決め、Autopilot モードで実装してから、Interactive モードでレビューしました。
- カスタム命令でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 品質保証 (QA) 用のカスタム エージェントを作成・選択し、要件、カバレッジ、スキルの結果、ブラウザーでの検証結果を確認しました。
- フィルタリングの変更全体をレビューし、フィルタリング PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュ コマンドを確認しました。

## リリースした内容

このワークショップには、更新済みの `main` ブランチから作成する 2 つの PR の節目があります。

1. **星評価**: 既存の `starRating` と評価がない場合の表示をゲーム カードに追加します。
2. **フィルタリングと品質ワークフロー**: フィルタリングを実装し、命令を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連テストを追加します。

ワークショップを簡略化するため、フィルタリングの計画から PR 作成まで、同じ会話とブランチで作業を進めました。

## 複数の方法で検証する

自動テスト、自分で行うブラウザー確認、MCP を介した Copilot のブラウザー確認など、複数の方法でコードを検証しました。`quality-checks` スキルは、単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、要件とテスト カバレッジのレビューと合わせて、これらの結果をまとめました。

追加のテストは、実際の不足を補う必要があります。QA の実行で新たなテストが不要な場合もあります。マージを許可する前に、コードと検証結果をレビューしてください。変更があった場合は、影響する確認結果を更新します。

## ベスト プラクティス

Copilot に与えるコンテキストとツールは、作業結果を左右します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームの要件に合わせて調整してください。命令は規約を設定し、スキルは繰り返し可能なタスクを記述し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選択します。構築前に方針を考えるには **Plan**、範囲を絞った変更を対話しながら進めるには **Interactive**、明確に定義したタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選びます。

コンテキストは引き続き重要です。何を、なぜ、どのように構築するかを明確に説明すると、結果が大きく変わります。

## さらに試す

主要なワークフローを学び終えました。Copilot CLI の次の機能も試してみましょう。

- `/review` を使ってコード レビュー エージェントに変更を分析させます。
- `/rubber-duck` で問題を説明し、別の視点から意見をもらいます。
- `/fleet` で独立したサブタスクを並列に処理します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送ります。

## 次のステップ

ツールを使い続けることが、上達する一番の方法です。製品コード、趣味のコード、長年作りたいと思っていた小さなアプリなどで試してみましょう。学んだことをチームと共有し、ほかのメンバーからも学びます。そして、ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張するには、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比較する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
