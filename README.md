# Sendai & Miyagi Parking Lot Open Data

仙台・宮城と郡山の駐車場2,811件（総台数52,868台）の料金・台数・条件を、1件ずつ調べて集めたオープンデータです（2026-12-11版スナップショット）。

- データベース本体: https://sendai-parking-db.dev/
- CSV: `sendai_parking_open_data.csv`（2026-12-11時点のスナップショット。施設名・運営者・住所・台数・車高制限・料金テキスト・昼最大／土日祝昼最大／夜間最大／24時間最大・軽料金・満空情報の有無・出典URL・最終確認日・データの確度など、全32列）
- 料金を公式情報で確認できた施設は2,811件中1,268件。各行に確度（data_grade）と確認状態（rate_status）が付いているので、確度で絞って使えます。
- このCSVは日付つきのスナップショットで、常に最新の全文ファイルではありません。データベース本体の更新は継続中ですので、最新の内容は本体サイトをご覧ください。スナップショットは節目ごとに差し替えます。

## 2026-12-11版の訂正について

データの是正（重複掲載の除去・統合と、料金の確認状態の見直し）を行い、あわせて公式ページを読み直して料金確認を進めました。その結果、掲載は2,835件から2,823件、総台数は52,375台から52,758台、料金確認済みは1,256件から1,297件になりました。以前の版の数字は使わないでください。

同日中に全件を点検し直したところ、二重行と料金の確認状況の誤りがさらに見つかったため、2026-12-11版を同日中に再訂正しました。掲載は2,823件から2,815件、総台数は52,758台から52,748台、料金確認済みは1,297件から1,266件です（公式公開分1,391件・食い違い9件・未確認642件・存在のみ898件・部分確定11施設）。CSVも再訂正後の版（2,815件・32列）に差し替えています。同じ日に出した先の版の数字ではなく、こちらを正としてください。

その後も同日中に確認を続け、同じ出典・同じ掲載と確認できた二重行3組を統合するなどの是正を行いました。掲載は2,815件から2,812件になりました（総台数52,748台・料金確認済み1,266件・公式公開分1,391件・食い違い9件・部分確定11施設は不変、未確認640件・存在のみ897件）。あわせて、24時間最大の数値欄は平日値に統一し（土日祝側や日曜のみの額はCSVでは料金文の中にあります）、座標の是正に伴って徒歩分の値も直しています。CSVはその時点の同日訂正版（2,812件・32列）に差し替えました。なお、同一施設かどうか確認中の組が残っているため、重複が無いとは言い切れません。

その後も同日中に、同一施設かどうかの確認対象だった組を判定し直し、公開分では1件を統合しました（ホテル京阪仙台 地下駐車場をホットハウス青葉通第1パーキングへ統合。旧行の料金・営業時間は隣欄の読み違えのため引き継いでいません）。掲載は2,812件から2,811件、総台数は52,748台から52,868台、料金確認済みは1,266件から1,268件になりました（公式公開分1,390件・食い違い9件・未確認639件・存在のみ895件・部分確定11施設・予約制65件）。あわせて、宮城県庁県民第1・第2駐車場を県公式で確認し（63台・91台）、BRANCH仙台EAST駐車場を155台に直し、小原田の8行に付いていた別施設の出典リンクを除去しました。前版との差分は削除1行・変更13行です。CSVはこの同日訂正版（2,811件・32列）に差し替えています。以前の版の数字は使わず、こちらを正としてください。なお、看板や現行公式表示が無いと切れない分は推測で統合せず確認中のまま残しているため、重複が無いとは言い切れません。

## English

A dataset of 2,811 parking lots in Sendai, Miyagi and Koriyama, Japan (52,868 spaces), with daytime / nighttime / 24h price caps, capacity, height limits, source URLs and last-verified dates. Fees were confirmed against official sources for 1,268 facilities; every row carries a verification grade.

The CSV is a dated snapshot as of 2026-12-11, not an always-current full export. The live database is updated continuously, so please check the site for the latest data.

Updated 2026-12-11: data correction and further verification. Duplicate listings were removed or merged, price verification status was re-checked, and official pages were re-read to confirm more fees. Lots: 2,835 → 2,823. Spaces: 52,375 → 52,758. Prices verified against official sources: 1,256 → 1,297. Please do not use figures from earlier versions.

Same-day re-correction (2026-12-11): a full re-check later the same day found further duplicate rows and errors in price verification status. Lots: 2,823 → 2,815. Spaces: 52,758 → 52,748. Prices verified against official sources: 1,297 → 1,266 (official-source listings 1,391; disputed 9; unconfirmed 642; existence only 898; partially confirmed 11). The CSV has been replaced with the re-corrected snapshot (2,815 rows, 32 columns). Please use these figures, not those in the earlier same-day version.

Further same-day correction (2026-12-11): continued checking confirmed three pairs of duplicate rows (same source, same listing), which were merged, along with related fixes. Lots: 2,815 → 2,812 (spaces 52,748; prices verified against official sources 1,266; official-source listings 1,391; disputed 9; partially confirmed 11 — all unchanged; unconfirmed 640; existence only 897). The 24-hour cap column now consistently holds the weekday value (weekend/holiday or Sunday-only amounts appear only in the fee text in the CSV), and walking-time values were fixed following coordinate corrections. The CSV was replaced with that same-day corrected snapshot (2,812 rows, 32 columns). Pairs still being checked remain, so we cannot state that no duplicates remain.

Later the same day (2026-12-11), the pairs flagged as possibly the same facility were reviewed again, and one published listing was merged (Hotel Keihan Sendai basement parking into Hot House Aobadori No.1 Parking; the old row's fee and hours came from a misread adjacent column and were not carried over). Lots: 2,812 → 2,811. Spaces: 52,748 → 52,868. Prices verified against official sources: 1,266 → 1,268 (official-source listings 1,390; disputed 9; unconfirmed 639; existence only 895; partially confirmed 11; reservation-based 65). The two Miyagi prefectural office lots were confirmed against the prefecture's official page (63 and 91 spaces), BRANCH Sendai EAST was corrected to 155 spaces, and source links pointing to a different facility were removed from eight rows in Oharada. Compared with the previous version, one row was removed and 13 rows changed. The CSV has been replaced with this same-day corrected snapshot (2,811 rows, 32 columns). Please use these figures, not those from earlier versions. Pairs that cannot be settled without signage or a current official listing are left unmerged and still being checked, so we cannot state that no duplicates remain.

Live database: https://sendai-parking-db.dev/

## License / 利用について

研究・公共目的での利用を歓迎します。再利用の際は https://sendai-parking-db.dev/ へのリンクをお願いします。

Maintained by KMU_lab — https://note.com/kmu_lab
