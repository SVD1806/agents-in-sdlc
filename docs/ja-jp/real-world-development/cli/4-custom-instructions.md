---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメントの標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときには、コンテキストが重要です。特定の方法でタスクを行う必要があるなら、その指針を Copilot が参照できるようにします。[命令ファイル][instruction-files]には、求めるコードだけでなく、その構成方法も記述できます。フィルタリングを実装したので、Copilot が使った命令を確認し、ドキュメントの標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの命令と、パスを対象にした命令ファイルがエージェントにどう適用されるかを確認します。
- コーディング標準に従うよう、命令ファイルを更新します。
- 命令ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys の開発チームには、開発方法に関するガイドラインと要件があります。たとえば、次のような内容です。

- コメントではコードを言い換えるのではなく、意図や自明ではない判断を説明します。
- `db/` と `src/lib/` にあるエクスポートされた関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。該当する場合は、注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントでは `Props` の契約を文書化し、関連するコードが変わったらコメントも最新の状態に保ちます。
- 既存のフォーマットと lint のガイダンスを維持します。

命令ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行するための情報を提供します。

## 命令ファイル

カスタム命令を使うと、コンテキストや好みを Copilot に伝え、コーディング スタイルや要件を理解しやすくできます。ライブラリや規約、コメントの書き方などを指定でき、提案やコード スニペットをより適切なものにできます。リポジトリ全体に適用する命令ファイルも、特定の言語、ファイルの種類、タスクに限定した命令ファイルも作成できます。

命令ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリのすべてのリクエストで Copilot に送られる単一の命令ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルの種類、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の命令形式への対応状況は環境によって異なります。形式を利用する前に、[カスタム命令の対応状況リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム命令ファイルを確認する

スターター プロジェクトには、すでに命令ファイルが含まれています。変更を加える前に、既存のファイルを見て、命令による影響を確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく)、`.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この命令は、リポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどに関する命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この値は、命令が適用されるファイルを決める glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの命令ファイルや既存プロジェクト ファイルへのリンクを確認します。大きな命令セットを小さく再利用可能なファイルに分け、参考例を示せます。

## チームのガイダンスに合わせて命令ファイルを更新する

既存のファイルはよい出発点ですが、まだ不足があります。新しく生成する TypeScript に TSDoc コメントを追加するよう、主要な `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。フィルタリングの会話を終了して再開すると、機能のコンテキストを保ったまま、新しいガイダンスを読み込めます。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルタリングの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、その説明がコードに合っていることを確認します。

## まとめと次のステップ

Copilot CLI がコンテキストを読み込む方法を確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリの命令と、パスを対象にした命令ファイルがエージェントにどう適用されるかを確認しました。
- コーディング標準を適用するよう命令ファイルを更新しました。
- 命令ファイルがコードに与える影響を確認しました。

次は[再利用可能な `quality-checks` スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して実行できるようにします。

## リソース

- [Copilot CLI にカスタム命令を追加する][instruction-files]
- [カスタム命令の対応状況][custom-instructions-support]
- [効果的なカスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
