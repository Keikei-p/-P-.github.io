# Nico Factory 会社案内サイト

Google Play 組織ウェブサイト確認に利用するための、Cloudflare Pages向け静的サイトです。

## 構成
- `index.html`: 会社案内・企業理念・事業紹介・会社概要・問い合わせ導線
- `privacy.html`: この静的サイト専用のプライバシーポリシー
- `styles.css`: PC/スマートフォン対応スタイル
- `favicon.svg`: サイトアイコン
- `robots.txt`: 検索エンジン向け設定
- `404.html`: 存在しないURLの案内

## 公開構成
- 既存の `https://nico-official.com/` は変更しない。
- 問い合わせ導線は既存公式サイトの `https://nico-official.com/contact/` を開く。
- Cloudflare Pagesの新規プロジェクト候補名：`nicofactory-company-web`（名前の空き状況は未確認）。
- ビルドコマンド不要。静的ファイルをそのまま配信する構成。
- Search Consoleの確認metaタグ・確認ファイルは、Googleから実際に発行された値を受領後に追加する。

## 公開前に残る確認
1. Google Play Consoleに表示される開発元名と、既存公式サイトの会社名表記が一致するか最終照合する。
2. 会社概要の所在地・代表者・資本金が現在も正しいことを会社側で確認する。
3. 既存公式サイトのお問い合わせフォームが現在も利用できることを確認する。
4. Cloudflare Pagesへの初回公開、公開URLの外部到達確認、Search Console所有権確認は未実施。

## 変更禁止範囲
- 既存 `nico-official.com` のWordPress・DNS・既存ページは変更しない。
- Play ConsoleのURL変更・ウェブサイト確認・審査提出は行わない。
- アプリ用プライバシーポリシーやData Safetyの代替として使用しない。

## 公式情報の参照元
- トップページ・企業理念・第一営業部の掲載: https://nico-official.com/
- 会社概要（所在地・代表者・資本金・従業員数・受付時間）: https://nico-official.com/company/
- 採用情報: https://nico-official.com/recruit/

企業理念・所在地・代表者・資本金・従業員数・受付時間は既存公式サイトの公開情報に合わせています。活動紹介は公式サイト上で確認できる範囲に限定し、未確認のデジタル事業などは記載していません。公開前に会社側で最新性を最終確認してください。
