# 手を入れるときに / Contributing

## 日本語

issue も pull request も受けます。
登録も支払いも要りません。

### 知らせ方

- 内容の誤りや検査の偽陽性は、issue で知らせます。様式があれば、それを使います。
- 安全の問題は、[SECURITY.md](SECURITY.md) の窓口で受けます。公開の issue では受けません。
- 行動規範は [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)、問い合わせの窓口は [SUPPORT.md](SUPPORT.md) にあります。

### フォークから変更を出す手順

1. このリポジトリをフォークし、枝を切ります。
2. 変更したら、下の検査を手元で回します。
3. pull request を出し、雛形の欄を埋めます。

### 手元で回す検査

```
node verification/check.js
```

CI も同じ検査を回します。

### 受けられない変更

- 生成物を手で直す変更。生成物があるときは、生成元を直します。
- 公開済みの論文の PDF を変える変更。誤りは正誤表で直します。
- 検査の期待値を、通すために変える変更。

運営者は一人です。
運営者のほかの人が書いた issue・コメントは、Claude を含むどの言語モデルにも渡しません。

## English

Issues and pull requests are welcome.
No registration or payment is needed.

### How to report

- Report an error in the content or a false positive in a check as an issue, using its form if there is one.
- Security problems go to the contact in [SECURITY.md](SECURITY.md), not to a public issue.
- The code of conduct is in [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md); where to ask is in [SUPPORT.md](SUPPORT.md).

### Proposing a change from a fork

1. Fork this repository and create a branch.
2. Run the checks below locally.
3. Open a pull request and fill in the template.

### Checks to run locally

```
node verification/check.js
```

CI runs the same checks.

### Changes that cannot be accepted

- Hand edits to generated files; where a file is generated, edit its source.
- Changes to published paper PDFs; errors are corrected in the errata.
- Changes to a check's expected values made only to let it pass.

The repository is run by one person.
Issues and comments written by anyone other than the operator are not passed to any language model, Claude included.
