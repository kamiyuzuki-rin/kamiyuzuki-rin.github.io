# 上柚木りん制作所 公式サイト

「上柚木りん制作所」の公式サイト（静的サイト）です。GitHub Pages での公開を想定しています。

## 構成

- `index.html` — 1ページ構成の本体（制作所について／作品・プロジェクト／リンク集／お問い合わせ）
- `assets/style.css` — スタイルシート（外部依存なし、レスポンシブ対応）

## ローカルでの確認

```bash
cd kamiyuzuki-site
python3 -m http.server 8000
# ブラウザで http://localhost:8000 を開く
```

## GitHub Pages への公開手順（未実施）

1. GitHub にログインし、新規リポジトリを作成する（例: `kamiyuzuki-site`、またはユーザーサイト用に `<ユーザー名>.github.io`）
2. このディレクトリをそのリポジトリへ push する
3. リポジトリの Settings → Pages で、公開ブランチ（`main`）とフォルダ（`/ (root)`）を選択する
4. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される

※ 公開作業には GitHub アカウントへのログインが必要です（本リポジトリ作成時点では未実施）。
