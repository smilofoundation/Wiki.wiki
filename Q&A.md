> This page is a collection of questions raised during presentations/meetings and have to be added to the wiki.

## The SPoRT challenge is a bit vague, as well as the network size. In the SPoRT protocol description they state that per sport (tired of CaPs)-round 722 nodes can participate. But reminder, they also state that it is a permissionless network – I don’t see how that matches.

Smilo is PoS based and Sport challenge is a term for an algorithm that has main purpose of determinate which is the fastest available node at that time. Considering some established conditions all nodes agreed previously. Anyone on the network is allowed to participate given it has the minimum of 10k smilos available for staking.

The SPoRT Challenge is initiated each round by the last speaker. All nodes validate the results. Each 16 seconds a SPoRT challenge is initiated. 
- So yes, not all nodes participate on each SPoRT challenge. 
- The networks are permissionless since there is no authority to determine which node can be in which network. The SPoRT challenges are forwarded and triggered by the referees (the nodes that are in the network of the speaker), but the speaker cannot determine which nodes has to be in that network.

![](https://github.com/Smilo-platform/Wiki/raw/master/images/simpleNetworkDiagram.jpg)

_Simple drawing of the networks and nodes. In reality, each network has 20 nodes, and therefore far more networks connected. This lead to increasing the participating nodes and networks and decreases the possibility to become a speaker._

The speaker (in the center) broadcast (red arrows) the Challenge to the referee, the referees broadcast (green arrows) to their second network.
The response is broadcasted back, hashed and signed by the node that found the result. The speaker publish the end result, containing a list of results for the next speaker.

The next N rounds (In this example 4), the networks where the speaker participated, cannot participate in SPoRT challenges. This is to prevent networks to cooperate in speaker decisions. The number 4 is currently an example. As the networks will grow, this number of 4 rounds will be increased by a logarithmic.
We will update our wiki with the exact algorithm.

![](https://github.com/Smilo-platform/Wiki/raw/master/images/simpleNetworkDiagram2.jpg)

_This image must be read as a world map, top and bottom are connected, and left and right is connected._

The used images are uncomplicated, in reality the network of networks have much more connections to different networks, allowing the speaker selection unable to manipulate. Preventing speakers to speak most of the time.

![](https://github.com/Smilo-platform/Wiki/raw/master/images/networkOfNetworks.png)

_How the network actually looks like with > 200 nodes. Networks are all criss-cross connected, preventing sibling networks._

### The sport-protocol is a challenge based on resources and time (PoW, anyone?) which requires calculation. Of course, they can significantly reduce the PoW difficulty which requires less energy. Still, every round all participants start to calculate on their puzzles.

Every SPoRT challenge shall be held with all full nodes on a 1-network distance from the old speaker. The challenge is a simple PoW sum, to proof that the node is not busy, their chain is uptodate and they hold the correct chain. So that the actual speaker can understand which node has more available resources to perform computations for the network. Since the challenge is only performed by the nodes on a 1-network distance, the energy spending is a small fraction of a full network.

### Once the sport challenge has been solved, the speaker will initiate a new challenge. If speaker1 does not initiate a challenge, speaker 2 will act as a backup and initiate a challenge. Timing-attacks come to mind here. Also, synchronizing time in such networks is extremely difficult

All nodes keep a book of past and present speakers. The speakers are validated by the nodes. Since all nodes are aware of the speakers list the nodes only allow blocks from valid speakers. When speaker 1 is down/bad actor/crashed or 16 seconds has passed, Speaker 2 will act as a backup. In the worst case scenario, nodes get blocks from 2 different speakers: Speaker 1 & Speaker 2. Speaker 1 block is always the real block, unless the block is invalid (Good signature, good hash, bad transactions).
At a given time a smilo network may have N speakers running together and creating blocks, but this won’t be an issue as the longest chain always prevails over the others. Good nodes when realise they are falling back or following a bad chain, will re-sync using the network state of another network close by.

### Another attack that comes to mind, speaker 1 could initiate a challenge after speaker 2 initiated a challenge. However, speaker 1 send the challenge to another node before broadcasting it, which gives the other node a significant advantage in time. As there must be at least one block before a network can speak again, and 4 blocks must be present before the same node can become a speaker again, it requires 3 networks with 5 nodes distributed over these networks to break the protocol. So I need only 5/722= 0.007% of the network capacity to break the protocol. Compare this to Nakamoto consensus (51%) and BFT (66%)

Speaker will only send the challenge after it creates the block and persist it successfully on blockchain, nodes will only receive and accept a challenge from current speaker and not from other nodes pretending to be speaker. If speaker 2 sent a challenge this means it was accepted as a current speaker. In such scenario, speaker 1 is no longer eligible to send messages.
Also you are not considering the time required by the Fullnode to process the sport challenge and the attacker should be the first to answer for several consecutive rounds and that the speaker should not be part of the old speaker network.

Due to the network structure:
2 * 19 = 38 networks participate
38 * 19 = 722 nodes participate in the SPoRT Challenge.
The new speaker list contains 38 results, 1 from each network.

Given example attack scenario:
Given a network with 400 nodes where each 20 nodes are creating a smilo network. In this case a attacker needs 264 malicious nodes.
400 nodes = 4 Mio Smilo tokens, thats around 2% of the total amount of Smilo.
If Market Cap = $1 Mio, the attack price is $13,2k & 264 servers.

This is only the price to attack the SPoRT protocol. As long as they obey all other protocol rules, there is nothing wrong. The only profit to make here is an attack on the mining fee, which is 0,001 XSP for each block.

> The profit vs cost won't justify the attack: 
> The cost for a cloud mining rig with 264 servers ~ $15k month.
> The profit will be 164.25 XSP.

### So, the idea here is to use Nakamoto consensus (e.g. PoW, PoS type of protocols) in combination with BFT-type protocols. This is not new.

PoS and PoW is surely not new but the point here is the segregation of network in small chunks, 20 nodes in our case. It is much easier to control than treating a network with thousands of nodes together. Even to identify bad actors, when a chunk allows a bad actor to enter it means none of them are trustable. This is very hard to reproduce dealing thousands of nodes together. Highlight here is the capacity and velocity of detect intruders and block not only it but all others that allowed it to enter.

The goal on the network of networks is cooperation between nodes in a network.
The block reward for being a speaker will be divided by the network, since they cooperate and all participate in securing the network. 
Networks will do their best to be secure and honest in order to increase their rewards.
- The network needs to cooperate with the referee to become the next speaker.
- The network needs to cooperate with their speaker to make sure a valid block is published.

If 100% act against the protocol, 100% will be rewarded.
If >33% act bad, there will be no reward (and the speaker can get blacklisted/get a penalty)

Distributing block rewards to those that identify the bad actors motivates all nodes in the network to cooperate for a reward. 
This also takes care of 'the fear of small networks in the network'. 
When there are 20 nodes in a network, one can get 20 times a block reward in the upcoming N blocks, while only speaking once.
The netto block rewards result is equal, but the motivation is bigger.

### Nodes can blacklist other nodes, but how will they re-enter the network?

Nodes only blacklist nodes that act bad. (eg: Signing and creating invalid blocks), The node is blacklisted by all nodes that will not work with that node. Reentering the network in the same network is impossible, since nobody trust the node.
To reenter the game the node owner must: 
- Connect to another network
- Move funds to a new address and reconnect after 120 blocks. (new wallet address)

A Smilo node need to have 10k Smilo on their address > 120 blocks, this is to prevent nodes hopping to speaker networks.

### There is no proof of correctness of the protocol

This Q is mentioning the PoW stuff and I am right here the proof of correctness is the expected answer from proof of work, since our challenge is extremely easy there is only one possible result. Comparing with bitcoin where they are looking for a nonce, there are lots of possible answers what makes proof of correctness more relevant.

### There seems to be no penalties for Byzantine behaviour of nodes (accept blacklisting); this is in contrast with, for example Casper, where slashing is used to penalize (Byzantine behaviour results in a reduction of funds) nodes. So, as long as I do not get blacklisted, I can attempt to attack the network without any costs.

We believe correct penalties are good practice. 
Since a block is hashed and signed, we can verify and validate the incorrect actor, even when we don’t receive the block 1-on-1.
The penalty for pushing false transactions is:
- 1000 Smilo (10% of the Masternode funds)
The penalty will be distributed to the good actors in the speakers network, 38 - N nodes, where N is speaker and other reported bad actors.

The goal is to prevent possible attacks. Although penalties are great, it can cause some serious problems.
- losing funds by an system error
- The whole network (>66%) need consensus on the penalty, therefore the whole block (that is the proof of misbehavior) must be broadcasted/flagged.

Attempting to attack Smilo network without any costs is not possible.
Computer resources and full nodes costs money. Bad blocks/transactions are not accepted by good actors. Even though a attacker wants to attack our network, bad blocks will only be added by bad actors. Creating a fork. To keep this fork up and running, the attacker need >66% of the resources up and running, containing enough Smilo to participate. 

Example:
250 nodes are securing the network:
84 nodes are ok!
166 nodes are bad! = 165 * 10.000 = 1.66 Mio Smilo (>66% of the actors)

Even when the attacker pulls it off to create a bad block, the 84 good nodes will not add this block (because it is invalid). The next speaker in line (or the third, or the fourth, or the fifth) will create a correct block. This will be added to the nodes.

Since our full-clients validate nodes/blocks by themself, they will not send any transactions to the wrong fork.
This results in a fork which will only survive for as long as the bad actors are turned on. 

Masternodes can participate with normal hardware and networks, as long as there is enough cpu, disk space and bandwidth available. The only need is validating a block within 16 seconds. Bigger computers/dedicated servers/newer hardware have a increased chance of becoming the next speaker, since it will solve the SPoRT challenge quicker. And therefore guide the network into a new block creation. 

Since the network is cooperating, the maximum speed is equal to the fastest node in the network. The more fast nodes are in a network, the more blocks are generated by the network.