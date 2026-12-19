# DHGS — デジタルハリウッド大学大学院の授業とラボ

白井暁彦が担当する授業とラボプロジェクトの公開サイトです。
公開先は https://akihiko.shirai.as/dhgs/ （Cloudflare Workers Static Assets）。

## 置き場と URL

| フォルダ | URL | 中身 |
|---|---|---|
| `docs/index.html` | https://akihiko.shirai.as/dhgs/ | 入口。白井のポートフォリオ（履歴書）サイト。授業でつくるサイトの手本でもある |
| `docs/archive/`・`docs/_posts/` | https://akihiko.shirai.as/dhgs/archive/ | 2021〜2025 年度の記録（Jekyll。以前の入口と講義の記事） |
| `docs/vr/` | （`/dhgs/vr/` は入口へ転送） | テクノロジー特論D（人工現実）の素材。`assets/`（入口と共用の CSS）、`code.html` ほか |
| `docs/vr/25/` | https://akihiko.shirai.as/dhgs/vr/25/ | DHGSVR25 受講生ポートフォリオ |
| `docs/vr/26/portfolio/` | https://akihiko.shirai.as/dhgs/vr/26/portfolio/ | DHGSVR26 課題3 ポートフォリオ紹介。授業の案内ページは置いていない（下書きは kaitas/DHGSVR の `dhgsvr26` ブランチと、このリポジトリの履歴にある） |
| `docs/archive/cail26-nobelengine/` | https://akihiko.shirai.as/dhgs/archive/cail26-nobelengine/ | NobelEngine（CAIL26 で使ったサンプル。旧 kaitas/CAIL26）。CAIL26 の成果のページは、まだ無い（`/dhgs/cail/` は空けてある） |

URL は小文字が正本です（`/dhgs/vr/`、`/dhgs/cail/`）。以前の `/DHGSVR/…`、`/DHGS/VR`、`/DHGS/CAIL`、`/dhgs/dhgsvr26/`、`/dhgs/VR21/…` は、Cloudflare 側の転送で新しい URL へ送ります。

## 経緯（2026-12-19 の統合）

別々だった公開リポジトリを、履歴ごとここへ集めました。

- [kaitas/DHGSVR](https://github.com/kaitas/DHGSVR)（`main` と `dhgsvr26`）→ `docs/vr/`
- [kaitas/CAIL26](https://github.com/kaitas/CAIL26)（サンプル）→ `docs/archive/cail26-nobelengine/`
- `kaitas/kaitas.github.io` の `dhgs/dhgsvr26/` → `docs/vr/26/portfolio/`

## 手元で確かめる

```sh
docker run --rm -v "$PWD/docs":/srv/jekyll:ro -v "$PWD/_site/dhgs":/out jekyll/builder:4 \
  sh -c 'gem install jekyll-theme-cayman jekyll-paginate --no-document -q; jekyll build --disable-disk-cache -s /srv/jekyll -d /out'
python3 -m http.server 8000 --directory _site   # http://localhost:8000/dhgs/
```

`docs/vr/` と `docs/cail/` の中は素の HTML なので、ビルドではそのまま写されます。

## 公開する

GitHub Pages は使いません。`main` に入れたあと、[kaitas/cf-shirai-as](https://github.com/kaitas/cf-shirai-as)（非公開）の
`scripts/build-akihiko-20261027.sh --deploy` が、このリポジトリを `akihiko.shirai.as/dhgs/` として配信します。

## 置かないもの

受講生の名簿・成績・文字起こし、Zoom のパスコード、API キー。受講生の作品は本人の了解を取ってから載せます。
