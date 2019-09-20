The Smilo blockchain platform has been designed with a high level of security in mind. The Smilo BFT+ algorithm combines speed, scalability and a high level of protection.

## 66% Attack 
The existence of the masternode requirements make it extremely expensive to initiate an attack based on building a large number of nodes. As an example, if the total number of masternodes equals 3000, the attacker would need to control or create 4000 additional masternodes in order to obtain an attack success rate of 1%. This means that the attacker has to purchase 80 million Smilo tokens, which is close to one-third of the total token circulation.

So, it takes a huge effort to attack the network with only a small probability of success. Combine this with the locked Smilo tokens and the punishment for bad masternodes, the overall possibility of attack is reduced, and this kind of attack becomes even more unrealistic.

## Double spending Attack
Bitcoin prevents double-spending problems through PoW and block confirmation. Due to its design limitations (the transaction confirmations), the network needs to ‘wait’ for a longer time.
Smilo adopts the same scheme as ETH, to reject double-spending transaction, using the Nonce value. This kind of scheme description is one account’s transaction in the network and are executed based on the sequence of transaction.
This scheme is also used to cancel pending transactions which are not being processed for a long time and also provides the possibility to carry out a transaction by setting a higher Gas Price to replace the pending transaction which has the same Nonce value.

## Sybil Attack
This refers to an attack that benefits from creating multiple accounts on the network.
The single-account transaction attenuation ability, constructed by the SmiloPay mechanism, can only result in an effective sybil attack by holding a large amount of Smilo. Nevertheless, the trading pool which runs the transaction order, based on the Gas Price, will further reduce the impact of the attack.

## DDoS Attack
A DDoS attack refers to a large number of spam requests to the host server in a short period of time, which may cause some of the master nodes to go offline and can result in service disruptions. Because of the Gas and SmiloPay mechanisms, DDoS-type attacks only have a small influence on the Smilo network.
In Smilo, the number of transactions that can be created by an account are limited by the account’s balance in XSM. This mechanism results in a high cost of launching a large quantity of transactions. The detailed design below explains more:
* Account threshold: An account with fixed balance can only send an X amount of transactions per block due to SmiloPay rules.
* Capacity: The higher amount of Smilo an account has, the more transactions per block can be send.
* Ordering: The higher amount of Smilo an account has, the more it can pay for SmiloPay, consequently more transactions will be selected to be in a block.
* Contract min balance: A contract can only be called by other accounts when its balance is greater than 100 XSM.
* Maximum stack size: In order to prevent a infinite loop to occur, the max. Stack size is limited to 1024 (could be changed in near future)

## Finney Attack
The Finney attack is named after a Bitcoin user, Hal Finney. It’s an attack that exploits unconfirmed transactions in Bitcoin to fraudulently accept bitcoin payments, a variation of a double-spending attack. The precondition for this attack is that the merchant trusts the unconfirmed transaction and immediately ships the shipment after receiving the unconfirmed transaction and cannot be revoked. This is actually using the time difference of the high-latency transaction confirmation service such as found in BTC. In Smilo however, the near real-time transaction greatly reduces the possibility of this attack.

## Long range attack
A long-range attack is when the attacker goes back to an old block, generates a new Blockchain branch and broadcasts the branch to try to override the existing trunk.  The fabricated branch is usually  much longer than the trunk and manages to fool the consensus protocol.
Long-range attacks cannot be used to attack our protocol. Due to the ∆-second interval
between consecutive blocks, it is impossible to produce a longer chain. 
Our consensus chooses the trunk based on voting, therefore the attacker needs to own 66% of the masternodes. The attack would then become a 66% attack which has been described above.

## Short Range attacks
TODO


## Bribe attack
Since we use a fluctuable mining fee (pay more to push your tx) in transactions together with the costs of SmiloPay, and a speaker who sends a bad block receives a penalty, the costs are higher then the profits. 


## Replay Attack
TODO

## Flood attack
A flood attack is the process of sending thousands of transactions to "flood" the mempool, filling new blocks to the maximum size of 1MB, and subsequently delaying other transactions. It is easy to send transactions to yourself repeatedly, but it is made expensive with transaction fees. An attacker will eventually run out of SmiloPay. Even if an attacker wants to waste SmiloPay, transactions are further prioritized by the time since the coins were last spent, so attacks spending the same coins repeatedly are less effective.

Large or distributed flood attacks can fill blocks for days on end, possibly campaigning for raising the block size limit.

## Precomputing attack
TODO

## Coin Age Accumulation
TODO

## Selfish Mining
TODO

