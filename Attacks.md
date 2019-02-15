Security has been designed into the Smilo blockchain offering a high level of protection. The mechanism of BFT+ itself is a combination of speed, scalability and security protocol.

## 66% Attack 
The existence of the threshold of the masternode makes it extremely expensive to initiate an attack based on building a large number of nodes. In Smilo, when the total number of masternodes are 3000, in order to obtain an attack success rate of 1%, the hacker needs to control or create 4000 masternodes, this means that the attacker should purchase 80 million Smilo, which is close to 1/3 of the total Smilo circulated.
It is definitely a real big effort to attack the network with a small probability of paying huge
economic costs. Combined with the locked Smilo, and the punishment for bad masternodes, the overall possibility of attack is reduced, and this kind of attack becomes even more unrealistic.
## Double spending Attack
Bitcoin prevents double-spending problems through PoW and block confirmation. Due to its design limitations, transaction confirmation, network needs to wait for a longer time. Smilo adopts the same scheme as ETH to reject double-spending transaction - Nonce value, this kind of scheme description is one account’s transaction in the network are executed based on the sequence of transaction, and this scheme is also to cancel Pending transactions which are not processed for a long time and provides the possibility to carry out a transaction by setting a higher Gas Price to replace Pending transaction with the same Nonce value.
## Sybil Attack
Refers to an attack that benefits from creating multiple accounts on the network. Single-account transaction ability attenuation feature constructed by the SmiloPay mechanism will result in a more effective sybil attack only by holding a large number of Smilo, and the trading pool which run the transaction order based on Gas Price will further reduce the impact of the attack.
## DDoS Attack
A DDoS attack refers to a large number of spam requests to host server in a short period of time, which may cause some of the master nodes goes offline and service disruption. Because of the Gas and SmiloPay mechanisms, DDoS-type attacks have small influence on the Smilo network.
In Smilo, the number of transactions that can be created by a account are limited by the account balance in XSM. This mechanism results in a high cost of launching a large quantity of transactions. The detailed design explains more:
* Account threshold: A account with fixed balance can only send X amount of transactions per block due to SmiloPay rules.
* Capacity: The more balance a account has, it can consequently send more transactions per block.
* Ordering: The more balance a account has, the more it can pay for SmiloPay, consequently more transactions will be selected to be in a block.
* Contract min balance: A contract can only be called by other accounts when its balance is greater than 100 XSM.
* Maximum stack size: In order to prevent a infinite loop to occur, the max. Stack size is limited to 1024 (could be changed in near future)

## Finney Attack
The Finney attack is named after a Bitcoin user, Hal Finney, it is an attack that exploits unconfirmed transactions in Bitcoin to fraudulently accept bitcoin payments, a variation of a double-spending attack. The precondition for this attack is that the merchant trusts the unconfirmed transaction and immediately ships the shipment after receiving the unconfirmed transaction and cannot be revoked. This is actually using the time difference of the high-latency transaction confirmation service such as BTC. In Smilo, the near real-time transaction greatly reduces the possibility of this attack.

## Long range attack
The long-range attack is when the attacker goes back to an old block, generates a new Blockchain branch and broadcasting the branch to try to override the existing trunk.  The fabricated branch is usually  much longer than the trunk and manages to fool the consensus protocol.
Long-range attacks cannot be used to attack our protocol. Due to ∆-second interval
between consecutive blocks, it is impossible to produce a longer chain. 
Our consensus chooses the trunk is based on voting, therefore the attacker has own 66% of the masternodes. The attack would then become a 66% attack which has been described above.
