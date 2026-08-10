# Kie VPM Listing

ALCOM / VCC に追加する VPM リポジトリ。

- リポジトリ URL: `https://kie610.github.io/vpm-listing/index.json`
- 中身は `source.json` の `githubRepos` に並べたリポジトリの GitHub Release を
  自動でインデックスしたもの。パッケージを追加したいときは `githubRepos` に
  `オーナー/リポジトリ名` を1行足して push するだけ。

## 初回セットアップ（GitHub 側で1回だけ）

1. このフォルダを `Kie610/vpm-listing` として **public** で push。
2. Settings → Pages → Build and deployment → Source を **GitHub Actions** に変更。
3. Actions タブから `Build Repo Listing` を手動実行。
4. `https://kie610.github.io/vpm-listing/` が開けばOK。

## alpha / beta の扱い

`package.json` の `version` を `0.1.0-beta.1` のように semver の prerelease 形式に
すると、listing 上も prerelease として並ぶ。ALCOM 側では
**Select Packages → Show Prerelease Packages** をオンにしたときだけ見える。
安定版だけを他人に見せたまま、自分は beta を拾える。

## 反映タイミング

パッケージ側で Release を切ってもこのリポジトリには何も push されないため、
listing の再ビルドは **1日1回のスケジュール実行**か、Actions からの手動実行で行う。
すぐ反映したいときは手動実行する。
