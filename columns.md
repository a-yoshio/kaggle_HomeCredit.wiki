## pos_cash_balance

家ローンの返済をうけた時点の月次残高データ

| name | type | contents | other |
|----|----|----|----|
| SK_ID_PREV |  int |　サンプル（他のテーブル？）内のローンに関連するホームクレジットの前回のクレジットのID　||
| SK_ID_CURR |　int |クレジットビューロークレジットの記録されたID（各アプリケーションに固有のコーディング）　|CREDIT_BUREAUテーブルに繋がる|
| MONTHS_BALANCE | int | 月次残高 | |
| CNT_INSTALMENT | 連続値 | 分割払い数 | 欠損値あり（Signed user等 要確認)→０埋め|
| CNT_INSTALMENT_FUTURE | 連続値 | 分割払いの残りの数 | 欠損値あり（Signed user等 要確認)→０埋め |
| NAME_CONTRACT_STATUS | some※ | 契約者の支払い状態 | |
| SK_DPD | 0or1 | ? | |
| SK_DPD_DEF | 0or1 | ? | |

|NAME_CONTRACT_STATUS※| contents |
|----|----|
| Active | 継続中 |
| Completed | 完済 |
| Signed | 署名済み |
| Demand | 督促 |
| Returned to the store | 再来店者 |
| Approved | 承認済み |
| Amortized debt | 償却債務 |
| Canceled | 取り消し |
| XNA | ? |

## installment_payments
| name | type | contents | other |
----|----|----|----|
|SK_ID_PREV| int |　サンプル（他のテーブル？）内のローンに関連するホームクレジットの前回のクレジットのID　||
|SK_ID_CURR| int |　クレジットビューロークレジットの記録されたID（各アプリケーションに固有のコーディング）　|　CREDIT_BUREAUテーブルに繋がる　|
|NUM_INSTALMENT_VERSION| int | 分割払いVersion | マイナス値|
|NUM_INSTALMENT_NUMBER| int | 分割払いナンバー | マイナス値 |
|DAYS_INSTALMENT| int | 分割払い日 |　日にちじゃない？　|
|DAYS_ENTRY_PAYMENT| int | 日々の入金 | 何これ?　欠損値あり |
|AMT_INSTALMENT| int | 自動分割払い ||
|AMT_PAYMENT| int | 自動支払い | 欠損値あり |

## bureau.csv
| name | type | contents | other |
----|----|----|----|
|SK_ID_CURR| int | サンプルローンID ||
|SK_BUREAU_ID| int | クレジットビューロークレジットの記録されたID（各アプリケーションに固有のコーディング） | CREDIT_BUREAUテーブルに繋がる |
|CREDIT_ACTIVE| Closed/Active/Sold/Bad debt | クレジット決済状況 ||
|CREDIT_CURRENCY| currency 1/currency 2/currency 3/currency 4  | クレジット通過 ||
|DAYS_CREDIT| int | クレジット申請通過日 | マイナス値 |
|CREDIT_DAY_OVERDUE| int | クレジット返済超過日||
|DAYS_CREDIT_ENDDATE| float |　ホームクレジット申請時からクレジット終了日までの期間　| 欠損値あり |
|DAYS_ENDDATE_FACT| float | CBクレジット（クローズドのみ）終了時からホームクレジット申請時までの日数 |　欠損値あり |
|AMT_CREDIT_MAX_OVERDUE| float | AMTクレジット最大残高 | 欠損値あり |
|CNT_CREDIT_PROLONG| int(0-7) | CNTクレジットの延期期間 ||
|AMT_CREDIT_SUM| float | 現在のクレジット金額 | 欠損値あり |
|AMT_CREDIT_SUM_DEBT| float | 現在のクレジットローン金額 | 欠損値あり |
|AMT_CREDIT_SUM_LIMIT| float | 現在のクレジットローンの限度| 欠損値あり |
|AMT_CREDIT_SUM_OVERDUE| float | 現在のクレジットローン期日超過額 ||
|CREDIT_TYPE|　some※　| クレジットタイプ |　 |
|DAYS_CREDIT_UPDATE| int | クレジットビューロ更新日 ||
|AMT_ANNUITY| float | クレジットビューロの年金| 欠損値あり |

| CREDIT_TYPE※ | contents |
----|----|
｜ Consumer credit                             ||
｜ Credit card                                 ||
｜ Car loan                                    ||
｜ Mortgage                                    ||
｜ Microloan                                   ||
｜ Loan for business development               ||
｜ Another type of loan                        ||
｜ Unknown type of loan                        ||
｜ Loan for working capital replenishment      ||
｜ Cash loan (non-earmarked)                   ||
｜ Real estate loan                            ||
｜ Loan for the purchase of equipment          ||
｜ Loan for purchase of shares (margin lending)||
｜ Mobile operator loan                        ||
｜ Interbank credit                            ||

## bureau_balance.csv
| name | type | contents | other |
----|----|----|----|
|SK_BUREAU_ID| int | クレジットビューロークレジットの記録されたID（各アプリケーションに固有のコーディング）| CREDIT_BUREAU テーブルに繋がる |
|MONTHS_BALANCE| int | 申請日に対する残高の月 | -1がもっとも新しい残高日をしめす |	
|STATUS| some *| 状態 ||

| STATUS* | contents |
----|----|
|C | 終了 |
|0 | 不明 |
|X | no DPD |
|1 | maximal did during month between 1-30 |
|5 | DPD 31-60 |
|2 | DPD 120+ or sold or written off |
|3 | |
|4 | |

## credit_card_balance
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