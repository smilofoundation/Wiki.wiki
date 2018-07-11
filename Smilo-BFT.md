## What is Smilo BFT?
A blockchain is a decentralised system which consist of multiple actors. How each actor acts depends on the information available to them and their incentives.
When a new block is broadcasted to the network, each actor has the option to add or reject that block to their copy of the ledger. To achieve a **consensus** the majority of actors must decide on a single state.
In order to achieve consensus, Smilo has created their own Byzantine fault tolerant, secure consensus protocol.

### The 2 Generals problem
In 1975 (named "The 2 generals problem" in 1978) [SOME CONSTRAINTS AND TRADEOFFS IN THE DESIGN OF NETWORK COMMUNICATIONS](http://hydra.infosys.tuwien.ac.at/teaching/courses/AdvancedDistributedSystems/download/1975_Akkoyunlu,%20Ekanadham,%20Huber_Some%20constraints%20and%20tradeoffs%20in%20the%20design%20of%20network%20communications.pdf) from Akkoyunlu, Ekanadham and Huber describes a scenario where two generals attack a common enemy. General 1 is the "Leader" and General 2 is the "Follower". There armies aren't strong enough to attack by themselves. to defeat the common enemy, they have to cooperate and attack at the same time.

When general 1 wants to plan an attack he has to inform General 2. Sending a messenger across camps delivering the time and date is not secure. There is a possibility that the messenger get captured by the enemy and alter or prevent the message from delivering. This will result in a 1 army attack, while General 2 hold their ground.

Even if the message is delivered, General 2 has to confirm (acknowledge) that he received the message, so he responds with a messenger, waiting for an confirmation of the received confirmation. Ending up in an infinite loop of acknowledges where the generals are unable to reach an agreement.

### The byzantine Generals problem
In 1982 Lamport, Pease and Shostak published ["The Byzantine Generals Problem"](https://web.archive.org/web/20170207104645/http://research.microsoft.com/en-us/um/people/lamport/pubs/byz.pdf), an updated "Two generals Problem". Instead of two generals, they described a scenario with more then two generals.
Since one or more generals can act as an traitor, this introduces new complications. 
The first General is now a commander. And all other Generals are degraded to lieutenants. 

To achieve consensus, the commander and every lieutenant must agree on the same result. (in this case: retreat or attack)

_A commander must send an order to his n-1 lieutenant such that:_

_1. All loyal lieutenants obey the same order_
_1. if the commander is loyal, then every loyal lieutenant obeys the order he sends._

Even if the commander is a traitor, all lieutenants must still achieve consensus, taking a majority vote.
To result of the consensus is based on the majority of votes the lieutenant observes.

**_Theorem:** For any m, Algorithm OM(m) reaches consensus if there are more than 3m generals and at most m traitors._

Therefore the actors can reach a consensus when ≥ 2/3 is honest. If ≥ 1/3 of the actors are traitors, the consensus is not reached. No attack is coordinated and the enemy will win this battle.

![](https://cdn-images-1.medium.com/max/800/1*mu-EwIKB7XBa1iqUl89sKg.png)

m = 0 → no traitors, each lieutenant is loyal

m > 0 → each lieutenants final choice comes from the majority of all lieutenants choices

![](https://api.media.atlassian.com/file/f301b199-ecfb-4443-8dd5-84dbc73856af/image?mode=full-fit&client=9ee9e671-4330-4052-9120-bb7b4b55fbf6&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI5ZWU5ZTY3MS00MzMwLTQwNTItOTEyMC1iYjdiNGI1NWZiZjYiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmYzMDFiMTk5LWVjZmItNDQ0My04ZGQ1LTg0ZGJjNzM4NTZhZiI6WyJyZWFkIl19LCJleHAiOjE1MzEzMTYzNTIsIm5iZiI6MTUzMTMxMjk5Mn0.zYOjERZVHbb6zwl4LYLXu78ZbCfFJ3co4Rv3xH4mjtY)

### Smilo Byzantine Fault Tolerance with SPoRT (Smilo's Proof of Resources and Time)
Smilo Platform faces the same challenges, and more. Since we are an open platform (permissionless) every Smilo Holder can be a lieutenant or commander.
Therefore the Smilo network needs to handle thousands of actors and all of them can be a traitor. As the number of transactions and network size increase, Smilo must be able to scale proportionally.
If it cannot scale with demand then transactions will be delayed or never processed at all.

To prevent every single actor communicating with every other actor, we bring structure to the network.
And for structure we need rules.

**Rules**
* Smilo network exist of multiple networks of nodes
* All nodes are untrusted
* All networks are untrusted
* All nodes are connected to 2 networks
* 2 Nodes are NOT connected to the same 2 networks
* A network contains 2 till 20 nodes
* A node unique ID is there public address.
* A Full-node must contain 10.000 Smilo to show he's had a reason to secure the network (and prevent Sibling attacks)
* A block/transaction will be validated by a network first
  * If a node send false blocks it will be blacklisted and disconnected from a network. < 66% consensus
  * If a network sends a false block it will be blacklisted and disconnected from the network. < 66% consensus

**Smilo nodes (Actors)**
Every Smilo node has 3 virtual "network adapters".
Adapter 1 and 2 is used for building a p2p network with full-nodes.
Adapter 3 is for client connections and does not support all functionalities from adapter 1 & 2.

![](https://api.media.atlassian.com/file/06c59daf-3c7b-4f96-90ac-05180d387208/image?mode=full-fit&client=9ee9e671-4330-4052-9120-bb7b4b55fbf6&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI5ZWU5ZTY3MS00MzMwLTQwNTItOTEyMC1iYjdiNGI1NWZiZjYiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjA2YzU5ZGFmLTNjN2ItNGY5Ni05MGFjLTA1MTgwZDM4NzIwOCI6WyJyZWFkIl19LCJleHAiOjE1MzEzMTYzODUsIm5iZiI6MTUzMTMxMzAyNX0.0-MiPchx2tCqvCpIoikn85fGL4gJgNdfSG_pSaTMqzI)

The Smilo node adapters are connected to 2 different node networks, each containing up to 20 unique nodes.
Making the total node connections: 19 + 19 = 38 unique nodes.

Since these 19 nodes in the network are not allowed to connect to a second network containing > 1 node that is in the first network, each node is connected to 19 other unique nodes.
Creating a network of 19 * 19 + 20 = 381 nodes within a couple of networks. Since more Full-nodes connect, the more networks are spawned to secure the blockchain.

![](https://api.media.atlassian.com/file/df862bcd-8261-4402-b79c-f6cd96c0de1c/image?mode=full-fit&client=9ee9e671-4330-4052-9120-bb7b4b55fbf6&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI5ZWU5ZTY3MS00MzMwLTQwNTItOTEyMC1iYjdiNGI1NWZiZjYiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmRmODYyYmNkLTgyNjEtNDQwMi1iNzljLWY2Y2Q5NmMwZGUxYyI6WyJyZWFkIl19LCJleHAiOjE1MzEzMTY3OTEsIm5iZiI6MTUzMTMxMzQzMX0.HqCVC9xTmgRJx4BAQnTRnGEIvnK1cFdXtVJv__I2DV4)

![](https://api.media.atlassian.com/file/cc0d731a-333c-4afb-9b1b-8f2aaa4f83fc/image?mode=full-fit&client=9ee9e671-4330-4052-9120-bb7b4b55fbf6&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI5ZWU5ZTY3MS00MzMwLTQwNTItOTEyMC1iYjdiNGI1NWZiZjYiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmNjMGQ3MzFhLTMzM2MtNGFmYi05YjFiLThmMmFhYTRmODNmYyI6WyJyZWFkIl19LCJleHAiOjE1MzEzMTY4MjksIm5iZiI6MTUzMTMxMzQ2OX0.EesmNHCqLq3piXtIjYbcJcu6NdFhZ8-YJ8b_YNpLj6U)

### Business Rules
* Testnet/Mainnet exist of multiple networks of nodes
* All nodes are untrusted
* All nodes are connected to 2 networks
* 2 Nodes are NOT connected to the same 2 networks
* A network contains 2 till 20 nodes
* A node unique ID is there public address.
* A node must contain a 10.000 Smilo to act as an 'Speaker'
* A block/transaction will be validated by a network first
* If a node send false blocks it will be blacklisted and disconnected from a network. < 66% consensus
* If a network sends a false block it will be blacklisted and disconnected from the network. < 66% consensus

![](https://api.media.atlassian.com/file/ead93f1d-c25a-4082-9313-4d90f8791eab/image?mode=full-fit&client=9ee9e671-4330-4052-9120-bb7b4b55fbf6&token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI5ZWU5ZTY3MS00MzMwLTQwNTItOTEyMC1iYjdiNGI1NWZiZjYiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOmVhZDkzZjFkLWMyNWEtNDA4Mi05MzEzLTRkOTBmODc5MWVhYiI6WyJyZWFkIl19LCJleHAiOjE1MzEzMTY4NzEsIm5iZiI6MTUzMTMxMzUxMX0.toFQxQCnn_75Ctj0wHCiVJUJI0C_paY0bhOagBQsX50)

## Use case
6 nodes are connected through 4 networks.

### Network
![](https://i.imgur.com/TIPqztM.png)

### Nodes
![](https://i.imgur.com/fYMjVA4.png)

### Scaling with nodes

**20 nodes per network**
There are max 20 nodes in a network

Network A: 20, Network B: 20, node X is the bridge between network A and network B: thus 20 + 20 -1 = 39 unique nodes.
All nodes are connected to a second network that does not include a node from the network on the first adapter.
Node X: network A + B
Network A: 19 nodes
Network B: 19 nodes

Nodes from network A + B can connect to each other, resulting in 19 new networks.
Total networks: 21
Total nodes: 39

Each new connecting node can connect to 2 the 19 new networks, each network has 18 connections available.
Total available connections: 19 * 18 = 342 connections for 171 nodes.

Total networks: 21
Total nodes: 39 + 171 = 210

Result:

* All networks are not more then 1 step away.
* A node is connected to 38 other nodes.
* Each node verify 2 networks
* A network can blacklist attackers
* Broadcasting messages are reduced by 50% (from network A => network B, or vice versa)

### Transaction

**Node A receive a TX through RPC from a client.**
* Node A validate TX
* If TX is valid
  * Put TX in PendingDataPool
  * Broadcast TX to all peers in both networks  (N2, N4)
* if TX is invalid, nothing happens. (TX is dropped and an error is returned to RPC client.)

**Node A receive a TX through P2P from node B**
* If TX is in PendingDataPool, do nothing
* Node A validate TX from B (network N2)
* If TX is valid
  * Place TX in PendingDataPool 
  * Broadcast TX to all peers in network N4  (N4: D,F)
  * No need to broadcast to N2, B already broadcasted to N2 (N2: A, B, C)
* if TX is invalid, nothing happens. (TX is dropped preventing further spread and DDos-attacks.)
* Transaction might reach node again through second network, or in a block.
  * B broadcast to N2 and N1
  * A validates TX as invalid (N2)
  * D validates TX as valid (N1)
  * D broadcast TX over second network (N4)
  * A is in N4 and will receive TX from D.
  * (This will only happen if TX is probably valid)

**Notes**
Processing transactions are no security problem. This only turns TX into status pending.
Even if nodes are damaged, meaning harm or hacked, you validate your own transactions before putting them into a pendingDataPool.
The harm and fear is from transactions in blocks. These needs to be validated, which can take a lot of time.
The pendingDataPool contains only validated TX's. To increase block validation we only need to validate transactions in blocks that are not present in the pendingDataPool.

**PendingDataPool**
There is no need to add a status to TX's in the pendingDataPool.
They are all pending. It is no use to make them valid or invalid.

If a TX is not in the first Block after validation it can be invalid.

**Example:**
TX-1000: Send 2 Smilo from address A to address B, valid because address A contains 3 Smilo
Block100: TX-1001: Send 3 Smilo from address A to address C, valid because address A contains 3 Smilo, resulting in 0 Smilo
Block101: contains TX-1000, pendingDataPool contains TX-1000, but is still invalid.

# Speaker
Each block will be generated by the speaker, which will be determined by the Smilo Proof of Resource Time (SPoRT) protocol. More info on the speaker and the selection of it can be found on the [SPoRT](https://github.com/Smilo-platform/Wiki/wiki/SPoRT) page. 

In short: The node that had the fastest correct response (who is not within the same two networks as the previous speaker) will become the new speaker and will generate the upcoming block. 

See the following block generating process below:

**Node A (N2) has won the PoET (Started by N1) and can generate the next block**
* The Block is generated, signed and broadcasted to all peers in the first network  (N2: B, C)
  * COMMIT BLOCK <HASH>
  * B and C verify Block and broadcast result to network 2 (N2).
    * A broadcasted the Block, only node approved/generated Blocks are broadcasted.
    * B broadcasts result to A,C
      * APPROVE BLOCK <HASH>
      * REJECT BLOCK <HASH> <ERROR_CODE>
    * C broadcasts result to A,B
    * All nodes received the results from all nodes in network N2 (or at least 2/3 of the results, if all results are valid)
      * result: ≥ 2/3 valid
        * Block is valid in first network
        * Broadcast to second network
          * if second network is valid
            * Block is approved
          * if second network is invalid, verify block again
            * if valid, disconnect and blacklist from nodes that reject blocks (You or them are an Attacker, damaged or defect!) The nodes in the second network that approved will also blacklist the rejecting nodes. Result in a split: A new network with blacklisted nodes. Bad/defect actors will generate a fork.
      * result: < 2/3 valid
        * node A broadcasted invalid block
          * Blacklist node
          * Disconnect node from network?
      * Network start new PoET challenge

# COMMIT
The block will be generated by the speaker, signed and broadcasted to all the peers in the first network. The speaker will COMMIT the block to the network. The speaker (just like every other node) is connected to two networks directly. One network will verify the block and broadcast the result to the second network.  

# APPROVE
If the first network verifies the block, then the same block will be broadcasted to the second network. If the second network also verifies the block, then the block is APPROVED. 

# DECLINE
The block can be DECLINED (aka invalid) if:
* A node tampered with the block, this results in invalid hash and/or signature
* There are invalid transactions in the block, the block generating node is corrupt
* A node can blacklist another node.

