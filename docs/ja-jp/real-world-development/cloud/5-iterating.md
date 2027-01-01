---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加に関する複数のタスクを GitHub Copilot に依頼しました。コードにドキュメントを追加し、デザイン チームが改善を重ねられる関連ゲーム機能を作り、ハイ コントラストとライト モードの切り替えを含むアクセシビリティ機能を実装しました。変更を調べ、必要に応じて Copilot にフィードバックを伝え、作業を改善しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。チーム全体のレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した変更を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ監視なしでタスクを実行するため、安全性を保つセキュリティ制約があります。

- Copilot はリポジトリに対する読み取りアクセスと、作業用ブランチに対する書き込みアクセス**のみ**を持ちます。
- cloud agent は GitHub Actions 内で、独立した一時的な環境を作成して実行されます。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent が作成した最初のプル リクエスト (PR)、コードへのドキュメント追加を確認します。GitHub.com の標準的な PR インターフェイスを使います。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。外部 MCP サーバーへの呼び出しなど、外部リソースへのアクセスは既定で制限されているため、これは想定どおりです。必要に応じて、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com の自分のリポジトリに戻ります。
2. **Pull Requests** を選んで PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が表示されます。作業が完了するまで待ちます。数分かかる場合があるため、休憩したり、学んだ内容を振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選び、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc ドキュメント コメントなど、更新されたコードを確認します。実際の変更内容は異なる場合があります。演習 2 の最初に確認したカスタム命令ファイルに由来する TSDoc コメント、TypeScript の規約、コメント ヘッダーに注目します。
6. レビューに問題がなければ、**Conversation** タブに戻って下へスクロールします。
7. ワークフローの承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は、**Approve and run workflows** を選びます。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録されたことを確認します。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot と PR で作業する方法は一方向だけではありません。チーム メンバーと同じように、PR のコメントやコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するための新しいセッションを開始します。出力は非決定的なため、依頼文を固定することはできません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、ファイルの概要を説明するコメント ヘッダーを追加します。
- TypeScript と Astro ファイルに TSDoc ドキュメント コメントを追加します。
- Astro アプリの構成を説明する README を作成します。

1. 上記の案などを参考に、コードベースに追加したいドキュメント変更を **@copilot** にメンションしてコメントします。
2. **View Session** を選んで、Copilot が変更する様子を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選ぶと PR に戻れます。

   ![プル リクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選んで変更をレビューします。

問題がなくなるまで反復できます。完了したら、ドラフト PR をレビュー可能に変更して `main` ブランチにマージします。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して、Copilot が作成した PR を確認します。

1. GitHub.com の自分のリポジトリに戻ります。
2. **Pull Requests** タブを選びます。
3. **Show related games on the game details page** などのタイトルの PR を選びます。
4. **Files changed** タブを選んで生成されたコードをレビューします。
5. レビューに問題がなければ、**Conversation** タブに戻って下へスクロールします。
6. ワークフローの承認待ちを示す表示があることを確認します。
7. 承認待ちの場合は、**Approve and run workflows** を選びます。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが登録されたことを確認します。単一 Astro アプリのプロジェクト チェックが成功するまで数分かかる場合があります。
9. **省略可能:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) を `<branch-name>` に指定して、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を作成しました。前と同じように、Copilot cloud agent にコメントで追加の変更を依頼できます。たとえば、表示する関連ゲームの数を変えたり、カスタム命令を更新する**前**に依頼した作業にコメント ヘッダーや TSDoc コメントを追加したりできます。**Conversation** タブで新しいコメントを追加すると、Copilot が内容を確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタム エージェントが実装した機能をレビューします。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 の mission control で追加を依頼したライト モードの両方が含まれるはずです。

1. GitHub.com の自分のリポジトリに戻ります。
2. **Pull Requests** タブを選びます。
3. **Add high contrast mode to website** などのタイトルの PR を選びます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が表示されます。作業が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選んで、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注目します。
   - モードを切り替える UI コンポーネント。
   - ユーザー設定を保持する local storage の利用。
   - ハイ コントラスト モードとライト モードの CSS またはスタイル。
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)。
   - モード切り替えを管理する JavaScript/TypeScript コード。
6. レビューに問題がなければ、**Conversation** タブに戻って下へスクロールします。
7. ワークフローの承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は、**Approve and run workflows** を選びます。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録されたことを確認します。単一 Astro アプリのプロジェクト チェックが成功するまで数分かかる場合があります。
10. **省略可能:** Codespace でブランチに切り替えてアクセシビリティ機能を手動でテストできます。Codespace のターミナルで Copilot が作成したブランチ名を `<branch-name>` に指定して、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイ コントラストとライト モードを切り替えます。ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティ用カスタム エージェントが、アクセシビリティのベスト プラクティスに沿って Copilot を導いたことを確認します。問題や改善点があれば、前の PR と同様にコメントで **@copilot** に変更を依頼できます。

## 省略可能な演習 — 委任を続ける

cloud agent には実際のバックログ項目を割り当て、別の作業に進むことができます。リポジトリでさらに issue を作成して Copilot に割り当て、この習慣を身につけましょう。たとえば次のようなタスクがあります。

- ゲーム詳細ページに支援者の関心フォームを作成します。
- ゲーム一覧ページにページネーションを実装します。
- データアクセス helper に入力検証とエラー処理を追加します。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンを通じて、次のことを行いました。

- **リポジトリに含まれるカスタム命令ファイルを確認し**、cloud agent の出力にどのように反映されるかを確認しました。
- **issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- アクセシビリティ用の **カスタム エージェントを作成して使い**、ハイ コントラストとライト モードを追加しました。
- **Copilot agents ページを mission control として使い**、作業中のアクセシビリティ セッションを監視し、指示しました。
- **cloud agent のプル リクエストをレビューして改善し**、`@copilot` に変更を依頼してワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。さらに学ぶ場合は、ほかのハーネスも試してみましょう。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat のエージェント モードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、エージェント スキル、QA カスタム エージェント、Playwright MCP、Agent Merge、cloud agent への任意の `/delegate` 連携を使って、レビュー済みの変更を 2 つターミナルからリリースします。

自分のリポジトリでは、次のアイデアも試してください。

- リファクタリングやテスト カバレッジの issue を cloud agent に割り当てます。
- 別の分野向けのカスタム エージェントを作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
