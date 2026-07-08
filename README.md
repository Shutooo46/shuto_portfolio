# shuto_portfolio

shuto46 のポートフォリオサイト。プレーンな HTML / CSS / JS のみで構築したシンプルな 1 ページ構成です。

## 構成

```
.
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
└── assets/
```

## ローカルでの確認

ビルド不要です。`index.html` をブラウザで開くか、簡易サーバーを立てて確認できます。

```bash
python3 -m http.server 8000
```

## GitHub Pages で公開する場合

1. GitHub のリポジトリ設定 → Pages
2. Source を `Deploy from a branch`、Branch を `main` / `root` に設定
3. 数分後に `https://Shutooo46.github.io/shuto_portfolio/` で公開されます
