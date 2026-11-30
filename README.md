# renovate-config

Mend Renovate の Inherited config。`org-inherited-config.json` の設定が、Renovate を入れた全リポジトリの設定に重ねて適用される(リポジトリの `renovate.json` が優先)。

- `schedule:monthly` + `timezone: "Asia/Tokyo"`: PR は毎月1日の 0〜4 時(日本時間)にまとめて作る。脆弱性の修正はスケジュールに関係なくすぐ作られる
- `group:allNonMajor`: major 以外の更新は1つの PR にまとめる。major はパッケージごとに別の PR
- `minimumReleaseAge: "3 days"`: 公開から3日未満のバージョンは提案しない(取り下げやサプライチェーン攻撃を避けるため。pnpm の minimumReleaseAge の既定1日より長い)
- patch・minor の更新と `lockFileMaintenance`(毎月1日にロックファイルを作り直す)は、CI が通れば自動でマージする。major は手でマージする
