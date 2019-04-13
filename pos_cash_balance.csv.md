## pos_cash_balance

家ローンの返済をうけた時点の月次残高データ

| name | type | contents | other |
|----|----|----|----|
| SK_ID_PREV |  int |　サンプル（他のテーブル？）内のローンに関連するホームクレジットの前回のクレジットのID　||
|SK_ID_CURR| int | サンプルローンID ||
| MONTHS_BALANCE | int | 月次残高 | |
| CNT_INSTALMENT | 連続値 | 前回のクレジットの期間 | 欠損値あり（Signed user等 要確認)→０埋め|
| CNT_INSTALMENT_FUTURE | 連続値 | 前回のクレジット分割払いの残り | 欠損値あり（Signed user等 要確認)→０埋め |
| NAME_CONTRACT_STATUS | some※ | 契約状態 | |
| SK_DPD |int|前回のクレジットの月中のDPD（延滞日数）| |
| SK_DPD_DEF |int|前のクレジットの許容範囲付きの月中のDPD（低額の借金は無視されます) | |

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