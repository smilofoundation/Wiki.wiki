## Explain difference between public and private smart contracts?
Public smart contracts are executed on all masternodes. private smart contracts are executed on your masternode/clients or a trusted masternode. Public smart contracts can be read by everyone, while the state of private smart contracts is only available for the owner of the contract (or the nodes he shared the state with)

## How does it work?
Let’s say, there are 3 nodes and you install a private smart contract on the first and second node. Then node 1 and node 2 only have the execution code available.
When a transaction is done, the state of the smart contract is updated, but only on the node which you allowed the execution. I send 1 transaction and in that transaction I define the allowed executioners. This can be node 1 or node 2, or both. This transaction updates the state, but the state is only available to those nodes I selected. Node 3 (And beyond) doesn’t even know there is a private smart contract and a change of states.

## Who would use it?
The goal of private smart contracts is to remove the bridge between large companies and the people. Many companies are working with centralized ledgers (permissioned)  to prevent their IP and don’t share their terms with the world. Private smart contracts allows companies and individuals to create smart contracts between 2 parties, on a decentralised blockchain, without publishing the terms in their contract.

## Is it unique? And why hasn’t anyone else introduced this yet?
We haven’t heard of any solution for private smart contracts on the main blockchain. Their are some second layer solutions being developed.

## On your golden triangle. Great that you solve this but how?
All decentralised blockchains have problems with scaling up. Since the network is increasing every-time a new node joins. Smilo is using networks within networks, the network size of a network is never bigger then 20 nodes. Guaranteeing steady validation and consensus. The total network size does not influence the speed of the smaller networks, due to our BFT+ protocol. Therefore our network can scale infinitely. And is our network 100% decentralized.

## And the connection between speed and scale I get but what is the link with security?
When a blockchain increases in speed and scalability, they have to compromise in security.
Since the size of the complete network doesn’t affect our speed, we don’t have to compromise in security. We even found a way to increase the 66% security up to 99%.
Since our Clients (API, explorers, apps) and nodes validate the masternodes, they don’t send transactions to bad actors. If there are any bad chains existing, they will be empty. Therefore we decreased the possibility of a bad fork to 0. A fork is only possible with 100% bad nodes.

## What is your tokenomics model? How are nodes being rewarded with this network in networks process?
Masternodes will mine XSM on every block they generate. They will also earn SmiloPay for every block they, our their network, produces. The goal of the smaller networks within a large network is cooperation over competition. Our share of the platform is Smilo (XSM). Every Smilo allows an holder to do approx 1000 transactions over the course of 10 years. See it as an subscription. Those 1.000 transactions will be paid in SmiloPay, which is then the reward for the masternodes to validate those transactions and as long as you hold enough Smilo to warrant your max throughput, new SmiloPay will be generated and assigned to you. See of it as recharging your battery. If there is a peak in your performance requires, the battery may drain so you need to recharge. This can be done by low performance recuperation or by adding more power through additional Smilo. Your specific need can be accurately calculated on Smilopay.io. The principle remains, if you hold sufficient number of Smilo based on your needs, you will not incur any transaction cost. And remember, Smilo is free treadable at all times so whenever you want to walk away, you can retain your initial investment to some extent depending on value at that point, perhaps even sell it with a profit.

## How do you avoid spam?
That depends on the definition of spam. As a Shareholder of Smilo Platform it is not likely that you want to spam the network. But if they do, we are ready. Currently we can easily process 3.000 tx/s. A block can be generated every second, containing 8000 transactions.
The cost of those transactions are 8 smiloPay. A block produces 20 SmiloPay for the holders. To fill all these blocks for a long time, you need to have 80 million Smilo, 40% of the total Smilo available.

## What is your biggest risk/fear?
There are many great platforms around with great potential. But there is also a shitload of tokens/coins/blockchains which doesn’t add value to the world.
The blockchain marketing world is a though one. People get bored, don’t trust anyone, follow ‘bad’ influencers.


# Technical deepdive questions:

## How does the SPoRT mechanism work? 
Smilo is PoS based and the SPoRT challenge is a term for an algorithm of which the main purpose is to determine which is the fastest available node at that time. Based on established conditions all nodes agreed on previously. Anyone in the network is allowed to participate, provided they own the required minimum of 10k Smilo tokens available for staking.

The SPoRT Challenge is initiated each round by the last speaker. All nodes validate the results. Each block a SPoRT challenge is initiated. 
- not all nodes will participate on each SPoRT challenge. 
- The networks are permissionless and as such there is no authority to determine which node can be in which network. The SPoRT challenges are forwarded and triggered by the referees (the nodes that are in the network of the speaker), but the speaker cannot determine which nodes has to be in that network.

![Smilo Simple Network Diagram](https://raw.githubusercontent.com/smilofoundation/Wiki/master/images/simpleNetworkDiagram.jpg)
* Simple drawing of the networks and nodes. In reality, each network has 20 nodes, and therefore far more networks connected. This leads to increasing the participating nodes and networks and decreasing the possibility to become a speaker. 


The speaker (in the center) broadcasts (red arrows) the Challenge to the referees, the referees then broadcast (green arrows) the assignment to their second network. The response will be broadcasted back, hashed and signed by the node that found the result. The speaker will publish the end result, containing a list of results for the next speaker.


The next N rounds (In this example 4), the networks where the speaker participated, cannot participate in SPoRT challenges. This is to prevent networks to cooperate in speaker decisions. The number 4 is currently an example. As the networks will grow, this number of 4 rounds will be increased by a logarithmic.
We will update our wiki with the exact algorithm.

![Smilo SimpleNetwork Diagram Speaker Sequence](https://raw.githubusercontent.com/smilofoundation/Wiki/master/images/simpleNetworkDiagram2.jpg)
* This image must be read as a world map, top and bottom are connected, and left and right is connected.

The used images are uncomplicated, in reality the network of networks will have much more connections to different networks, allowing the speaker selection unable to manipulate. Preventing speakers to speak most of the time.


![Smilo Network Of Networks](https://github.com/smilofoundation/Wiki/raw/master/images/networkOfNetworks.png)
* How the network actually looks like with > 200 nodes. Networks are all criss-cross connected, preventing sibling networks.


## The SPoRT-protocol is a challenge based on resources and time which requires calculation. Of course, they can significantly reduce the PoW difficulty which requires less energy. Still, every round all participants start to calculate on their puzzles, correct?

Every SPoRT challenge shall be held with all full nodes on a 1-network distance from the old speaker. The challenge is a simple PoW sum, to proof that the node is not busy, their chain is up-to-date and they hold the correct chain. So that the actual speaker can understand which node has more available resources to perform computations for the network. Since the challenge is only performed by the nodes on a 1-network distance, the energy spending is a small fraction of a full network.

**Once the SPoRT challenge has been solved, the speaker will initiate a new challenge. If speaker 1 does not initiate a challenge, speaker 2 will act as a backup and initiate a challenge. Timing-attacks come to mind here. Also, synchronizing time in such networks is extremely difficult"**

All nodes keep a book of past and present speakers. The speakers are validated by the nodes. Since all nodes are aware of the speakers list the nodes only allow blocks from valid speakers. When speaker 1 is down/bad actor/crashed or 16 seconds have passed, Speaker 2 will act as a backup. In the worst case scenario, nodes receive blocks from 2 different speakers: Speaker 1 & Speaker 2. Speaker 1 block is always the correct block, unless the block is invalid (Good signature, good hash, bad transactions).
At a given time a Smilo network may have a second speaker running and creating blocks, but this won’t be an issue as the correct chain (where speaker 1 speaks) always prevails over the others. Good nodes will realise they are following a bad chain and will re-sync using the network state of another network close by.


Another attack that comes to mind, speaker 1 could initiate a challenge after speaker 2 initiated a challenge. However, speaker 1 send the challenge to another node before broadcasting it, which gives the other node a significant advantage in time. As there must be at least one block before a network can speak again, and 4 blocks must be present before the same node can become a speaker again, it requires 3 networks with 5 nodes distributed over these networks to break the protocol. So I need only 5/722= 0.007% of the network capacity to break the protocol. Compare this to Nakamoto consensus (51%) and BFT (66%)"

Speaker will only send the challenge after it creates the block and persist it successfully on blockchain, nodes will only receive and accept a challenge from current speaker and not from other nodes pretending to be speaker. If speaker 2 sent a challenge this means it was accepted as a current speaker. In such scenario, speaker 1 is no longer eligible to send messages.

Also you are not considering the time required by the full node to process the SPoRT challenge and the attacker should be the first to answer for several consecutive rounds and that the speaker should not be part of the old speaker network.

Due to the network structure:
2 * 19 = 38 networks participate
38 * 19 = 722 nodes participate in the SPoRT Challenge.
The new speaker list contains 38 results, 1 from each network.

Given example attack scenario:
Given a network with 400 nodes where each 20 nodes are creating a Smilo network. In this case a attacker needs 264 malicious nodes.
400 nodes = 4 Mio Smilo tokens, thats around 2% of the total amount of Smilo.
If Market Cap = $1 Mio, the attack price is $13,2k & 264 servers.

This is only the price to attack the SPoRT protocol. As long as they obey all other protocol rules, there is nothing wrong. The only profit to make here is an attack on the mining fee, which is 0,001 XSP for each block.

The profit vs cost won't justify the attack: 
The cost for a cloud mining rig with 264 servers ~ $15k month.
The profit will be 164.25 XSP.

    

## So, the idea here is to use Nakamoto consensus (e.g. PoW, PoS type of protocols) in combination with BFT-type protocols, correct?

PoS and PoW is surely not new but the point here is the segregation of network in small chunks, 20 nodes in our case. It is much easier to control than treating a network with thousands of nodes together. Even to identify bad actors, when a chunk allows a bad actor to enter it means none of them are trustable. This is very hard to reproduce dealing thousands of nodes together. The highlight here is the capacity and velocity of bad actor detection, allowing better and safer networks without delegating control.

The goal on the network of networks is cooperation between nodes in a network.
The block reward for being a speaker will be divided by the network, since they cooperate and all participate in securing the network. 
Networks will do their best to be secure and honest in order to increase their rewards.
- The network needs to cooperate with the referee to become the next speaker.
- The network needs to cooperate with their speaker to make sure a valid block is published.


If 100% act against the protocol, 100% will be rewarded.
If >33% act bad, there will be no reward (and the speaker can get blacklisted/get a penalty)

Distributing block rewards to those that identify the bad actors motivates all nodes in the network to cooperate for a reward.  This also takes care of 'the fear of small networks in the network'.  When there are 20 nodes in a network, one can get 20 times a block reward in the upcoming N blocks, while only speaking once. The netto block rewards result is equal, but the motivation is bigger.


## Nodes can blacklist other nodes, but how will they re-enter the network?

Nodes only blacklist nodes that act bad. (eg: Signing and creating invalid blocks), The node is blacklisted by all nodes that will not work with that node. Re-entering the network in the same network is impossible, since nobody will trust that node again.
To re-enter the game the node owner must: 
- Connect to another network
- Move funds to a new address and reconnect after 120 blocks. (new wallet address)
Smilo node needs to own 10k Smilo on their address for more then 120 blocks, to prevent nodes hopping to speaker networks to collect extra rewards.


## There is no proof of correctness of the protocol?
This Q is mentioning the PoW position and the proof of correctness is the expected answer from proof of work. Since our challenge is extremely easy there is only one possible result. Compared to Bitcoin where they are looking for a nonce, there are lots of possible answers which makes proof of correctness more relevant.

## There seems to be no penalties for Byzantine behaviour of nodes (accept blacklisting); this is in contrast with, for example Casper, where slashing is used to penalize (Byzantine behaviour results in a reduction of funds) nodes. So, as long as I do not get blacklisted, I can attempt to attack the network without any costs. Correct?

We believe correct penalties are good practice. 
Since a block is hashed and signed, we can verify and validate the incorrect actor, even when we don’t receive the block 1-on-1.
The penalty for pushing false transactions is:
- 1000 Smilo (10% of the Masternode funds)
The penalty will be distributed to the good actors in the speakers network, 38 - N nodes, where N is speaker and other reported bad actors.

The goal is to prevent possible attacks. Although penalties are great, it can cause some serious problems.
- losing funds by an system error
- The whole network (>66%) needs consensus on the penalty, therefore the whole block (that is the proof of misbehavior) must be broadcasted/flagged.

Attempting to attack Smilo network without any costs is not possible.
Computer resources and full nodes costs money. Bad blocks/transactions are not accepted by good actors. Even though an attacker wants to attack our network, bad blocks will only be added by bad actors. Creating a fork. To keep this fork up and running, the attacker needs >66% of the resources up and running, containing enough Smilo to participate. 

Example:
250 nodes are securing the network:
84 nodes are ok!
166 nodes are bad! = 166 * 10.000 = 1.66 Mio Smilo (>66% of the actors)

Even if the attacker pulls it off to create a bad block, the 84 good nodes will not add this block (because it is invalid). The next speaker in line (or the third, or the fourth, or the fifth) will create a correct block. This will be added to the nodes.

Since full-clients validate nodes/blocks, they will not send any transactions to the wrong fork. This results in a fork which will only survive for as long as the bad actors are turned on. 

Masternodes can participate with normal hardware and networks, as long as there is enough cpu, disk space and bandwidth available. The only need is validating a block within 16 seconds. Bigger computers/dedicated servers/newer hardware have a increased chance of becoming the next speaker, since it will solve the SPoRT challenge quicker. And therefore guide the network into a new block creation. 

Since the network is cooperating, the maximum speed is equal to the fastest node in the network. The more fast nodes are in a network, the more blocks are generated by the network.



## How many nodes will smilo foundation be running to secure the network ?
The Smilo foundation supports the network by running multiple sets machines with different hardware specs. These are monitored 24/7 for disk space, cpu usage, memory usage. The small machines will probably crash  first, the bigger machines will catch up the resource problems. Generating a buffer for the network.

## How can Smilo BFT+ be 99,9% secure ?
The 99.99% is based on the fact that full- clients validate the chain. That way, all wallets/transactions have some kind of 2FA, which ensures to only send transactions to the correct chain. That way, bad actors don't have the same transactions as the good chain, and we don't need to revert transactions after a fork..

And if there is always > 1 node containing a correct chain, you need more than 99.99% of bad actors.. (a good node will never allow transactions that are not valid.)

The node probably doesn't generate blocks anymore, but the chain is safe.. and waiting for new good actors...

The bad chain only survives if they stay bad, and up and running. But the good chain will always be recoverable. And clients should validate the network..

What if the bad chain survives by staying bad ? what will happen in this case ?
Then there survives a bad chain. A bad chain can be a fork, maybe there is even a need for the bad chain. Clients will only connect and send transactions to a bad chain if they agree to ‘feed’ the bad chain. This means a software update to allow the bad block and proceed to sync the complete bad chain.


# What did you make and why is this a game-changer? 

Smilo is offering unique private smart contracts, called Vaults on its decentralized blockchain platform. These Smilo Vaults are essentially one node side chains of which the content is mutable but the anonymous transaction validation is stored on chain. This will allow individuals to fully control their personal data in their interactions with organizations, both public and private. The contents can be amended and even deleted, which makes this solution unique and a game-changer. 

We have developed a example use case: An individual wants to interact with an organization and therefore is required to expose, hand over or share their personal data. 

For this particular purpose, the biometrical data on any smartphone can, through the Smilo Vault, be safely and anonymously shared with the relevant stakeholders in an airport, for example. This data connected to the Vault’s address will only temporarily and upon consent, become available for validation/identification 12 hours before the flight to the cameras on the passenger’s track, stored in the memory. After verification, the memory will be wiped and the passenger has the possibility to also delete the contents of their Vault.

So a handsfree, smooth, safe and GDPR compliant solution that will enhance the passenger experience, creating a more efficient passenger flow and a data streamline in which the passenger is in control while ensuring airport security. 

## How does blockchain, AI or another tech used by you make a difference for privacy focused applications? Clearly explain why this result was not possible with any other technology or a simple database. 

The core challenge to reach true privacy is to keep the user in control of its personal data and make the solution GDPR compliant in a decentralized environment. 
Smilo Public Enterprise Blockchain can ensure that in the entire flow, the personal data, (eg: biometrics of a user), could be managed in such a way that it would: 
* Remain anonymous to anyone but the passenger and the access points
* Would not be handed over to a central database but kept in control of the passenger
* Would be treated with the utmost security to block any type of breach or fraud
* Would allow for proper identification and validation by Customs, KLM, Duty Free etc.
* The data would be mutable to comply with GDPR regulations

All of this would in essence not be possible with any centralized database solution. Not even with any regular decentralized solution as this would imply public access and immutablilty of data. Smilo has invented a way in which it is able to offer a combination of decentralized and permissioned data management through its private smart contracts – Smilo Vaults.
