# THE開運

奇門遁甲・四柱推命・悩み相談の PWA（有料・利用コード制）。

## ファイル
- `index.html` `legal.html` `manifest.json` `sw.js` `apple-touch-icon.png` `icon-192.png` `icon-512.png` … アプリ本体（Cloudflare Worker `shy-salad-13c2` に、7ファイルをまとめてアップロード）
- `worker.js` … API・管理画面（Cloudflare Worker `bold-term-89ba`）
- `AI-setup.txt` … AI相談の設定手順

## 反映のしかた（手動）
1. アプリ：Cloudflare → `shy-salad-13c2` → New deployment → 7ファイルを**すべて**アップロード（1つでも抜けると、そのファイルが消えます）
2. API：Cloudflare → `bold-term-89ba` → Edit code → `worker.js` を貼って Deploy

## Worker の設定（値はここに書かない）
- KV：`PURCHASE_CODES`
- 変数：`ADMIN_KEY` `LICENSE_SECRET` `ALLOWED_ORIGIN` `TRIAL_DAYS`
- AI相談（任意）：`ANTHROPIC_API_KEY`（シークレット） `CONSULT_MODEL` `CONSULT_DAILY` `CONSULT_TRIAL_DAILY` `CONSULT_MONTH_MAX`

※ 鍵・パスワード・口座番号は、このリポジトリに入れないこと。
