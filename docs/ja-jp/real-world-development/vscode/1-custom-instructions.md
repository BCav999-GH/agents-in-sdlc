---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot にコンテキストを伝える方法はいくつかあります。特に重要なのは、コード生成に関するガイダンスを提供する [instruction file][instruction-files] です。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス単位で適用される instruction file を通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- *現在の*指示で、フィルタリングに使う最初のデータ部分 (publishers helper) を生成します。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する標準を追加します。
- 同じプロンプトをもう一度実行して、生成されたコードが新しい標準に従う様子を確認します。
- 指示の更新とフィルタリングの基盤を `main` にコミットし、次の演習で Copilot が利用できるようにします。

> [!CAUTION]
> 生成されたコードは、設定した標準から外れることがあります。Copilot は非決定的に動作します。この演習では、指示を更新したあとに振る舞いがどう変わるかを確認します。出力を 1 文字ずつ一致させることが目的ではありません。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のようなものです。

- データレイヤーには、常にユニットテストが必要です。
- UI はダークモードにし、現代的な印象にする必要があります。
- コード内のドキュメントは、TSDoc の doc comment として記述します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントブロックを追加します。

Instruction file を使うと、これらのプラクティスに沿ってタスクを実行するために必要な情報を Copilot に伝えられます。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストや好みを伝え、コーディングスタイルや要件を理解させられます。これにより、より関連性の高い提案やコードスニペットを得られます。好みのコーディング規約、ライブラリ、コードに含めたいコメントの種類などを指定できます。リポジトリ全体に適用する指示も、特定のファイル種別に適用する指示も作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、このリポジトリに対する**すべての**リクエストで Copilot に送信される単一の instruction file です。使用する技術スタック、開発中のものの概要、ベストプラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクトレベルのコンテキストを記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に対して作成できます。TypeScript や Astro などの特定の言語、UI コンポーネントの作成やユニットテストの追加といったタスクのガイドラインを記述できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの instruction file と、`applyTo` フロントマターが設定された `*.instructions.md` ファイルの両方を使います。
>
> Copilot は [ほかの標準に基づく instruction file][custom-instructions-support] もサポートしており、AGENTS.md や CLAUDE.md ファイルも利用できます。

### Instruction file を管理するためのベストプラクティス

Instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。ただし、サンプルプロジェクトの例は代表的な方法を示しています。概要は次のとおりです。

- `copilot-instructions.md` には、開発中のもの、プロジェクトの構造、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスを記述します。
- `*.instructions.md` ファイルには、ファイル種別（ユニットテスト、Astro コンポーネント、データレイヤー）や特定のタスク向けの指示を記述します。
- 自然な言葉で、明確に説明します。望ましいコードと望ましくないコードの例を示します。

Instruction file の作成にも AI の利用にも、唯一の正解はありません。試しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した instruction file のセットを用意しましょう。このプロジェクトでは、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルを確認できます。
>
> Copilot に instruction file を作成させることもできます。各製品で方法は異なります。たとえば VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使います。詳細は、それぞれのハーネスで該当する箇所を説明します。
>
> テンプレートや出発点を探している場合は、instruction file、カスタムエージェントなどのリソースを集めたリポジトリ [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる instruction file を確認します。中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらの内容は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する instruction file があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドには、指示を適用するファイルを決める glob パターンが設定されています。このパターンはリポジトリのルートからの相対パスです。この例では、`**/*.test.ts` に一致するファイルなど、TypeScript のテストファイルが対象です。
5. このプロジェクトのユニットテスト作成に特化した指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などのほかの instruction file や、プロジェクト内の既存ファイルへのリンクを確認します。大きな指示セットを小さく再利用しやすいファイルに分け、コード生成時に Copilot が従う例を示せます。（ここに記載されたパスはリポジトリのルートではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc の doc comment とファイルコメントヘッダーのルールを追加します。

## 変更用ブランチを作成する

ここではベストプラクティスに沿って、変更用のブランチを作成します。

1. 前の演習で使用した codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。演習ごとにモードとモデルの選択が異なるため、該当する手順で説明します。

カスタム指示の効果を確認するため、まず現在の instruction file を使ってプロンプトを送信します。その後、指示を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習で開いたエディタータブを閉じ、Copilot が必要なコンテキストだけを使うようにします。
2. Copilot に helper の配置先を伝えるため、`src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェント一覧で **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べて、コードを更新します。helper ファイルとテストなど、複数のファイルを変更する場合があります。
6. 提案された helper が、最初の引数に `db` client を受け取り、型付きの publishers 配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードに TSDoc の doc comment とファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。重要なのは、指示を更新した後に動作の一貫性が向上することです。

## リポジトリ全体に適用する標準を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を伝えるためのファイルです。コーディング標準を記述し、コード提案の質を高めましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準は記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準の直後に、次の Markdown 行を追加し、ファイルコメントヘッダーと TSDoc の doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は、全体的なガイダンス用のリポジトリレベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。ここで追加した doc comment のルールなど、プロジェクト全体に適用する標準にはリポジトリレベルのファイルが適しています。

## プロンプトをもう一度実行して違いを確認する

1. Copilot Chat に戻って **New Chat** を選び、コンテキストをクリアします。
2. `src/lib/publishers.ts` をもう一度開き、Copilot に対象ファイルを認識させます。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

このように Copilot を新しいプロジェクト標準に従わせ、次の演習の基礎となる実際のコードに適用しました。

## 指示とブランチをコミットする

Instruction file もほかのアセットと同じように、ソース管理で管理します。指示とブランチをコミットしてリポジトリに push しましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、指示の更新と helper の変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. ターミナルで指示の更新と helper の基盤をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更（テストなど）が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルからブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したので、バックログにあるドキュメント標準の Issue に関連付けてプルリクエストを作成します。手動で行う代わりに、プロジェクトに接続済みの GitHub ツールを使って Copilot に依頼できます。Issue を見つけ、解決するプルリクエストを作成し、マージさせます。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、これが初めてです。プロジェクトテンプレートでは GitHub のツールがあらかじめワークスペースに接続されています。Copilot が初めてツールを使うとき、VS Code から GitHub へのサインインを求められることがあります。案内に従って認証してください。後の演習では、この接続の仕組み (Model Context Protocol) を学びます。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント一覧で **Agent** が選択されていることを確認します。
3. 指示ファイルを更新する Issue を見つけ、現在のブランチから PR を作成するよう Copilot に依頼します。指示の更新と、今後のフィルタリング作業に向けた publishers helper の基盤の両方を説明に含めます。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が GitHub 上の操作を許可するよう求めたら、コマンドを確認し、問題がなければ **Allow** を選択します。
5. PR が作成されたら、Copilot にマージを依頼し、ブランチを main に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Copilot が GitHub 操作とシェルコマンドを実行する許可を求めたら、コマンドを確認し、問題がなければ **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを得る方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の指示を使ってコード生成のプロンプトを送り、Copilot が生成した内容を確認しました。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する標準を追加しました。
- 同じプロンプトを再送信し、生成されたコードが新しい標準に従う様子を確認しました。
- 次の演習で作業を続けられるよう、指示の更新と helper の基盤を `main` にコミットしました。

次は、[エージェントモード][next-lesson]を使って、コードベース全体にまたがる新しい機能を Copilot に追加させます。

## リソース

- [GitHub Copilot のカスタマイズに使う instruction file][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [個人用の GitHub Copilot カスタム指示][personal-instructions]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
