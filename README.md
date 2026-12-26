# .github

このリポジトリは org の [デフォルトコミュニティヘルスファイル](https://docs.github.com/ja/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file-for-your-organization) を提供する。

- `.github/ISSUE_TEMPLATE/`: appetite欄付きの汎用Issueテンプレート。個別リポが独自のISSUE_TEMPLATEを持たない場合に自動適用される
- `docs/INCIDENT_TEMPLATE.md`: インシデント記録の5項目テンプレート(症状/初動/根本原因/再発防止策/横展開先)。GitHub側の自動継承対象外のため、各リポからは手動でリンク参照する

正本の背景・設計判断は flipslidersand-labs/qa-workflows#37 を参照。

## Status / 現状

- Updated: 2026-12-26
- Stage: Holds the default issue templates for the organization and a template for incident records. The content was added on 2026-09-13; later changes only touched docs and CI.
- Next: Nothing is planned.

- 更新日: 2026-12-26
- 段階: 組織の各リポで使う issue のひな形と、障害記録のひな形を置いている。中身は 2026-09-13 に入れたもので、その後は文書と CI の手直しだけ。
- 次にやること: 決まった予定はない。
