# AGENTS.md — kaitas/dhgs

- 公開リポジトリ。白井暁彦個人のもの（AICU の業務リポジトリではない）。
- 公開先は https://akihiko.shirai.as/dhgs/ 。**GitHub Pages では公開しない。**配信は `kaitas/cf-shirai-as` の `scripts/build-akihiko-20261027.sh --deploy`（人が実行する）。
- 構成と URL の対応は README.md の表が正本。URL は小文字（`/dhgs/vr/`、`/dhgs/cail/`）。
- `docs/` は Jekyll の入力。`docs/vr/`・`docs/cail/` の中は素の HTML で、先頭に `---`（front matter）を付けない。
- 大文字と小文字だけが違うフォルダ名・permalink を作らない（macOS でビルドすると片方が消える）。
- フォルダの中の `AGENTS.md`（`docs/vr/AGENTS.md`、`docs/archive/cail26-nobelengine/AGENTS.md`）は、その中の作り方の決まり。公開の手順はこのファイルが優先する。
- `docs/archive/cail26-nobelengine/` を変えたら `node docs/archive/cail26-nobelengine/scripts/validate.mjs` を通す（PR では CI が走る）。
- 受講生の個人情報・文字起こし・パスコード・鍵を置かない。
