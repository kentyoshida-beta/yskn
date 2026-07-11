# yskn — Kent Yoshida の個人ウェブサイト

シンプルな静的サイトです。ビルド不要で、`index.html` 1ファイルで完結しています。

## ローカルで確認する

ブラウザで `index.html` を開くだけです。ローカルサーバーを使う場合:

```sh
python3 -m http.server 8000
# → http://localhost:8000
```

## GitHub Pages で公開する

1. リポジトリの **Settings → Pages** を開く
2. **Source** を「Deploy from a branch」にする
3. Branch にこのブランチ(またはマージ後の `main`)と `/ (root)` を選んで保存
4. 数分後に `https://kentyoshida-beta.github.io/yskn/` で公開されます

## カスタマイズ

コンテンツはすべて `index.html` に直接書かれています。

- **自己紹介文**: `#about` セクション
- **興味・関心**: `#interests` セクションのチップ
- **プロジェクト**: `#work` セクションのカード
- **連絡先**: `#contact` セクション
- **配色**: `<style>` 内の `:root` のCSS変数(ダークモード自動対応)
