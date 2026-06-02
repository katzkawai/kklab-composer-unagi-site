# 浜名湖うなぎ紹介サイト

静岡県・浜名湖のうなぎ文化を紹介する静的Webサイトです。汽水湖の環境、養殖、食べ方、観光情報などを1ページでまとめています。

本サイトは **Grok** と **Composer 2.5** で作成されました。

## リポジトリの内容

| パス | 説明 |
|------|------|
| `index.html` | トップページ（全セクションのHTML） |
| `css/style.css` | レイアウト・配色・レスポンシブスタイル |
| `js/main.js` | モバイルナビ、スクロール時ヘッダー制御 |
| `README.md` | 本ドキュメント |

### ページ構成

- **ヒーロー** — サイトの導入とCTA
- **浜名湖とは** — 汽水湖と地域の概要
- **うなぎ文化** — 歴史のタイムライン
- **養殖のしくみ** — 稚魚・汽水・出荷の3項目
- **味わい方** — 蒲焼・白焼き・ひつまぶし・土用の丑
- **訪ねる** — アクセス・楽しみ方・お土産
- **フッター** — 免責・著作表示

### 技術スタック

- ビルドツールなし（プレーンHTML / CSS / JavaScript）
- フォント: [Google Fonts](https://fonts.google.com/)（Noto Sans JP / Noto Serif JP）
- 外部依存: フォント読み込みのみ（オフライン時はシステムフォントにフォールバック）

## ローカルでの表示

リポジトリのルートで簡易HTTPサーバーを起動し、ブラウザで `index.html` を開きます。

```bash
cd kklab-composer-unagi-site
python3 -m http.server 8765
```

ブラウザで http://127.0.0.1:8765/ を開いてください。

`index.html` をファイルとして直接開くこともできますが、一部のブラウザでは相対パスの挙動が異なる場合があります。

## 公開サイト（GitHub Pages）

`main` ブランチのルートから GitHub Pages で配信しています。

| 用途 | URL |
|------|-----|
| 公開サイト（カスタムドメイン） | https://katzkawai.org/kklab-composer-unagi-site/ |
| GitHub Pages（リダイレクト） | https://katzkawai.github.io/kklab-composer-unagi-site/ |
| リポジトリ | https://github.com/katzkawai/kklab-composer-unagi-site |

`main` へプッシュすると、数分以内にサイトが更新されます。

## 更新履歴

### 2026-06-02

- **README を更新** — Grok + Composer 2.5 で作成した旨を追記
- **GitHub Pages を有効化** — `main` ブランチ `/` から公開（上記URLで配信）
- **README.md を追加** — リポジトリ概要・構成・起動方法・更新履歴を記載
- **初回リリース**（コミット `d97aba0`）— 浜名湖うなぎ紹介サイト一式を追加
  - `index.html` — 日本語コンテンツ、セマンティックHTML、アクセシビリティ対応
  - `css/style.css` — 和風配色、レスポンシブ、モーション軽減対応
  - `js/main.js` — ハンバーガーメニュー、スクロール時ヘッダー

## ライセンス・注意

本サイトは文化紹介を目的としています。店舗情報・価格・営業状況は各事業者へご確認ください。