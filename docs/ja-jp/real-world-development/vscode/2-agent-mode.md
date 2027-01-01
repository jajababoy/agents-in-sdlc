---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

単純なアプリ更新でも、通常は複数のファイルを変更し、テストを実行する必要があります。開発者は関連ファイルを探して変更し、テストを実行し、デバッグし、変更漏れに気付いて再度修正します。作業は次々に発生します。

こうした作業に役立つのが Copilot Agent Mode です。

Agent Mode は IDE 内でより自律的に動作します。プロジェクトの構造を調べ、必要な変更を行い、テストなどのタスクを実行して、見つかった問題を修正します。Agent Mode を使ってサイトに機能を追加しましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる用途向けです。エージェント モードは IDE 内で動作し、すばやく対話しながら進められます。cloud agent はチーム メンバーのように非同期で作業し、issue とプル リクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを見つけ、複数ファイルにまたがる変更を行う方法。
- UI とデータ層にまたがる新機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が作成した変更とテストをレビューする方法。

## シナリオ

ゲームが増えてきたため、カテゴリと発行者で絞り込めるようにします。前の演習で publishers helper を追加しました。Copilot Agent Mode で、残りのデータ層、UI、テストを完成させます。

## Tailspin Toys の Web サイトを起動する

変更する前に、現在の Tailspin Toys Web サイトの機能を確認します。

この Web サイトは開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページでは frontmatter から Drizzle ORM 経由でローカル SQLite データベースを直接検索します。独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス helper は `src/lib/` にあり、インタラクティブな機能は標準 DOM API を使った小さな Astro `<script>` で追加します。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。

1. 前の演習で `main` に戻った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押し、Codespace 内で新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選んで閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> codespace でターミナルの localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは Web サーバーをホストする codespace への非公開トンネルです。

### Web サイトを確認する

Web サイトを起動したら、機能を確認します。

- **ホーム ページ**: タイトル、画像、説明があるボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行者、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は動作していますが、新しい機能を追加します。テンプレートからプロジェクトを作成したときに issue のバックログも用意されています。GitHub Copilot に項目を表示してもらいましょう。

1. Chat ビューのエージェント ドロップダウンで **Agent** を選びます。Agent はファイル間の変更を計画して実装し、ターミナル コマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルのリストから **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> ワークショップ作成者が特定のモデルを推奨する意図はありません。このワークショップでは Claude Sonnet 4.5 を使用し、結果が比較的一貫することを期待しています。ただし、LLM は確率的なため、手順に記載した内容と提案が異なる場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot は別の MCP コマンドを使う場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを送信して、バックログを表示します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選んで、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot がユーザーに役立つ項目を優先順位付けしていることも確認できます。

## 命令ファイルを確認する

コード生成を始める前に、Copilot にコンテキストを与える命令ファイルを確認します。Web サイトに機能を追加する方法が記載された [ユーザー インターフェイス (UI) 命令][ui-instructions]を使います。

1. codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関するガイダンスを確認します。アーキテクチャの概要、コンポーネント設計、テスト容易性、アクセシビリティの原則に加え、Astro、Tailwind CSS、Drizzle など各ファイル種別の命令へのリンクがあります。

> [!TIP]
> 命令ファイルから、ほかの命令ファイルやプロジェクト内のファイルを参照できます。パスは命令ファイルの場所からの相対パスです。こうすると命令を再利用でき、大きな内容を小さなファイルに分割して、例やテンプレートを案内できます。

## フィルタリング機能を実装する

フィルタリングには、少なくとも次の 3 つの更新が必要です。

- データ層 (`src/lib/`) のフィルタリング ロジックを追加または調整します。
- フィルタリングの動作をテストするテストを追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

さらに、コードベースにマージする前にテストを実行し、合格させます。Copilot Agent Mode に依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選んで新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選び、命令ファイルを追加します。

   ![UI 命令ファイルを選ぶ例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選ばれていることを確認します。
4. モデルに **Claude Sonnet 4.5** が選ばれていることを確認します。
5. バックログにある関連 issue の要件に基づき、次のプロンプトで機能の実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、必要なファイルを特定します。データ層 helper、UI、テストを見つけてファイルを変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調べている画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行います。タスクとコードベースによっては数分かかります。処理中にコード エディターに **Keep** と **Undo** が表示される場合があります。作業中に選択する必要はありません。完了すると、変更ごとに **Keep** または **Undo** が表示されます。

7. Copilot に求められたら **Continue** を選んでテストを実行します。

   ![Copilot Chat でテスト実行の確認を求める画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 途中で一時停止したり、テストが失敗したりする場合があります。Copilot は、エラーが検出されなくなるまでコード生成とテストを繰り返します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新機能を試します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選びます。

## まとめと次のステップ

Copilot Agent Mode を使って Tailspin Toys に新機能を追加しました。この演習では、次のことを学びました。

- GitHub Copilot Agent Mode で UI とデータ層に新機能を実装する方法。
- Agent Mode でプロジェクトを調べ、関連ファイルを見つけ、複数ファイルにわたる変更を行う方法。
- コードベースにマージする前に、変更とテストをレビューする方法。

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、プル リクエストを作成します。

### ボーナス演習: ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学んだことを使い、Copilot にサイトのページネーションを実装させます。

- 既存の命令ファイルを使うなど、ベスト プラクティスに従います。
- ページ サイズをユーザーが選べるようにするか、固定するかを検討します。
- 希望する実装に必要なガイダンスをプロンプトに含めます。
- Copilot に変更とコンテキストを伝えながら反復します。Copilot を使った開発では通常の進め方です。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
