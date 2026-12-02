---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときには、コンテキストが重要です。タスクを特定の方法で行う必要がある場合や、Copilot が知っておくべき背景情報がある場合は、そのコンテキストを参照できるようにします。[命令ファイル][instruction-files]を使うと、Copilot に作業内容だけでなく、その進め方も伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスを対象にした命令ファイルを使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のワークショップとは異なり、この演習ではプロンプトの「実行前と実行後」を比較しません。Copilot cloud agent は GitHub Issue に対して非同期で動作するため、リアルタイムで並べて効果を示すのが難しいためです。このワークショップの後半で cloud agent が作成するプルリクエストをレビューするときに、命令ファイルの影響を確認できます。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発方法に関するガイドラインと要件があります。たとえば、次のような内容です。

- データ レイヤーには、必ず単体テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- コードには TSDoc のドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを行うための情報を提供します。

### カスタム命令

カスタム命令を使うと、コンテキストや好みを Copilot に伝え、コーディング スタイルや要件を理解しやすくできます。コーディング規約、ライブラリ、コメントの書き方などを指定でき、提案やコード スニペットをより適切なものにできます。リポジトリ全体に適用する命令ファイルも、特定の種類のファイルやタスクに限定した命令ファイルも作成できます。

命令ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリのすべてのリクエストで Copilot に送られる単一の命令ファイルです。多くの Copilot Chat または CLI リクエストに関係する技術スタック、開発対象の概要、ベスト プラクティス、全体的なガイダンスなど、プロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類向けに作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの追加などに関するガイドラインを記載できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの命令と `applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準に基づく命令ファイルも[サポートしています][custom-instructions-support]。

### 命令ファイルを管理するためのベスト プラクティス

命令ファイルの作成について詳しく話し合うことは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。要点は次のとおりです。

- `copilot-instructions.md` には、開発対象、プロジェクト構成、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、ファイルの種類 (単体テスト、Astro コンポーネント、データ レイヤー) や特定のタスク向けの命令を記載します。
- 自然な言葉で、明確なガイダンスを書きます。コードの良い例と悪い例も示します。

命令ファイルの作成方法も、AI の使い方と同じくひとつではありません。実際に試しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した命令ファイルのセットを用意することをお勧めします。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの命令があります。
>
> Copilot に命令ファイルを生成してもらうこともできます。利用する環境によって操作は異なります (たとえば VS Code の **チャットの構成 → エージェントの命令を生成**や、Copilot CLI の `/init`)。このワークショップでは、必要な箇所でそれぞれの操作を説明します。
>
> テンプレートや出発点を探している場合は、命令ファイル、カスタム エージェントなどを集めたリポジトリ [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに用意された命令ファイルを読みましょう。中心となる `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の命令もあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドは、リポジトリ ルートからの相対 glob を指定します。ここでは、`**/*.test.ts` に一致するファイルなど、TypeScript のテスト ファイルに適用されます。
5. このプロジェクトで単体テストを作成する際の命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などの命令ファイルや、既存のプロジェクト ファイルへのリンクを確認します。命令ファイルのパスはリポジトリ ルートではなく、その命令ファイルを基準とした相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc コメントとファイル ヘッダーのルールを追加します。

## リポジトリ全体の標準を追加する

ここで行う編集は、コード内のドキュメントを TSDoc コメントとファイル レベルのコメント ヘッダーで記述する、プロジェクト全体のルールを追加することです。後の演習で Issue を割り当てると、cloud agent がこのルールを参照します。

編集の前に、作業ブランチを作成します。cloud agent は Issue の対象ブランチから命令を読み込みますが、編集を個別にコミットしておきます。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。コードの提案を改善するため、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールがありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準の直後に、次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの `.github/copilot-instructions.md` は全体的なガイダンスに、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` ファイルは詳細なガイダンスに使えます。今回追加したドキュメント コメントのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 命令の変更をコミット、プッシュ、マージする

cloud agent は、Issue が対象とするブランチから命令ファイルを読み込みます。次の演習で Copilot に Issue を割り当てるとき、Copilot は `main` からブランチを作成します。そのため、cloud agent が新しい命令を使えるように、変更を `main` に取り込む必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で Issue を割り当てると、cloud agent はこの命令を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業する場合は、ブランチを省略して `main` に直接コミットしてもかまいません。実際のプロジェクトと同じ流れを体験できるよう、この手順ではブランチを作成しています。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを得る方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このワークショップの残りで cloud agent が作成するプルリクエストをレビューするときに、その標準が適用されていることを確認できます。

次は[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot に適したカスタム命令を書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
