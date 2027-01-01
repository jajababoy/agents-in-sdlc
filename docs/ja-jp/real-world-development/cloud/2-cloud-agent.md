---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

多くの組織が、未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残っている機能要望などの技術的負債を抱えています。GitHub Copilot cloud agent は、コード更新や機能追加などのタスクを自律的に実行します。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかる作業を委任し、開発者がより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次のことを学びます。

- コード生成環境をカスタマイズします。
- 操作を安全に実行する方法を確認します。
- issue の範囲を明確に定める重要性を学びます。
- issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys では、対応したい技術的負債があります。最初のサイトを作成した請負業者はドキュメントを十分に整備しませんでした。まず、アプリケーション内のエクスポート関数すべてに TSDoc ドキュメント コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。ゲーム詳細ページに、同じカテゴリに属する関連ゲームを表示し、訪問者が引き続きゲームを探せるようにします。最初は受け入れテスト用の簡単な実装で十分です。これは作業を妨げているものの、優先度がさらに高い issue もあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に非同期で対応させれば、開発者は別の作業を進め、後から Copilot の変更をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業します。たとえば、[GitHub issue を Copilot に割り当て][assign-issue]られます。割り当て後、Copilot は進捗を追跡するドラフト プル リクエストを作成し、環境を設定してタスクに取り組みます。作業中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プル リクエストで通知されます。

## 明確な範囲を決める重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見単純な操作でも、詳細を掘り下げると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階を踏んで学び、試し、調整します。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習では、カスタム命令が Copilot を導く方法を学びました。カスタム命令の演習をすでに行った場合は、`.github/copilot-instructions.md` の効果を確認済みです。まだ確認していない場合は、cloud agent に作業を割り当てる前に、リポジトリに含まれる命令ファイルを読み取り専用で確認し、後から効果を見つけられるようにします。

リポジトリの GitHub Web UI または codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクションで、特に TypeScript の規約と TSDoc コメントを確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。この命令は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てると、後の演習で TSDoc コメント、TypeScript の規約、コメント ヘッダーがプル リクエストに含まれることを確認できます。

## Copilot cloud agent の開発環境を設定する

コードを作成するには、開発環境の準備やスクリプトの実行が必要です。Copilot にタスクを割り当てる場合も同じです。cloud agent はソフトウェア エンジニアと同様の作業を行います。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係を用意できます。このラボでは、手順をスムーズにするため、あらかじめ構成されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用ブラウザー、単一 Astro アプリ用にマイグレーションとシードを実施した SQLite データベースを使えます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot は操作用に独自のトークンを受け取ります。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。クローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同様の形式ですが、次の点に注目してください。

- `copilot-setup-steps` という単一のジョブがあります。Copilot がプル リクエストを作業する前に、GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot による実行を待たずに、ワークフローの成功をテストできます。

## ドキュメントを追加する

ドキュメントの重要性は知られていますが、情報が古くなっていたり、まったくなかったりするプロジェクトは少なくありません。このような技術的負債は未対応のままになりやすく、作業効率を低下させ、コードベースの保守や新しいメンバーの参加を難しくします。Copilot はドキュメント作成に役立つため、cloud agent に依頼するのに適した issue です。Copilot はバックグラウンドで必要なドキュメントを作成します。後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com の自分のリポジトリに移動します。
2. **Issues** タブを選びます。
3. **New issue** を選んで新しい issue ダイアログを開きます。
4. **Blank issue** を選びます。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選んで issue を作成します。
8. 右側の **Assign to Copilot** を選んで割り当てダイアログを開きます。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選びます。
10. **Pull Requests** タブを選びます。
11. `[WIP]: Code lacks documentation` のようなタイトルの、新しく生成された PR を開きます。リストに表示されない場合は、少し待ってブラウザーを更新します。
12. 数分後に Copilot が todo リストを作成します。

> [!NOTE]
> Copilot が todo リストを作るまで数分かかることがあります。セットアップ ワークフローを実行して環境を準備し、プロジェクトを分析して、問題に取り組む方法を検討しています。

13. リストと、Copilot が実行しようとしているタスクを確認します。
14. プル リクエストのタイムラインを下へスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選びます。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が見えるよう、ブラウザーを更新する必要がある場合があります。

16. ライブ セッションをスクロールし、Copilot がコードを調べて状態を理解し、計画を検討してコードを作成する様子を確認します。

数分かかる場合があります。cloud agent の主な利点は、非同期で作業して開発者が別のタスクに取り組めることです。別のタスクを割り当て、その間にアプリケーションの機能追加に進みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent では作業を分担できるため、エージェントが別のタスクに取り組む間、別の作業を進められます。デザイン チーム向けの関連ゲーム機能が短時間でできるとしても、その時間を別のタスクに使えます。Copilot cloud agent に依頼しましょう。

1. github.com の自分のリポジトリに戻ります。
2. **Issues** タブ、次に **New issue** を選びます。
3. 空のテンプレートとして **Blank issue** を選びます。
4. **Title** に `Show related games on the game details page` と入力します。
5. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. **Create** を選んで issue を作成します。
7. 右側の **Assign to Copilot** を選び、**Assign** を選択します。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

しばらくすると、issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![目の絵文字で issue に取り組んでいることを示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同様に作業するため、常に監視する必要はありません。作業完了後にレビューできます。次は、カスタム エージェントの作成と使用に進みます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を使うと、issue を Copilot に割り当てて非同期で作業させることができます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに利用できます。

この演習では、次のことを行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に実行する方法を確認しました。
- issue の範囲を明確に定める重要性を学びました。
- issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、次は[カスタム エージェントを作成して使います][next-lesson]。[Copilot cloud agent では MCP サーバーも使え][cloud-agent-mcp]、前の演習で確認したカスタム命令も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
