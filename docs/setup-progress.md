# 立ち上げの進み具合（ねこ家電ラボ / neko-kaden-lab）

最終更新: 2026-12-01（立ち上げ作業ひと区切り。`npm run build` 成功・警告なし）

## できたこと
- [x] ひな形から複製・npm install（C:\Users\flanc\OuchiCloudLab\sites\neko-kaden-lab）
- [x] src/lib/config.mjs: サイト名「ねこ家電ラボ」（仮名のまま採用）、tagline・description・genre、url https://neko-kaden-lab.github.io（base 空）、owner は個人運営・ouchicloudlab@gmail.com。amazonTag は空（社長が設定）
- [x] カテゴリ3つ（intro は各2段落・約390〜410字）: `auto-toilet`（自動トイレ）／`feeder-water`（給餌器・給水器）／`mimamori-rusuban`（見守り・留守番対策）
- [x] docs/editorial-policy.md（読者像・評価軸9項目・数字の前提・書かないこと・紹介料率）
- [x] 固定ページ加筆: about（「安全条件」と「維持費」で比べる理由、猫の健康の扱い）、disclaimer（ペット家電の安全、試算の性格）
- [x] scripts/topics.txt: 24本（執筆済み3本は `# [done]`、未執筆21本）
- [x] 記事3本（いずれも comparison、表・FAQ・図版・内部リンクあり。字数は frontmatter を除く空白なしの字数）
  - `neko-jidou-toilet-osusume-hikaku` 自動トイレ4機種（約7,300字）
  - `neko-jidou-kyujiki-hikaku` 自動給餌器4機種（約5,400字）
  - `neko-pet-camera-hikaku` 見守りカメラ5機種（約5,200字）
- [x] Amazon確認: **ASIN 確認済み13件**（記事で全件使用）。ほか確認のみ2件（PetSnowy PS001、UBPET C20）、不採用2件、未確認1件 → docs/product-verification.md
- [x] 紹介料率（アソシエイト・セントラルの料率表＋商品ページのパンくずで確認）: ペット用品 **5%**（自動トイレ・給餌器・Furbo）、家電＆カメラ **2%**（Tapo・SwitchBot）

## 未確認・注意点（公開前に社長／レビュー担当が見るべきこと）
- **PETKIT PURA MAX 2 の Amazon 出品者（PETSMART JP）が正規販売店か未確認**。PETKIT日本公式は正規販売店以外の購入品を保証・サポート対象外としている。記事には明記済み。正規店と確認できなければ ASIN を外して "search" にするか、出品者を変えることを検討
- PETKIT PURA MAX 2 の対応体重（1.5〜10kg・生後6か月以上）・動作音35dB・定格24W は日本公式に記載がなく、グローバル公式（PURAMAX 2 のURLは後継 PUROBOT MAX 3 のページへ転送）の値
- CATLINK SCOOPER PRO-X の Amazon 版 JAN（4573151207780）と楽天の標準版 JAN（4573151205120）が違う。色・版の違いか未確認
- 各社の「入口の高さ」は測り方が不明なため、記事では数値の単純比較をしていない
- カリカリマシーンV2C Plus の給餌回数（1日20回）・5g/10g単位・カメラ画素数は Amazon の商品名のみで、公式ページの文章では未確認（記事にその旨を記載）。保証期間も公式ページで未確認
- Furboシッターの最低契約期間が公式製品ページ（月契約は最低2か月）とサポート記事（最低3か月）で食い違う（記事に両方記載）。定額パッケージに適用される料金プランも未確認
- 価格はブラックフライデー期間中（2026-12-01）の値。Litter-Robot 4 は公式もセール（通常¥148,000、12/7まで）。**12月中旬に価格の再確認が必要**
- ゴミ袋の単価は確認しておらず、記事では1枚50/100/150円の3通りで試算（編集部の想定と明記）
- レビュー担当（compliance-reviewer）のチェックはまだ通していない。公開前に /grow-revenue の手順でレビューを通すこと
- git init・GitHub リポジトリ作成・Amazonタグ設定・Search Console は未実施（社長担当）

## 次に書く7本の候補（購入意図の強い順）
1. 猫 自動トイレ ランニングコスト比較（専用ゴミ袋・猫砂・電気代の年間費用。ゴミ袋の単価を各社公式で確認してから）
2. 猫 自動給水器 おすすめ比較（フィルター交換費用・静音・停電。うちのこエレクトリック プラスアクアライト、PETKIT Eversweet、SwitchBot ペットウォーターファウンテン等）→ feeder-water カテゴリを厚くする
3. 猫 自動トイレ 多頭飼い おすすめ（個体識別の体重差、推奨頭数、ゴミ捨て頻度）
4. 猫 自動トイレ 子猫 何キロから・何ヶ月から（各社の下限と半自動の使い方）
5. 猫 留守番 1泊2日・2泊3日に必要なもの チェックリスト（給餌器・給水器・カメラ・室温。3カテゴリをつなぐハブ記事）
6. PETKIT PURA MAX 2 と CATLINK SCOOPER PRO-X 比較（正規販売店の確認が済んでから）
7. 猫 自動給餌器 2匹用・多頭飼い比較（PETLIBRO 2皿・RFID 型の公式仕様を確認してから）

## 2026-12-01 追記: レビュー対応と次の4本の分担
- [x] レビュー（docs/review-2026-12-01.md）の指摘を全件修正し、build 通過。修正内容は review ファイル末尾に記録
- **この担当（立ち上げ担当）が書く4本**（カテゴリを3本以上にそろえるため）:
  1. `neko-jidou-toilet-running-cost` 自動トイレのランニングコスト比較（auto-toilet）
  2. `neko-jidou-toilet-nekozuna` 自動トイレに使える猫砂の選び方（auto-toilet）
  3. `neko-jidou-kyusuiki-hikaku` 猫の自動給水器おすすめ比較（feeder-water）
  4. `neko-jidou-kyujiki-tatougai` 自動給餌器 2匹用・多頭飼い比較（feeder-water）
- **別の社員に回す3本**: ①自動トイレ 多頭飼い おすすめ ②自動トイレ 子猫 何キロから・何ヶ月から ③猫の留守番 1泊2日・2泊3日に必要なもの チェックリスト（mimamori-rusuban を3本にするため、②③のどちらかを見守りカテゴリ寄りにするとよい）

## 2026-12-01 追記: 4本の執筆完了（立ち上げ担当）
- [x] `neko-jidou-toilet-running-cost`（auto-toilet、約6,200字）
- [x] `neko-jidou-toilet-nekozuna`（auto-toilet、約4,700字）
- [x] `neko-jidou-kyusuiki-hikaku`（feeder-water、約5,100字）
- [x] `neko-jidou-kyujiki-tatougai`（feeder-water、約5,500字）
- 記事は計7本。カテゴリ別: 自動トイレ3本・給餌器・給水器3本・見守り・留守番1本。`npm run build` 警告なし
- 新規 ASIN 11件を確認し docs/product-verification.md に追記（不採用3件）。topics.txt の該当4行を `# [done]` にした
- **未レビュー**: 4本はレビュー担当のチェック前。公開前に /grow-revenue でレビューを通すこと
- 注意点: PETLIBRO は日本向け公式サイトに仕様がなく（販売終了予定の告知のみ）グローバル公式の値。プラスアクアライトのフィルター交換目安はプラスアクア2のFAQの値を共通フィルターとして適用。エレコム交換フィルター PET-WD02FT4 は Amazon で価格表示なし。PETKIT のごみ袋の持ち日数は日本公式（40枚で100〜200日分）と後継機ページ（約15日）で大きく食い違う（記事で両方試算）
- **残り3本は別の社員担当**: ①自動トイレ 多頭飼い おすすめ ②自動トイレ 子猫 何キロから・何ヶ月から ③猫の留守番 1泊2日・2泊3日に必要なもの チェックリスト（見守り・留守番カテゴリを3本にするには、③と、見守り寄りのもう1本が必要）

## 2026-12-01 追記: 別担当の3本の執筆完了（執筆担当）
- [x] `neko-jidou-toilet-tatougai` 多頭飼いの自動トイレ（auto-toilet、comparison、本文約7,600字）
- [x] `neko-rusuban-checklist` 猫の留守番チェックリスト 1泊・2泊（mimamori-rusuban、guide＋商品カード6点、本文約6,700字）
- [x] `pet-camera-getsugaku-nashi` 月額料金なしのペットカメラ比較・Furboとの3年総額（mimamori-rusuban、comparison、本文約7,600字）
- 記事は計10本。カテゴリ別: 自動トイレ4本・給餌器・給水器3本・見守り・留守番3本。`npm run build` 警告なし。topics.txt の該当3行を `# [done]` にした
- 新規 ASIN 3件を確認（ATOM Cam Swing、SwitchBot ハブ2、SwitchBot 温湿度計）、不採用1件（ハブミニ Matter：第三者販売）。既存の確認済み ASIN 11件を再利用。PETKIT は "search" のまま。詳細は product-verification.md の末尾
- **未レビュー**: 3本ともレビュー担当のチェック前
- 未確認点・注意:
  - CATLINK の頭数は商品ページ「最大3匹」と FAQ「2〜3匹が目安」で表記が違う（記事は両方記載）。Neakasa・PETKIT は推奨頭数を公式で確認できず
  - 多頭飼い記事のゴミ袋代は、Litter-Robot 4 の1〜2匹とNeakasaの1匹以外は編集部の想定（記事に明記）。「トイレは頭数＋1個」は一般的な目安として紹介し、出典は示していない
  - ATOM のクラウド保存に無料枠があるか、公式ページ間で表記が曖昧（記事では無料枠なしで計算し、公式で確認するよう記載）。ATOM Cam Swing の夜間撮影は仕様表「IR最大9m」と本文「カラーナイトビジョン」で表記が違う
  - Tapo Care と SwitchBot クラウドの料金は公式ページで確認できず、総額表に入れていない
  - SwitchBot 見守りカメラの公式URLが「Plus 5MP」のページを表示するようになっていた。3MP の Amazon 商品（B0CR3WTRD4）がいつまで販売されるか要確認
  - ハブ2・温湿度計の価格はブラックフライデーのセール価格。12月中旬に価格を再確認
