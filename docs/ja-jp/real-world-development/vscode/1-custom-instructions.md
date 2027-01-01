---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクの進め方や Copilot が知っておくべき背景情報がある場合、必要なコンテキストを参照できるようにします。[命令ファイル][instruction-files]を使うと、コード生成のガイダンスを伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパス別命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約を Copilot に伝える方法を確認します。
- 現在の命令のまま、フィルタリングの最初のデータ層 (publishers helper) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体で適用する規約を追加します。
- 同じプロンプトをもう一度送り、生成コードに新しい規約が反映されることを確認します。
- 次の演習で Copilot が更新後のガイダンスを使えるよう、命令の更新とフィルタリングの一部を `main` にコミットします。

> [!CAUTION]
> 生成コードが設定した規約から外れる場合があります。Copilot の動作は確率的です。この演習では、命令を更新した後に動作がどう変わるかを見ます。出力を一字一句同じにする必要はありません。

## 命令ファイル

### シナリオ

Tailspin Toys の開発チームには、開発手法に関するガイドラインがあります。

- データ層には必ず単体テストを追加します。
- UI はダーク モードにし、現代的なデザインにします。
- コードには TSDoc ドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使って、Copilot がこれらの規約に沿って作業できるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件などのコンテキストを Copilot に伝えられます。命名規則、ライブラリ、コード コメントの書き方などを指定し、より適切な提案やコード スニペットを得られます。リポジトリ全体、または特定の種類のファイルに適用する命令を作成できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の命令ファイルです。技術スタック、構築するものの概要、一般的なベスト プラクティスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に関する命令を作成できます。TypeScript や Astro などの言語や、UI コンポーネントや単体テストの作成方法を指定できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成に使われます。コード補完や次の編集候補には使われません。
>
> コードを生成するとき、Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の命令ファイルも[サポートしています][custom-instructions-support]。

### 命令ファイルを管理するためのベスト プラクティス

このワークショップでは、サンプル プロジェクトの命令ファイルを例として使います。

- `copilot-instructions.md` には、構築するもの、プロジェクトの構造、全体的なコーディング規約などのプロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ファイル種別 (単体テスト、Astro コンポーネント、データ層など) やタスクに固有の命令を記載します。
- 自然な言葉で明確にガイダンスを記述し、コードのよい例と悪い例を示します。

命令ファイルの作成や AI の使い方に、唯一の正解はありません。試行錯誤しながらプロジェクトに適した方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した命令ファイルを用意することをお勧めします。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用のファイルがあります。
>
> Copilot に命令ファイルを作成させることもできます。環境によって操作方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init`)。必要な場合は該当するレッスンで説明します。
>
> テンプレートや出発点を探す場合は、命令ファイル、カスタム エージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの命令ファイルを確認する

プロジェクトに含まれる命令ファイルを読みます。中心となる `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. 簡単なプロジェクト説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** の各セクションを確認します。**Code standards** の下には **GitHub Actions Workflows** に関するガイダンスもあります。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドには、命令の対象を決めるリポジトリ ルート相対の glob が記載されています。たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. 単体テスト作成に関する命令を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を開き、`unit-tests.instructions.md` などの命令ファイルやプロジェクト内ファイルへのリンクを確認します。これらを使うと、大きな命令を再利用可能な小さなファイルに分け、コード生成の例を案内できます。パスはリポジトリ ルートではなく、命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング規約が記載されていますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc コメントとファイル先頭のコメント規約を追加します。

## 変更用ブランチを作成する

変更のベスト プラクティスに沿って、作業用ブランチを作成します。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドでブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

カスタム命令の影響を確認するため、まず現在の命令ファイルがある状態でプロンプトを送ります。後で命令を更新し、同じプロンプトをもう一度送って結果を比較します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを参照できるようにします。
2. `src/lib/publishers.ts` を開き、helper の場所を Copilot に伝えます。
3. Chat ビューのエージェント ドロップダウンで **Agent** を選び、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べてコードを適用します。helper ファイルとテストが変更される場合があります。
6. 提案された helper が、最初の引数として `db` クライアントを受け取り、発行者の型付き配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ層の規約に沿っています。
7. 提案されたコードに TSDoc コメントとファイルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもコメントを追加することがあります。その場合も問題ありません。命令更新後の動作の一貫性を確認することが重要です。

## リポジトリ全体に適用する規約を追加する

`.github/copilot-instructions.md` は、プロジェクト全体に関する情報を Copilot に伝えるファイルです。コード提案を改善するため、コーディング規約にドキュメント要件を追加します。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを見つけます。コーディング規約は記載されていますが、生成した helper に TSDoc コメントがなかった理由と同様、コード内ドキュメントの規約はありません。
3. 既存の規約の直後に、次の Markdown を追加して、ファイル ヘッダーと TSDoc コメントを指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルは全体的なガイダンス用のリポジトリ レベル (`.github/copilot-instructions.md`) と、言語、ファイル種別、タスクを対象にした `*.instructions.md` のどちらにも作成できます。今回追加するドキュメント コメント規約のような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## プロンプトを再送信して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選んで会話のコンテキストをクリアします。
2. `src/lib/publishers.ts` を選び、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys のクラウドファンディング プラットフォーム用の publisher データアクセス helper です。
    * データベースから publisher の情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * ID と名前を含むすべての publisher の一覧を返します。
    *
    * @param db - Drizzle データベース クライアントです。
    * @returns publisher オブジェクトの配列に解決される Promise です。
    */
   ```

新しいプロジェクト規約を Copilot に伝え、次の演習で使う実際のコードに適用できました。

## 命令とブランチをコミットしてプッシュする

命令ファイルもほかのファイルと同様に、ソース管理で管理します。変更をリポジトリにコミットして、ブランチをプッシュします。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで `git status` を実行し、命令の更新と helper の変更があることを確認します。
3. 命令と helper の基盤として Copilot が変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの関連ファイルが表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント規約の issue に関連付けて PR を作成します。手動で作成する代わりに、GitHub のツールを Copilot に使わせて、issue を見つけ、issue をクローズする PR を作成し、マージまで依頼します。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは、この演習が初めてです。プロジェクト テンプレートには GitHub のツールがあらかじめ接続されています。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められる場合があります。表示される手順に従ってください。この接続に使う Model Context Protocol については、後の演習で学びます。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択メニューで **Agent** が選ばれていることを確認します。
3. 命令ファイルの更新に関する issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。PR には命令の更新と新しい publishers helper の基盤の両方を記載します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が GitHub 操作を許可するよう求めたら、コマンドを確認して適切な操作を**許可**します。
5. PR の作成後、次のプロンプトで PR をマージし、ブランチを `main` に戻します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Copilot が GitHub 操作とシェル コマンドの実行を許可するよう求めたら、内容を確認し、適切な操作を**許可**します。

これで GitHub Copilot を使って PR を作成し、マージできました。

## まとめと次のステップ

Copilot が命令ファイルからコンテキストを読み取る方法を確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存の命令を使ってコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の規約を追加しました。
- 同じプロンプトをもう一度送り、提案コードに新しい規約が反映されることを確認しました。
- 命令と helper の基盤を `main` にコミットし、次の演習で使える状態にしました。

次は、[エージェント モード][next-lesson]で命令を活用し、Copilot にコードベース全体で機能を追加させます。

## リソース

- [GitHub Copilot のカスタマイズ用命令ファイル][instruction-files]
- [カスタム命令作成のベスト プラクティス][instructions-best-practices]
- [よりよい Copilot カスタム命令を作成する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
