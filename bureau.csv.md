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
