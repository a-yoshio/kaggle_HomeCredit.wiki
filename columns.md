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

## 