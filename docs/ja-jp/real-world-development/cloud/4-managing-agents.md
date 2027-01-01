---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前のいくつかの演習では、ユーザー体験の改善と機能追加に関する 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの監視も重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェント ページ][agents-page]などから管理できます。この mission control では、オープンなプル リクエストがあるすべてのエージェント タスクを確認できます。実行した操作を調べ、進行中のセッションに指示を追加できます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼します。

## シナリオ

ハイ コントラスト モードの作成を依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能を更新しているため、ライト モードも含めるのが自然です。ハイ コントラストに加えてライト モードも実装されるよう、エージェントの作業に指示を追加します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインにあるタスク一覧を確認します。コードベースのドキュメント更新、ゲーム操作用 API の生成、Web サイトへのハイ コントラスト モード追加など、Copilot に割り当てたタスクが表示されます。
3. 実行中のタスクを選び、Copilot が実施した操作を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクの完了に向けた手順などが表示されます。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプル リクエスト (PR) ペインも確認します。ここから PR と変更ファイルを見て、進捗を監視できます。

## cloud agent に追加の指示を出す

アクティブなタスクを確認したので、ハイ コントラスト モードを作業中の Copilot にライト モードも追加するよう依頼します。

1. ハイ コントラスト モードのセッションを選びます。タイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot が作業中の cloud agent タスクと指示ダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加することを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを受け取った時点で処理している手順を終えた後、新しい依頼を作業に組み込みます。

作業には数分かかる場合があります。その間に、これまで学んだことを振り返ってみましょう。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視して指示する中心的な場所である Copilot agents ページを確認しました。mission control から、進行中または完了したタスクの追跡、作業のレビュー、実行中タスクへの指示追加を行えます。

このレッスンでは、次のことを行いました。

- mission control とエージェント ページで cloud agent のタスクを監視しました。
- 実行中のセッションに指示し、追加機能を依頼しました。

Copilot がアクセシビリティ機能を作業している間に、次は Copilot が作成したプル リクエストを[反復改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
