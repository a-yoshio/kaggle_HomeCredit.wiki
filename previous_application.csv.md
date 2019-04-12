| name | type | contents | other |
----|----|----|----|
|SK_ID_PREV | int | サンプル（他のテーブル？）内のローンに関連するホームクレジットの前回のクレジットのID ||
|SK_ID_CURR| int | サンプルローンID ||
|NAME_CONTRACT_TYPE| some* | 前回の契約商品タイプ（現金ローン、消費者ローン[POS]、...） ||
|AMT_ANNUITY| float | 以前申請した年金 ||
|AMT_APPLICATION| float | 前回いくらの債券をはじめに要求したか||
|AMT_CREDIT|float|前回いくらの債券を最終的に要求したか||
|AMT_DOWN_PAYMENT|float|前回の前払い金||
|AMT_GOODS_PRICE|float|前回求めた商品の金額||
|WEEKDAY_APPR_PROCESS_START|曜日| 前回の申請曜日||
|HOUR_APPR_PROCESS_START|int| 前回の申請時（HH)||
|FLAG_LAST_APPL_PER_CONTRACT|Y or N|前回の問い合わせが最後の契約のときだった場合はY|N＝１％|
|NFLAG_LAST_APPL_IN_DAY|0or1| １日中の最後の申し込みかどうかフラグ（１つの申し込みがDB上に２つ以上あるときはエラーになる可能性があります）||
|RATE_DOWN_PAYMENT|float|前回のクレジットを正規化した前払い率|欠損値あり|
|RATE_INTEREST_PRIMARY|float|前回のクレジットで正規化された金利|欠損値あり|
|RATE_INTEREST_PRIVILEGED|float|前回のクレジットで正規化された利率|欠損値あり|
|NAME_CASH_LOAN_PURPOSE|some*|現金ローンの目的||
|NAME_CONTRACT_STATUS|some*|前回の申請の契約ステータス||
|DAYS_DECISION|int|前回の申請についての決定がなされたもの|マイナス値|
|NAME_PAYMENT_TYPE|some*|前回の申し込みに対して選択した支払方法||
|CODE_REJECT_REASON|some*|前回の申請が拒否された理由||
|NAME_TYPE_SUITE|some*|前回の申請に同行した人||
|NAME_CLIENT_TYPE|some*|前回の申請時、新規か旧か||
|NAME_GOODS_CATEGORY|some*|前回の申請時どのような商品を申し込んだか||
|NAME_PORTFOLIO|some*|前回の申し込み目的||
|NAME_PRODUCT_TYPE|some*|前回の製品タイプ||
|CHANNEL_TYPE|some*|前回契約に至った店舗||
|SELLERPLACE_AREA|some*|販売した店舗の地域||
|NAME_SELLER_INDUSTRY||販売元の業界||
|CNT_PAYMENT||前回の申し込みで申請したクレジット方法||
|NAME_YIELD_GROUP||前回の申し込みで高い金利順（高中小）に設定したグループ||
|PRODUCT_COMBINATION||前回の申し込みの組み合わせグループ||
|DAYS_FIRST_DRAWING||前回の申し込みの最初の支払いと、現在の申し込み日との相対||
|DAYS_FIRST_DUE||前回の申し込み日と、現在の出願日との相対||
|DAYS_LAST_DUE_1ST_VERSION||前回の申し込みの最初の期日と、現在の申請の提出日までの相対||
|DAYS_LAST_DUE||前回の申し込みの最終期日と、現在の申請の出願日の相対||
|DAYS_TERMINATION||前回の申し込みの終了予定日と、現在の申し込み出願日との相対||
|NFLAG_INSURED_ON_APPROVAL||前回の申し込みの間に保険を要求したか||

| NAME_CONTRACT_TYPE* | contents |
----|----|
|Cash loans     | キャッシュローン(現金融資） |
|Consumer loans | コンシューマーローン（消費者融資） |
|Revolving loans| リボルビングローン|
|XNA            |？|

| NAME_CASH_LOAN_PURPOSE* | contents |
----|----|
|XAP                              ||
|XNA                              ||
|Repairs                          ||
|Other                            ||
|Urgent needs                     ||
|Buying a used car                ||
|Building a house or an annex     ||
|Everyday expenses                ||
|Medicine                         ||
|Payments on other loans          ||
|Education                        ||
|Journey                          ||
|Purchase of electronic equipment ||
|Buying a new car                 ||
|Wedding / gift / holiday         ||
|Buying a home                    ||
|Car repairs                      ||
|Furniture                        ||
|Buying a holiday home / land     ||
|Business development             ||
|Gasification / water supply      ||
|Buying a garage                  ||
|Hobby                            ||
|Money for a third person         ||
|Refusal to name the goal         ||

| NAME_CONTRACT_STATUS* | contents |
----|----|
|Active        | 継続中 |
|Completed     | 完済 |
|Signed        | 署名済み |
|Demand        | 督促 |
|Sent proposal | 提案中　|
|Refused       | 拒否 |
|Approved      | 承認済み |

| NAME_PAYMENT_TYPE* | contents |
----|----|
|Cash through the bank                     ||
|XNA                                       ||
|Non-cash from your account                ||
|Cashless from the account of the employer ||

| CODE_REJECT_REASON* | contents |
----|----|
|XAP     ||
|HC      ||
|LIMIT   ||
|SCO     ||
|CLIENT  ||
|SCOFR   ||
|XNA     ||
|VERIF   ||
|SYSTEM  ||

| NAME_TYPE_SUITE* | contents |
----|----|
|Unaccompanied   ||
|Family          ||
|Spouse, partner ||
|Children        ||
|Other_B         ||
|Other_A         ||
|Group of people ||

| NAME_CLIENT_TYPE* | contents |
----|----|
|Repeater  ||
|New       ||
|Refreshed ||
|XNA       ||

| NAME_GOODS_CATEGORY* | contents |
----|----|
|XNA                      ||
|Mobile                   ||
|Consumer Electronics     ||
|Computers                ||
|Audio/Video              ||
|Furniture                ||
|Photo / Cinema Equipment ||
|Construction Materials   ||
|Clothing and Accessories ||
|Auto Accessories         ||
|Jewelry                  ||
|Homewares                ||
|Medical Supplies         ||
|Vehicles                 ||
|Sport and Leisure        ||
|Gardening                ||
|Other                    ||
|Office Appliances        ||
|Tourism                  ||
|Medicine                 ||
|Direct Sales             ||
|Fitness                  ||
|Additional Service       ||
|Education                ||
|Weapon                   ||
|Insurance                ||
|Animals                  ||
|House Construction       ||

|NAME_PORTFOLIO* | contents |
----|----|
|POS   ||
|Cash  ||
|XNA   ||
|Cards ||
|Cars  ||

|NAME_PRODUCT_TYPE* | contents |
----|----|
|XNA     ||
|x-sell  ||
|walk-in ||

|CHANNEL_TYPE* | contents |
----|----|
|Credit and cash offices    ||
|Country-wide               ||
|Stone                      ||
|Regional / Local           ||
|Contact center             ||
|AP+ (Cash loan)            ||
|Channel of corporate sales ||
|Car dealer                 ||