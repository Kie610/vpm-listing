# Agent instructions

Kie の VPM listing（`com.kie.vpm`）のリポジトリ。**ここは配信の入口であって、
パッケージの実装を持たない。**

## Scope and precedence

ユーザーの明示指示、この文書、既存の設定、の順に優先する。
ワークスペース全体の振り分け規則は `../AGENTS.md` にある。

## 何をしているリポジトリか

- `source.json` に登録した GitHub リポジトリの Release を、Actions の
  `Build Repo Listing`（`.github/workflows/build-listing.yml`）が収集する
- 生成物は GitHub Pages で `https://kie610.github.io/vpm-listing/index.json` として配信される
- `Website/` は利用者向けの案内ページ

## Project contract

**この listing の URL は利用者の VCC / ALCOM へ登録される。** 一度配ったら差し替えが
効かないので、次を変えない。

- listing の `id`（`com.kie.vpm`）と `url`
- 既に配信したパッケージ ID とバージョンの組み合わせ。**公開済みバージョンを取り下げると、
  それを入れている利用者のプロジェクトが解決不能になる**

## 収録するパッケージ

`source.json` の `githubRepos` に足すことで収録される。

- **公開パッケージだけを載せる。** kieBitPack（`com.kie.kie-bit-pack`）は有償・再配布禁止で
  リポジトリもプライベートなので、**ここへ登録しない**（2026-08-18 決定）
- 収録先リポジトリに Release が無いと、その分は listing に表示されない

## Safety and truth

- 明示的な権限なしに push、Actions の実行、Pages の設定変更を行わない。**push した時点で
  公開物が変わる**
- `index.json` を手で書かない。生成物である
- 収録を外す判断は利用者への影響を伴う。実行前にユーザーへ確認する

## Handoff maintenance

現在の状態は `HANDOFF.agent.md` が正本。作業メモをワークスペース直下へ置かない。
