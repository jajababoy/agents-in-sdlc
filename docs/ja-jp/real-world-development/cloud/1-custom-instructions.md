---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクの進め方や Copilot が知っておくべき背景情報がある場合、そのコンテキストにアクセスできるようにします。[命令ファイル][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように作業してほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパス別命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の規約を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは命令を更新する前後でプロンプトを比較しません。Copilot cloud agent は GitHub issue 上で非同期に作業するため、リアルタイムで並べて確認しにくいためです。このハーネスの後半で cloud agent が作成したプル リクエストをレビューする際に、命令ファイルの影響を確認します。

## 命令ファイル

### シナリオ

Tailspin Toys の開発チームには、開発手法に関するガイドラインがあります。

- データ層には必ず単体テストを追加します。
- UI はダーク モードにし、現代的なデザインにします。
- コードには TSDoc ドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使って、Copilot がこれらの開発規約に沿って作業できるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件などのコンテキストを Copilot に伝えられます。命名規則、ライブラリ、コード コメントの書き方などを指定して、より適切な提案やコード スニペットを得られます。リポジトリ全体、または特定の種類のファイルに適用する命令を作成できます。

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

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに含まれる命令ファイルを読みます。中心となる `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** に関するガイダンスもあります。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データ層、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、命令の対象となるリポジトリ ルート相対の glob が指定されています。たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. プロジェクトの単体テスト作成に関する命令を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を開きます。`unit-tests.instructions.md` などの命令ファイルやプロジェクトのファイルへのリンクがあります。命令を再利用可能な小さなファイルに分割し、Copilot が参考にする例を案内できます。ここにあるパスは、リポジトリ ルートではなく命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング規約が記載されていますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc コメントとファイル先頭のコメント規約を追加します。

## リポジトリ全体に適用する規約を追加する

この演習で行う編集は、TSDoc コメントとファイルのコメント ヘッダーをコード内ドキュメントとして追加する規約です。後の演習で cloud agent が issue に取り組むとき、この規約を使います。

編集前にブランチを作成します。cloud agent は issue の対象ブランチにある命令を読み取りますが、ここでは更新を整理してコミットします。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を再度開きます。
3. 27 行目付近にある **Code formatting requirements** セクションを見つけます。コーディング規約は記載されていますが、生成された helper にコメントがなかった理由と同様、コード内ドキュメントの規約はありません。
4. 既存の規約の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルは全体的なガイダンス用のリポジトリ レベル (`.github/copilot-instructions.md`) と、特定の言語、ファイル種別、タスクを対象にした `*.instructions.md` のどちらにも作成できます。今回追加したドキュメント コメント規約のような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## 命令の更新をコミット、プッシュ、マージする

cloud agent は、issue の対象ブランチにある命令ファイルを読み込みます。次の演習で issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、命令の変更を `main` にマージしておく必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプル リクエストを作成してマージします。次の演習で issue を割り当てるときに、cloud agent がこの命令を使えるようになります。

> [!TIP]
> ワークショップで `main` に直接作業したい場合は、ブランチを作らず、`main` にコミットしても構いません。ここでは実際のプロジェクトに近い進め方を示すため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する方法を調べ、`.github/copilot-instructions.md` にリポジトリ全体の規約を追加しました。以降の演習で cloud agent が生成するプル リクエストをレビューすると、この規約が使われていることを確認できます。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用命令ファイル][instruction-files]
- [カスタム命令作成のベスト プラクティス][instructions-best-practices]
- [よりよい Copilot カスタム命令を作成する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
