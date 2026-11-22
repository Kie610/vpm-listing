# Agent handoff v1

updated: 2026-08-19
repo: D:/GitHub_WorkSpace/VRC/vpm-listing (origin = github.com/Kie610/vpm-listing)
work_branch: main
upstream: origin/main (同期済み)
base: main@e094b30
goal: 公開パッケージの VPM listing を配信する

## State

complete:
- C: `source.json` へ 3 つのリポジトリを登録済み — Kie610/kie-mergeable-toggle, Kie610/kie-aps-gate, Kie610/kie-apl-menu-target
- C: GitHub Pages で https://kie610.github.io/vpm-listing/index.json を配信

verified:

not-run:
- C: none

## Decisions

- C: kieBitPack は登録しない。有償・再配布禁止で、LICENSE 第4条第1項が更新配信リポジトリ URL の第三者開示を禁じるため、公開 listing と両立しない (2026-08-18)

## Next

- 公開パッケージを増やしたとき `source.json` の `githubRepos` へ足す blocked-by: none

## Paths

- C: `source.json` — 収録するリポジトリの一覧
- C: `.github/workflows/build-listing.yml` — Release を収集して index.json を作る
- C: `Website/` — 利用者向けの案内ページ

## Resume protocol

1. `AGENTS.md` を読む。
2. `git fetch` で origin/main との差を確かめてから作業する。
