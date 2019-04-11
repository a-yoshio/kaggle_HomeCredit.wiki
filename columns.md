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
| Returned to the store | 完済後再契約？ |
| Approved | 承認済み |
| Amortized debt | 償却債務 |
| Canceled | 取り消し |
| XNA | ? |

## installment_payments
| name | type | contents | other |
----|----|----|----|
|SK_ID_PREV| int |||
|SK_ID_CURR| int |||
|NUM_INSTALMENT_VERSION| 連続値 | 分割払いVersion ||
|NUM_INSTALMENT_NUMBER| 連続値 | 分割払いナンバー ||
|DAYS_INSTALMENT|  |||
|DAYS_ENTRY_PAYMENT||||
|AMT_INSTALMENT||||
|AMT_PAYMENT||||
