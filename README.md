# Miki Fabbri — Portfolio Website

Official portfolio website for artist **Miki Fabbri** (`mikifabbri.com`).  
Built with a minimalist static HTML/CSS structure to keep the focus on the artwork.

アーティスト **Miki Fabbri** の公式ポートフォリオサイト（`mikifabbri.com`）のソースコードです。  
作品そのものが引き立つよう、余白を活かしたシンプルな静的HTML/CSS構成で作成しています。

---

## Structure / ファイル構成

```text
├── index.html      # Main page (Featured artwork / 代表作)
├── art.html        # Art gallery (All works / 作品一覧)
├── about.html      # Artist bio & exhibitions (プロフィール・展示歴)
├── contact.html    # Contact information & SNS (連絡先)
├── style.css       # Shared stylesheet (全ページ共通デザイン)
├── README.md       # Project documentation (このファイル)
└── images/         # Artwork image files (作品画像フォルダ)

---

## How to Update / 更新方法

### Adding a New Artwork / 新しい作品を追加するとき
1. Upload the image file (`.jpg` or `.png`) to the `images/` folder.  
   画像ファイルを `images/` フォルダにアップロードします。
2. Open `art.html` and duplicate an existing `<div class="art-item">...</div>` block, then update the image path, title, year, medium, and dimensions.  
   `art.html` を開き、既存の `<div class="art-item">...</div>` をコピーして、画像ファイル名・タイトル・制作年・画材・サイズを書き換えます。

### Changing the Featured Work on Main / トップページの代表作を変えるとき
1. Open `index.html` and update the `src="images/..."` path and `<p class="caption">...</p>` text.  
   `index.html` の画像パスとキャプションを書き換えます。

---

## Tech Stack / 技術構成

* **HTML5 / CSS3** — Pure static site with no frameworks or build tools required (フレームワーク不要の純粋な静的サイト)
* **Hosting** — GitHub Pages / Custom Domain (`mikifabbri.com`)
