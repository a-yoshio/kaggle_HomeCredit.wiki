## pos_cash_balance

家ローンの返済をうけた時点の月次残高データ

| name | type | contents | other |
|----|----|----|----|
| SK_ID_PREV | int | | |
| SK_ID_CURR | int | | |
| MONTHS_BALANCE | int | 月次残高 | |
| CNT_INSTALMENT | 連続値 | 分割払い数 | |
| CNT_INSTALMENT_FUTURE | 連続値 | 分割払いの残りの数 | |
| NAME_CONTRACT_STATUS | some※ | 契約者の支払い状態 | |
| SK_DPD | 0or1 | ? | |
| SK_DPD_DEF | 0or1 | ? | |

|NAME_CONTRACT_STATUS※|
----|
| Active |
| Completed |
| Signed |
| Demand |
| Returned to the store |
| Approved |
| Amortized debt |
| Canceled | 
| XNA |

## nstallment_payments
| name | type | contents | other |
----|----|----|----|
|SK_ID_PREV||||
|SK_ID_CURR||||
|NUM_INSTALMENT_VERSION||||
|NUM_INSTALMENT_NUMBER||||
|DAYS_INSTALMENT||||
|DAYS_ENTRY_PAYMENT||||
|AMT_INSTALMENT||||
|AMT_PAYMENT||||
