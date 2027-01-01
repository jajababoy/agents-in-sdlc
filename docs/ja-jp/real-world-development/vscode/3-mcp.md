---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

エージェント モードでフィルタリング機能を構築しました。プル リクエストを開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに **Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーで機能をテストさせます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーを使って Copilot にツールを追加する方法を学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルタリング機能を手動テストするよう依頼します。
- ブランチを公開し、フィルタリング作業のプル リクエストを作成します。

## Model Context Protocol (MCP) とは

エディターの外にある情報やツールを使うと、エージェント モードの機能をさらに活用できます。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスとやり取りするための標準です。

![エージェント モードとコンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールの関係を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うと、リソースを通じて最新情報にアクセスしたり、ツールを使って代理で操作したりできます。

ツールやリソースには MCP サーバー経由でアクセスします。MCP サーバーは AI エージェントと外部ツールやサービス (既存の API や NPM パッケージなどのローカル ツール) の橋渡しをします。サーバーごとに、エージェントが利用できるツールとリソースが異なります。

よく使われる MCP サーバーには、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリの管理に使う API を提供します。エージェントはリポジトリの作成や更新、issue とプル リクエストの管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。エージェントは Web ページの表示、フォーム入力、ボタンの選択などを実行できます。

ほかにもさまざまなツールやリソースを利用できる MCP サーバーがあります。GitHub が提供する [MCP レジストリ](https://github.com/mcp)でエコシステムのリソースを検索できます。

> [!CAUTION]
> セキュリティに関して、MCP サーバーはプロジェクトのほかの依存関係と同様に扱ってください。利用する前にソース コードを慎重に確認し、発行元を検証して、セキュリティへの影響を検討します。信頼できる MCP サーバーだけを使い、機密リソースや操作へのアクセス許可には注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースから利用できる MCP サーバーを構成します。

1. codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに構成されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクト テンプレートに含まれています。そのため、前の演習で Copilot はバックログの issue を確認できました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルにインストールする必要はありません。VS Code が HTTP 経由で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと Copilot がブラウザーを操作できるため、機能のテストに適しています。

1. `.vscode/mcp.json` で `github` と並ぶ `playwright` エントリを追加し、ファイルが次のようになるようにします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` は**ローカル** サーバーです。VS Code は `npx @playwright/mcp@latest` を実行してサーバーを起動します。`--headless` はブラウザーを表示せずに動作させるオプションです。デスクトップ画面のない codespace では、この設定が必要です。

> [!NOTE]
> Tailspin Toys はエンドツーエンド テストで Playwright をすでに使っているため、通常は必要なブラウザーもインストール済みです。Copilot からブラウザーがないと報告された場合は、`npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要になったときに起動**します。Copilot が初めてサーバーのツールを必要とすると、VS Code がサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に **Start** 操作が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code からサーバーを信頼するか確認されたら、構成を確認して信頼する操作を選びます。

手動起動は省略できます。次の手順でツールが必要になったとき、VS Code がサーバーを起動して信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot に実際のブラウザーを操作させることができます。自分でサイトを操作する代わりに、エージェントがページを開き、移動してフィルターを適用し、結果を読み取って報告します。会話を離れずに機能を確認できる、すばやい方法です。

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を参照します。エージェントは支援技術と同じように、ラベル付きのボタン、リンク、リスト項目などの構造化された要素を使います。機能の簡単な確認を、アクセシビリティの確認にも活用できます。

サーバーを接続してアプリを起動した状態で、次のプロンプトを Copilot に送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを通じてブラウザーを起動し、各手順を実行して結果を報告します。レポートを issue の受け入れ条件と照らし合わせます。動作に問題があれば、プル リクエストを開く前に追加の質問や修正を依頼します。

> [!NOTE]
> このテストでは、`http://localhost:4321` でアプリを起動しておく必要があります。開発サーバーを停止した場合は、プロンプトを送信する前に再起動します。Playwright MCP サーバーを初めて使うときは、ブラウザーのダウンロードが必要な場合があります。見つからないと報告された場合は、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプル リクエストを作成する

機能が動作することを確認したら、チームがレビューできるようにプル リクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. codespace で **Source Control** パネルを開き、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミット メッセージを生成します。

   ![変更を表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選んで、ブランチをリポジトリにプッシュします。

## プル リクエストを作成する

GitHub.com や GitHub コマンド ライン インターフェイス (CLI) など、PR の作成方法はいくつかあります。ここでは GitHub Copilot に関連 issue を探させ、PR と関連付けてもらいます。

1. Copilot Chat パネルに移動し、**New Chat** を選んで新しいセッションを開始します。
2. GitHub ツールを使えるように、エージェント ドロップダウンで **Agent** を選びます。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報の取得や操作を許可するよう求めたら、必要に応じて **Continue** を選びます。GitHub ツールを初めて使う場合、GitHub の認証を求められることがあります。表示される手順に従います。
5. Copilot が issue を検索し、該当する issue を見つけて PR を作成する様子を確認します。
6. Copilot が作成したリンクを選択して PR をレビューします。まだ**マージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP サーバーで Copilot にツールを追加する方法を学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開し、フィルタリング作業のプル リクエストを作成しました。

MCP サーバーで機能を**テスト**しましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は、アクセシビリティ レビューなどの作業を効率化する[カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題なのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
