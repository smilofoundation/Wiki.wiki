* For automated calculations, please visit [SmiloPay](https://smilopay.io/) website.

As mentioned before, the Smilo account has two properties regarding SmiloPay. 
Both these properties depend on the amount of Smilo tokens in the account:
- There will be a maximum amount of SmiloPay tokens.
- The recovery speed of the SmiloPay tokens.

For an overview of the SmiloPay properties, please visit [Appendix A: Balance - SmiloPay comparison table](https://github.com/smilofoundation/Wiki/wiki/Appendix-A-Balance-SmiloPay-Comparison-table).

## Calculate SmiloPay

The calculation of SmiloPay on an account:


*SmiloPay = Min(MaxSmiloPay, BlockGap * RecoverySpeed)*

Where *BlockGap* is:

*BlockGap = ‘current block height’ – ‘the height of the last trading block on this account’*

## Calculate SmiloPay consumption by a transaction

The transaction Fee can be calculated by:

*SmiloPay = Gas * GasPrice*

For example, a regular transaction cost 21000 Gas and the Gas price is 5 Gwei. (5Gwei = 0.000000005 Smilo). Then a normal transaction will cost:

*TxFee = 21000 * 0.000000005 = 0.000105 SmiloPay*

## The maximum amount of SmiloPay

Each account has a ‘SmiloPay Maximum’, based on the amount of Smilo the account holds.

![Smilopay](https://raw.githubusercontent.com/Smilo-platform/Wiki/master/images/maxsmilopay-calculation.png)

## The recovery speed of SmiloPay
The recovery speed of the SmiloPay tokens will also depend on the amount of Smilo tokens in the account. The recovery speed can be calculated by:

![recovery speed](https://raw.githubusercontent.com/Smilo-platform/Wiki/master/images/recoveryspeed-calculation.png)

