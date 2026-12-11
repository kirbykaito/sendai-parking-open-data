# Sendai & Miyagi Parking Lot Open Data

仙台・宮城と郡山の駐車場2,815件（総台数52,748台）の料金・台数・条件を、1件ずつ調べて集めたオープンデータです（2026-12-11版スナップショット）。

- データベース本体: https://sendai-parking-db.dev/
- CSV: `sendai_parking_open_data.csv`（2026-12-11時点のスナップショット。施設名・運営者・住所・台数・車高制限・料金テキスト・昼最大／土日祝昼最大／夜間最大／24時間最大・軽料金・満空情報の有無・出典URL・最終確認日・データの確度など、全32列）
- 料金を公式情報で確認できた施設は2,815件中1,266件。各行に確度（data_grade）と確認状態（rate_status）が付いているので、確度で絞って使えます。
- このCSVは日付つきのスナップショットで、常に最新の全文ファイルではありません。データベース本体の更新は継続中ですので、最新の内容は本体サイトをご覧ください。スナップショットは節目ごとに差し替えます。

## 2026-12-11版の訂正について

データの是正（重複掲載の除去・統合と、料金の確認状態の見直し）を行い、あわせて公式ページを読み直して料金確認を進めました。その結果、掲載は2,835件から2,823件、総台数は52,375台から52,758台、料金確認済みは1,256件から1,297件になりました。以前の版の数字は使わないでください。

同日中に全件を点検し直したところ、二重行と料金の確認状況の誤りがさらに見つかったため、2026-12-11版を同日中に再訂正しました。掲載は2,823件から2,815件、総台数は52,758台から52,748台、料金確認済みは1,297件から1,266件です（公式公開分1,391件・食い違い9件・未確認642件・存在のみ898件・部分確定11施設）。CSVも再訂正後の版（2,815件・32列）に差し替えています。同じ日に出した先の版の数字ではなく、こちらを正としてください。

## English

A dataset of 2,815 parking lots in Sendai, Miyagi and Koriyama, Japan (52,748 spaces), with daytime / nighttime / 24h price caps, capacity, height limits, source URLs and last-verified dates. Fees were confirmed against official sources for 1,266 facilities; every row carries a verification grade.

The CSV is a dated snapshot as of 2026-12-11, not an always-current full export. The live database is updated continuously, so please check the site for the latest data.

Updated 2026-12-11: data correction and further verification. Duplicate listings were removed or merged, price verification status was re-checked, and official pages were re-read to confirm more fees. Lots: 2,835 → 2,823. Spaces: 52,375 → 52,758. Prices verified against official sources: 1,256 → 1,297. Please do not use figures from earlier versions.

Same-day re-correction (2026-12-11): a full re-check later the same day found further duplicate rows and errors in price verification status. Lots: 2,823 → 2,815. Spaces: 52,758 → 52,748. Prices verified against official sources: 1,297 → 1,266 (official-source listings 1,391; disputed 9; unconfirmed 642; existence only 898; partially confirmed 11). The CSV has been replaced with the re-corrected snapshot (2,815 rows, 32 columns). Please use these figures, not those in the earlier same-day version.

Live database: https://sendai-parking-db.dev/

## License / 利用について

研究・公共目的での利用を歓迎します。再利用の際は https://sendai-parking-db.dev/ へのリンクをお願いします。

Maintained by KMU_lab — https://note.com/kmu_lab
