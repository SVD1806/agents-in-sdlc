---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

直近の演習では、ユーザー エクスペリエンスの改善や機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視できることも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがいくつかあります。このミッション コントロールから、開いているプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- cloud agent のタスクを監視するため、エージェント ページを確認します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

エージェントにハイ コントラスト モードを作成するよう割り当てた後、チームはライト モードも追加するよい機会だと気付きました。サイトのスタイルを更新して切り替え機能を追加しているので、同時に実装するのが合理的です。ハイ コントラストに加えてライト モードも追加するよう、エージェントの作業を方向付けます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインの両方に表示されるタスク一覧を確認します。Copilot に割り当てた次のようなタスクがあります。
   - コードベースのドキュメントを更新する
   - ゲーム変更用の API を生成する
   - Web サイトにハイ コントラスト モードを追加する
3. 実行中のタスクを 1 つ選択し、Copilot が実行したタスクを確認します。次のような操作があります。
   - リポジトリからコードをチェックアウトする
   - Copilot 用の環境を作成する
   - MCP サーバーを設定する
   - 割り当てられたタスクを完了するためのさまざまな手順を実行する

> [!NOTE]
> 表示される具体的な手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを表示し、進行状況をさらに監視できます。

## cloud agent の作業を方向付ける

実行中のタスクを確認できたので、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加しているセッションを選択します。具体的なタイトルは Copilot が使った名前と作業状態によって異なります。

   ![ミッション コントロール内のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが表示されるまで、数分間セッションを確認します。次のようなメッセージが表示されたら作業開始です。
3. **Copilot の作業中にアクティブなセッションを方向付ける**ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページの cloud agent タスク。作業中のセッションを方向付けるダイアログが強調表示されています](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に含めることを確認します。

## Copilot に作業を続けてもらう

前回と同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を完了すると、新しい依頼が作業の流れに反映されます。

この作業にも数分かかります。待っている間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して方向付けるための中心的な場所である、Copilot agents ページを確認しました。ミッション コントロールから、進行中および完了したタスクを追跡し、実行中の作業をレビューし、範囲の変更や追加のガイダンスを行うために進行中のタスクを方向付けられます。

次の概念を確認しました。

- ミッション コントロールとエージェント ページで cloud agent のタスクを監視する
- 進行中のセッションに追加機能を依頼する

Copilot がアクセシビリティ機能を作成している間に、次は Copilot が作成した[プルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
