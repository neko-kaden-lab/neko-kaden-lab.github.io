# 読みやすさの部品の導入 進み具合（2026-12-01）

試作（desk-lab/standing-desk-comparison）にならい、quickPicks・flow・囲み枠・折りたたみを全10本に入れる。新しい事実・数値は足さず、既存の文章を囲む・折りたたむ・段落を分けるだけで整理する。

| # | 記事 | 結論ボックス | フロー | 囲み枠・折りたたみ | build |
|---|---|---|---|---|---|
| 1 | neko-jidou-toilet-osusume-hikaku | 3行（Neakasa／CATLINK／PETKIT） | あり（3問・まとめの4分類と一致） | note・point・warning×3（安全センサー・柔らかい床・停電）・point（PETKIT購入先）・details×2（ゴミ袋代・電気代の式） | ⚠️なし |
| 2 | neko-jidou-toilet-running-cost | 3行（PETKIT／Neakasa／CATLINK。PETKITの「最も安い」に確認時点の留保） | **なし**（結論が「3機種は前提しだいで順位が入れ替わる」で、1機種に絞る分岐は記事と矛盾するため） | note×2（前提・PETKIT持ち日数の併記）・point×3・warning（安全と予備）・details×5（各計算式。前提は本文に残す） | ⚠️なし |
| 3 | neko-jidou-toilet-tatougai | 3行（LR4／CATLINK／Neakasa） | あり（3問・まとめの4分類と一致。1台で4匹は LR4 だけという本文の段階1と整合） | note×4（公表値のまま・頭数＋1・編集部の整理・健康）・point×3・warning×3（子猫の下限・センサー・コード噛み/床/在宅時の試運転）・details（ゴミ袋代の式） | ⚠️なし |
| 4 | neko-jidou-toilet-nekozuna | 3行（Neakasa鉱物／PETKITミックス／Neakasaおから） | あり（最大3問。「今の砂のままでよい」は label「この場合は」で商品なし、本文の対応表へ案内。鉱物系の結論は product [1, 2]） | note・point×4・warning×2（嫌がるとき・安全と注意点）・details（1kgあたりの式） | ⚠️なし |
| 5 | neko-jidou-kyujiki-hikaku | 3行（V2／PET-AF09WH／PET-AF09CAWH。「最も安い」は確認時点の価格と明記） | あり（2問・まとめの4分類と一致。回数の分岐は本文の「エレコムは最大4回・15g単位」に合わせ「5回以上」で分けた） | note×3・point×2・warning×3（日数は目安・コード噛み/在宅時の試運転/子猫・停電/故障/Wi-Fi）・details×2（日数・電気代の式） | ⚠️なし |
| 6 | neko-jidou-kyujiki-tatougai | 3行（pokopo／エレコム2台／RFID） | あり（3問・まとめの4分類と一致） | note・point×3・warning×3（首輪・日数は目安・予備の皿/停電/コード噛み/在宅時の試運転）・details（タンク日数の式。0.33〜0.56kgの想定は本文に残す） | ⚠️なし |
| 7 | neko-jidou-kyusuiki-hikaku | 3行（ウェル／サイレントアクア／プラスアクアライト。「最も安い」は確認時点の価格と明記） | あり（最大2問・options で5機種。まとめの5分類と一致） | note・point×2・warning×2（停電の予備の水入れ・コード噛み/設置/空だき/掃除）・details（フィルター代の式） | ⚠️なし |
| 8 | neko-pet-camera-hikaku | 3行（C210／C220／Furbo） | あり（最大2問・まとめの5分類と一致） | note×2・point・warning×3（おやつ・コード噛み/落下/夏の室温・人の手配優先）・details（2年総額の式）。C200 の pros「5機種で最も安い」に「確認時点の価格では」を追記（文言の留保のみ） | ⚠️なし |
| 9 | pet-camera-getsugaku-nashi | 3行（C210／C200／ATOM。「最も安い」は確認時点の価格と明記） | あり（最大3問・まとめの6分類と一致） | note×2（測定していない・無料クラウドなしの前提）・point×2・warning×3（おやつ・コード噛み/落下/在宅時の試運転/アカウント・人の手配）・details×2（録画時間・総額の式。32GB＝32,000MBの前提は本文に残す）。C200 の pros に「確認時点の価格では」を追記 | ⚠️なし |
| 10 | neko-rusuban-checklist | 3行（カリカリマシーンV2／PET-AF09WH／ハブ2。本文「留守番に使う家電の選び方」から） | **なし**（チェックリスト型のガイド記事で、商品を1つに絞る構成ではないため） | warning×7（子猫・高齢猫・予備の皿・停電時の水・エアコン停止・停電中のリモコン・片づけ/コード噛み・試運転で使わない家電）・check×2（6項目の表・在宅時の試運転）・note×2・point×5・details（構成別の計算） | ⚠️なし |

## 確認したこと
- 全10本で `npm run build` が ⚠️ なし。本文4,500字の下限の警告も出ていない。
- `updated:` は全記事もともと 2026-12-01。ASIN・価格・商品データは変更なし（pros の「最も安い」2か所に「確認時点の価格では」を足したのみ）。
- フロー・結論ボックスの product 番号と商品名の対応を全記事でスクリプト確認。
