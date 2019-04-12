## pos_cash_balance

家ローンの返済をうけた時点の月次残高データ

| name | type | contents | other |
|----|----|----|----|
| SK_ID_PREV | int | | |
| SK_ID_CURR | int | | |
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
| Returned to the store |  |
| Approved | 承認済み |
| Amortized debt | 償却債務 |
| Canceled | 取り消し |
| XNA | ? |

## installment_payments
| name | type | contents | other |
----|----|----|----|
|SK_ID_PREV| int |||
|SK_ID_CURR| int |||
|NUM_INSTALMENT_VERSION| int | 分割払いVersion | マイナス値|
|NUM_INSTALMENT_NUMBER| int | 分割払いナンバー | マイナス値 |
|DAYS_INSTALMENT| int | 分割払い日 |　日にちじゃない？　|
|DAYS_ENTRY_PAYMENT| int | 日々の入金 | 何これ?　欠損値あり |
|AMT_INSTALMENT| int | 自動分割払い ||
|AMT_PAYMENT| int | 自動支払い | 欠損値あり |

## bureau.csv
| name | type | contents | other |
----|----|----|----|
|SK_ID_CURR||||
|SK_BUREAU_ID||||
|CREDIT_ACTIVE| Closed/Active/Sold/Bad debt | クレジット決済状況 ||
|CREDIT_CURRENCY| currency 1/currency 2/currency 3/currency 4  | クレジット通過 ||
|DAYS_CREDIT| int | クレジット申請通過日 | マイナス値 |
|CREDIT_DAY_OVERDUE| int | クレジット返済超過日||
|DAYS_CREDIT_ENDDATE| int |　ホームクレジット申請時からクレジット終了日までの期間　| 欠損値あり |
|DAYS_ENDDATE_FACT| int | CBクレジット（クローズドのみ）終了時からホームクレジット申請時までの日数 |　欠損値あり |
|AMT_CREDIT_MAX_OVERDUE| int | AMTクレジット最大残高 | 欠損値 |
|CNT_CREDIT_PROLONG| float | CNTクレジットの延期期間 ||
|AMT_CREDIT_SUM| | 現在のクレジット金額 ||
|AMT_CREDIT_SUM_DEBT| | 現在のクレジットローン金額 ||
|AMT_CREDIT_SUM_LIMIT|| 現在のクレジットローンの限度||
|AMT_CREDIT_SUM_OVERDUE|| 現在のクレジットローン期日超過額 ||
|CREDIT_TYPE|　some※　| クレジットタイプ |　 |
|DAYS_CREDIT_UPDATE| | クレジットビューロ更新日 ||
|AMT_ANNUITY|| クレジットビューロの年金||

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
|SK_BUREAU_ID||||
|MONTHS_BALANCE||||	
|STATUS||||
