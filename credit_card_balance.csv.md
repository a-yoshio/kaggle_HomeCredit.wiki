| name | type | contents | other |
----|----|----|----|
|SK_ID_PREV | int | サンプル（他のテーブル？）内のローンに関連するホームクレジットの前回のクレジットのID ||
|SK_ID_CURR| int | サンプルローンID ||
|MONTHS_BALANCE| int | 申請日に対する残高の月 | -1がもっとも新しい残高日をしめす |	
|AMT_BALANCE| int | 前月のクレジット残高 | マイナス値 |
|AMT_CREDIT_LIMIT_ACTUAL| int | 前月のクレジットカード限度額 ||
|AMT_DRAWINGS_ATM_CURRENT| float | 前月にATMからクレジットで引き出した金額||
|AMT_DRAWINGS_CURRENT| float | 前月にクレジットで引き出した金額||
|AMT_DRAWINGS_OTHER_CURRENT| float | 前月のクレジットの振り出し数 ||
|AMT_DRAWINGS_POS_CURRENT| float | 前月の繰越または、クレジットから商品を買った数||
|AMT_INST_MIN_REGULARITY| float | 前月の今月の最小分割払い||
|AMT_PAYMENT_CURRENT| float | 前月のクレジット額に対して前月に支払った量||
|AMT_PAYMENT_TOTAL_CURRENT|　float |　前回のクレジット額に対して月中に支払った数 ||
|AMT_RECEIVABLE_PRINCIPAL| float | 前回のクレジット額に対する元本の未収金||
|AMT_RECIVABLE| float | 前回のクレジット額に対する未収金||
|AMT_TOTAL_RECEIVABLE| float | 前回のクレジット金額の未収総額||
|CNT_DRAWINGS_ATM_CURRENT| float | 前回のクレジットを今月中にATMから引いた金額||
|CNT_DRAWINGS_CURRENT| float | 前月の今月への振出し数||
|CNT_DRAWINGS_OTHER_CURRENT| float | 前月の今月へのその他の振出し数||
|CNT_DRAWINGS_POS_CURRENT| float | 前月の今月へのその他の振出し数 ||
|CNT_INSTALMENT_MATURE_CUM| float | 前回のクレジットに対する分割の数||
|NAME_CONTRACT_STATUS| sum* | 前回のクレジットのステータス ||
|SK_DPD| int |　前月のクレジットの月中のDPD（延滞日数）　||
|SK_DPD_DEF| int | 前のクレジットの許容範囲付きの月中のDPD（延滞日数）（低額の借金は無視されます） ||

| NAME_CONTRACT_STATUS* | contents |
----|----|
|Active        | 継続中 |
|Completed     | 完済 |
|Signed        | 署名済み |
|Demand        | 督促 |
|Sent proposal | 提案中　|
|Refused       | 拒否 |
|Approved      | 承認済み |