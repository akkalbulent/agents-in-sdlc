---
title: "演習 2 - Copilot エージェント モードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの単純な更新でも、通常は複数のファイルを変更し、テストの実行などの作業が必要です。開発者は、必要なファイルを探し、変更を行い、テストを実行し、デバッグし、見落としたファイルを見つけて、さらに更新するという作業を繰り返します。作業は次々と続きます。

こうした場面で役立つのが Copilot エージェント モードです。

Copilot エージェント モードは、IDE 内でより自律的に作業するように設計されています。まず既存のプロジェクト構造を調べ、必要な更新を行い、テストなどのタスクを実行し、問題が見つかると自動的に修正するという、開発者に似た動作をします。エージェント モードを使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードとクラウド エージェントは異なるエクスペリエンスを提供します。エージェント モードは IDE 内でタスクを実行するため、短いフィードバック サイクルでやり取りできます。クラウド エージェントは、チームの一員のように非同期で作業し、Issue やプル リクエストを通じてやり取りするプログラミング パートナーです。

この演習では、次の方法を学びます。

- Copilot エージェント モードでプロジェクトを調査し、関連ファイルを特定して、複数のファイルにまたがる変更を調整する。
- GitHub Copilot エージェント モードで UI とデータ レイヤーの両方にまたがる機能を実装する。
- コードベースにマージする前に、Copilot エージェント モードが生成した変更とテストをレビューする。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリやパブリッシャーで絞り込めるようにします。前の演習ではパブリッシャー用のヘルパーを追加しました。今回は Copilot を使って、残りのデータ レイヤー、UI、テストの作業を完成させます。

## Tailspin Toys の Web サイトを実行する

変更を行う前に Tailspin Toys の Web サイトを確認し、現在の機能を把握しましょう。

このサイトは開発者向けのテーマを持つボード ゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページは frontmatter から Drizzle ORM を使ってローカルの SQLite データベースを直接クエリします。独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` にあり、インタラクティブな動作には標準の DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

Web サイトを簡単に実行できるように、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespaces では、次の手順を実行します。

1. Codespace に戻ります。前の演習後なので、`main` にいるはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、Codespace 内に新しいターミナルを開きます。
3. フィルタリング作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を含むメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで Astro サーバーのアドレス `http://localhost:4321` を選択します。Mac では <kbd>Command</kbd>、Windows/Linux では <kbd>Ctrl</kbd> を押しながら選択して、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは Web サーバーをホストしている Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **ホーム ページ:** タイトル、画像、説明を含むボード ゲームの一覧を表示します。
- **ゲーム詳細ページ:** ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は動作しますが、機能を追加したいと考えています。まずバックログを確認しましょう。テンプレートからプロジェクトを作成したときに、Issue のバックログが自動的に用意されています。GitHub Copilot にそれらの項目を表示するよう依頼します。

1. Chat ビューのエージェント選択メニューから **Agent** を選択します。**Agent** エージェントは、複数のファイルにまたがる変更を自律的に計画・実装し、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント選択メニューのスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 使用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は特定のモデルを推奨していません。作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。コードの提案に一貫性を持たせ、体験を揃えることが目的です。ただし、大規模言語モデルは確率的に動作するため、ワークショップの例とは異なる提案が表示されることがあります。これは通常の動作であり、想定されています。

> [!NOTE]
> 大規模言語モデルの確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信して、Issue のバックログを表示するよう依頼します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーに最も役立つと考える順に、項目を優先順位付けしていることを確認してください。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、Copilot にコンテキストを与える指示ファイルを確認しましょう。Web サイトへの機能追加方法を説明する、[UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使用します。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関する全体的なガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、ファイルの種類ごとの指示へのリンク。

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクト ファイルを参照できます。パスは指示ファイルの場所からの相対パスです。これにより、指示を再利用し、大きな指示セットを小さく管理しやすい部分に分割し、例やテンプレートを参照できます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、アプリケーションに少なくとも 3 つの独立した更新が必要です。

- データ レイヤー (`src/lib/`) のフィルタリング ロジックを追加または改善します。
- フィルタリングの動作を確認するテストを追加または更新します。
- ゲーム一覧ページを更新し、フィルタリング UI を追加します。

さらに、コードベースにマージする前にテストを実行し、成功させる必要があります。Copilot エージェント モードでこれらの作業を実行できます。機能を追加しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、指示ファイルを追加します。

   ![UI 指示ファイルを選択する例のスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択メニューで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択メニューのスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. 次のプロンプトを使い、バックログの関連 Issue に基づいて機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを見つける様子を確認します。データ レイヤーのヘルパー、UI、テストを見つけた後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクト ファイルを調査しているスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行など複数の作業を行います。タスクやコードベースの複雑さによっては数分かかります。処理中にエディターに **Keep** と **Undo** が表示される場合があります。Copilot の完了後、すべての変更に対してどちらかを選べるため、作業中に選択する必要はありません。

7. Copilot に促されたら **Continue** を選択してテストを実行します。

   ![Copilot Chat にテスト実行の確認ダイアログが表示されたスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はコード生成とテストを繰り返し、タスクを完了してエラーが見つからなくなるまで作業します。

   ![Copilot エージェント モードのチャット セッションが完了したスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードを確認し、問題がないか調べます。

> [!CAUTION]
> Copilot や AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新しい機能を試します。
11. すべてが動作し、コードのレビューも完了したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot エージェント モードを使って Tailspin Toys の Web サイトに機能を追加する方法を学びました。次の方法を確認しました。

- GitHub Copilot エージェント モードで UI とデータ レイヤーの機能を実装する。
- Copilot エージェント モードでプロジェクトを調べ、関連ファイルを特定して、複数のファイルにまたがる変更を調整する。
- コードベースにマージする前に、Copilot エージェント モードが生成した変更とテストをレビューする。

次は [Playwright MCP サーバーで機能をテスト][next-lesson]し、プル リクエストを作成します。

### 追加の演習: ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になる場合があります。この演習で学んだことを使い、Copilot にページネーションの実装を依頼します。次の点を検討してください。

- 既存の指示ファイルを使うなど、ベスト プラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定にするかなど、ページネーションの実装方法を検討します。
- 希望どおりの実装を生成できるよう、プロンプトに必要なガイダンスを含めます。
- GitHub Copilot に変更を依頼したりコンテキストを提供したりして、何度かやり取りする必要がある場合があります。これは Copilot を使った通常のワークフローです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
