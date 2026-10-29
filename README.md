# renovate-config

Mend Renovate の Inherited config。`org-inherited-config.json` の設定が、Renovate を入れた全リポジトリの設定に重ねて適用される。

- `minimumReleaseAge: "1 day"`: pnpm の minimumReleaseAge(既定1日)に合わせ、公開1日未満の版を提案しない
