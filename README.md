# escapist-act

[Escapist](https://github.com/Aquaappl/Escapist)（private）の **ビルド専用ランナー**（public）。

Escapist への push で `repository_dispatch` を受け取り、public の macOS ランナーで Escapist を
checkout してビルドし、未署名 `.ipa` / `.tipa` を Artifact にアップロードする。
ビルドのロジック自体は Escapist 側の `scripts/build.sh` にあり、ここには置かない
（このリポは実行環境だけを提供する）。

## 使い方

- 自動: Escapist に push / `v*` タグ → ここの **Build Escapist** が走る。
- 手動: Actions → **Build Escapist** → Run workflow（`ref` を指定、既定 `main`）。

## 必要な secret

| secret 名 | 用途 |
|---|---|
| `ESCAPIST_SRC_TOKEN` | private の Escapist を checkout する PAT（scope: `repo`） |

設定手順は Escapist リポの `docs/build.md` 参照。
