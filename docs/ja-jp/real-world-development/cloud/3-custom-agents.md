---
title: "演習 3 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、特定の作業を効果的に行うための命令、ベスト プラクティス、コーディング パターン、専門知識を Copilot に伝えます。チームは専門知識を再利用できるエージェントとして形式化できます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディングを確認するセキュリティ エージェント、一貫したテスト パターンを保つテスト エージェントなどです。

カスタム エージェントはプロジェクトの `.github/agents` フォルダーまたは `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML frontmatter と、エージェントの動作、専門性、命令を定義する Markdown プロンプトが含まれます。

### カスタム エージェントとエージェント スキルの違い

カスタム エージェントと[エージェント スキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義し、AI に操作方法を伝えます。簡単に言えば、**カスタム エージェントは作業者、スキルはツール**です。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、作業の一部としてスキルやほかのエージェントを調整できます。このラボのアクセシビリティ用カスタム エージェントは、アクセシビリティ ガイドラインに沿ってサイトをレビュー、更新します。その作業で、プル リクエスト ワークフロー用のスキルやテストを実行・管理するスキルを使うこともできます。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。AI を使うほかの作業と同様に、環境やシナリオに合わせて試行、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、次のことを学びます。

- カスタム エージェントの定義方法。
- エージェントにタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるように取り組んでいます。現在のダーク テーマでは、テキストと背景色のコントラストが十分でなく、読みにくいという利用者からの意見がありました。デザイン チームは、ユーザーが切り替えられるハイ コントラスト モードを実装したいと考えています。

アクセシビリティは重要なため、カスタム エージェントを使って機能をすばやく生成します。

## アクセシビリティ用カスタム エージェントを確認する

アクセシビリティ用カスタム エージェントがあらかじめ作成されています。Copilot にどのようなガイダンスを与えるか確認しましょう。

codespace に戻り、アクセシビリティ用カスタム エージェントのファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` のフィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには、`name` と `description` を含む frontmatter が必要です。

3. 以降のセクションを確認します。アクセシビリティに配慮したサイト向けコードを生成する際の責務、ベスト プラクティス、HTML・CSS・JavaScript のコード例、よくある落とし穴が記載されています。

## issue を作成して割り当てる

Mission control は、環境内のエージェントを操作する中心的な場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、作業中のセッションに追加の指示を出せます。まず、ハイ コントラスト モードの作成を Copilot に依頼します。

1. リポジトリに移動します。
2. **Issues** タブを選びます。
3. **New issue** を選んで、新しい issue ダイアログを開きます。
4. **Blank issue** を選びます。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create** を選んで issue を作成します。
8. 右側の **Assign to Copilot** を選んで割り当てダイアログを開きます。
9. リストから **Accessibility agent** を選びます。

   ![カスタム エージェントとアクセシビリティ エージェントを選択した cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選びます。
11. Copilot がバックグラウンドで作業を始めます。

## まとめと次のステップ

GitHub Copilot の[カスタム エージェント][custom-agents]は、特定のタスクや分野に合わせた専門的な AI アシスタントです。カスタム エージェントを使うと、チームの知識と規約を再利用可能なエージェントとして定義し、特定の作業をより効果的に行えるよう Copilot を導けます。

この演習では、次のことを学びました。

- カスタム エージェントの定義方法。
- エージェントにタスクを割り当てる方法。

Copilot がハイ コントラスト モードを実装している間に、次は[mission control でエージェント セッションを監視して指示します][next-lesson]。

## リソース

- [カスタム エージェントについて][custom-agents]
- [組織でカスタム エージェントを使うための準備][org-custom-agents]
- [Enterprise でカスタム エージェントを使うための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
