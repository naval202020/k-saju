# K-Saju (K-サジュ) — Korean Four Pillars global viral PWA

韓国で話題の「MBTIみたいな自己分析」韓国式四柱推命（四柱の読み）セルフ診断を、多言語で無料公開する静的 PWA のリポジトリです。会員登録・ログイン・決済・サーバー・外部トラッキングなしで、ブラウザだけで動作します。

## 🌐 ライブ URL

| 言語 | URL | 状態 |
|---|---|---|
| Landing | https://naval202020.github.io/k-saju/ | 公開 |
| 日本語 `/ja/` | https://naval202020.github.io/k-saju/ja/ | 公開 |
| English `/en/` | （準備中 — 完成後 `en/` に追加予定） | Coming soon |

PWA ファイル（`/ja/`）:

- https://naval202020.github.io/k-saju/ja/manifest.json
- https://naval202020.github.io/k-saju/ja/sw.js
- https://naval202020.github.io/k-saju/ja/icon-192.png
- https://naval202020.github.io/k-saju/ja/icon-512.png

> 将来のカスタムドメイン: **`ksaju.moajoo.com`** を予定。その際は `CNAME` ファイルを追加し、DNS に `CNAME k-saju → naval202020.github.io` を設定します。`/ja/` の `start_url`・`scope`・`sw.js` は相対パス（`./`）のため、ドメイン移行・サブパス移行のどちらでもそのまま動きます。

## 📁 構成

```
.
├── .nojekyll               # GitHub Pages でファイルをそのまま配信（Jekyll 処理なし）
├── index.html              # 多言語ランディング（日本語 /ja/ へ誘導、English は準備中表示）
├── ja/
│   ├── index.html          # K-サジュ 日本語版 PWA 本体（CSS・JS インライン単一ファイル）
│   ├── manifest.json       # PWA マニフェスト（start_url/scope: ./）
│   ├── sw.js               # Service Worker（最小オフラインキャッシュ）
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## ✨ 機能（日本語版）

- **診断** — 日柱・四柱原局・五行バランス・3行まとめ・10日干性格データ・9:16 共有カード PNG（`k-saju-card.png`）・LINE/X 共有
- **相性** — 日干五行の相生・相剋・天干合スコア、`#c=<base64url>` 招待リンクで相性タブ自動オープン
- **今日の運勢** — 今日の日辰にもとづくムード・恋愛/仕事/対人・ラッキーカラー・PWA インストールバナー
- 下部リンク: https://japan.moajoo.com

## 🛠 ローカル実行

```bash
cd ja
python3 -m http.server 8765
# → http://localhost:8765/
```

Service Worker と PWA インストールは `localhost` または HTTPS でのみ動作します。

## 🚀 GitHub Pages

- ブランチ `main` / ルート `/` を GitHub Pages（legacy build）で配信。
- `.nojekyll` により `_` で始まるファイルもそのまま配信されます。
- デプロイは `main` への push だけで自動反映（数十秒〜数分）。

## 📌 追加予定（English /en/）

英語版 PWA（`en/index.html` ほか）が完成したら `en/` ディレクトリに追加し、ルート `index.html` の English カードを `./en/` へのリンクに差し替えるだけです。
