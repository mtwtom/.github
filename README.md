# .github

自分のリポジトリで共通に使う Issue・PR のテンプレートを置くリポジトリ。

## 仕組み

GitHub は、リポジトリに Issue や PR のテンプレートがないとき、このリポジトリ（`<アカウント名>/.github`）のものを既定として使う。そのため、ここに置くだけで全リポジトリに反映される。

- このリポジトリが **public** でないと既定として使われない。
- リポジトリ側に自分の `.github/ISSUE_TEMPLATE/` があると、Issue テンプレートはそちらだけが使われる（PR テンプレートなども、ファイルごとに同じ）。
- `.github/workflows/` などの GitHub Actions の設定は引き継がれない。

## 収録内容

| ファイル | 内容 |
|---|---|
| `ISSUE_TEMPLATE/bug_report.yml` | 不具合の報告（ラベル `bug`） |
| `ISSUE_TEMPLATE/feature_request.yml` | 改善・追加の提案（ラベル `enhancement`） |
| `ISSUE_TEMPLATE/config.yml` | 空の Issue も作れるようにする設定 |
| `PULL_REQUEST_TEMPLATE.md` | PR の本文のひな形。タイトルは Conventional Commits の形式で書く |
