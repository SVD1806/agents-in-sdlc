---
title: "レッスン 10 - 振り返りと次のステップ"
description: "App のワークフロー、2 つの PR マイルストーン、キャンバス演習、再利用可能な品質プラクティスを振り返り、追加のリソースを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot app を使い、Tailspin Toys で一連のワークフローに取り組みました。次のことを行いました。

- リポジトリを接続し、アプリのワークスペースと用意されたバックログを確認して、クイック チャットを試しました。
- 星評価に対象を絞ったセッションを開始し、ブラウザーで結果をレビューして、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリングの Issue から始め、**Plan** モードでアプローチを決め、**Autopilot** モードで実装し、**Interactive** モードでレビューしました。
- カスタム命令でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 要件、カバレッジ、スキルの結果、ブラウザーでの根拠を評価する品質保証 (QA) カスタム エージェントを作成して選択しました。
- フィルタリングの変更全体をレビューし、2 つ目の PR に **Agent Merge** を許可しました。
- 既存の Database Explorer キャンバスを使い、リポジトリに保存するトリアージ用キャンバスを作成してテストしました。

## 作成したもの

このワークショップには 2 つの PR マイルストーンがあります。どちらも、更新した `main` から専用ブランチを作成して進めます。

1. **星評価:** ゲーム カードに既存の `starRating` と、評価がないことを示す状態を表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、命令を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルタリングの計画から PR の作成までは、同じセッション、worktree、ブランチを使いました。ワークショップを簡潔にするため、この作業を 1 つの PR にまとめました。その後、PR ワークフローを繰り返さずに、既存の Database Explorer を使い、リポジトリに保存するトリアージ用キャンバスを作成しました。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を使った Copilot のブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QA はこれらの結果と、要件およびテスト カバレッジのレビューをまとめました。

追加するテストは、実際の不足を補うものであるべきです。QA を実行しても新しいテストが不要な場合、それが正しいこともあります。ツールの不足、スキップされたチェック、失敗は明示すべきブロッカーであり、成功ではありません。マージを許可する前にコードと根拠をレビューし、変更後は影響を受ける根拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業の結果を左右します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定して、キャンバスを作成しました。これらのカスタマイズをセッション間で再利用し、チームのニーズに合わせて調整してください。命令は標準を設定し、スキルは繰り返し実行できるタスクを説明し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続し、キャンバスは共有の対話型領域を提供します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。構築の前に進め方を考えるには **Plan**、対象を絞った変更で作業に関わり続けるには **Interactive**、範囲が明確で独立したタスクに限って **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業には推論能力の高いモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。何を、なぜ、どのように作りたいのかを明確に説明すると、結果が大きく変わります。本格的なセッションに進む前にアイデアの範囲を決める場として、Quick chats が役立ちます。

## さらに確認する

基本的なワークフローを学びました。次の機能も確認してみてください。

- 繰り返しまたはオンデマンドのタスク (最近の作業の要約など) に使う [**Automations**][using-automations]。導入前にスケジュール、権限、範囲をレビューしてください。自動化の作成は次のステップであり、このワークショップの一部ではありません。
- 構築前に問題について話し合い、質の高いフィードバックを得る **Rubber duck**。
- セッションで起きたことの記録を生成する [`/chronicle`][chronicle]。
- Ollama、Foundry Local、LM Studio を介したローカル モデルなど、独自のプロバイダーのモデルを使う [Bring your own key (BYOK)][byok]。
- アプリを開き、リポジトリ、セッション、プロンプトに直接移動する [Deep links][deep-links]。

## 次のステップ

ツールを使いこなす一番の方法は、使い続けることです。本番コード、趣味のコード、長年作りたいと思っていた小さなアプリなどで活用してください。チームで学んだことを共有し、ほかの人からも学びましょう。ドキュメントも引き続き確認してください。

GitHub Copilot エコシステムをさらに学ぶ場合は、[VS Code ワークショップ][vscode-workshop]、[Copilot CLI ワークショップ][cli-workshop]、または [cloud agent ワークショップ][cloud-workshop]を確認してください。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app をカスタマイズする][customize]
- [Automations を使う][using-automations]
- [Canvas extensions を使う][canvas-docs]

[vscode-workshop]: ../../vscode/
[cli-workshop]: ../../cli/
[cloud-workshop]: ../../cloud/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[customize]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[using-automations]: https://docs.github.com/copilot/how-tos/github-copilot-app/using-automations
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[chronicle]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle
[byok]: https://docs.github.com/copilot/how-tos/github-copilot-app/use-byok-models
[deep-links]: https://docs.github.com/copilot/how-tos/github-copilot-app/open-with-deep-links
