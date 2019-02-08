SmiloPay has two properties: 
* Maximum SmiloPay
* SmiloPay Recovery speed

See [Appendix A: Balance - SmiloPay comparison table]() for an overview. 

##Calculate SmiloPay

The calculation of SmiloPay on a account:


*SmiloPay = Min(MaxSmiloPay, BlockGap * RecoverySpeed)*

Where *BlockGap* is:

*BlockGap* = ‘current block height’ – ‘the height of the last trading block on this account’

##Calculate SmiloPay consumption by a transaction

The transaction Fee can be calculated by:

*SmiloPay = Gas * GasPrice * 5000*

For example, a regular transaction cost 21000 Gas and the Gas price is 5 Gwei. (5Gwei = 0.000000005 Smilo). Then a normal transaction will cost:

*TxFee = 21000 * 0.000000005 * 5000 = 0.525 SmiloPay*

##SmiloPay Maximum

Each account has a ‘SmiloPay Maximum’, based on the amount of Smilo the account holds.

![Smilopay](https://raw.githubusercontent.com/Smilo-platform/Wiki/master/images/maxsmilopay-calculation.png)

##SmiloPay recovery speed

![recovery speed](https://raw.githubusercontent.com/Smilo-platform/Wiki/master/images/recoveryspeed-calculation.png)

