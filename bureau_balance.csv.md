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
