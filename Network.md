Smilo's network is set up on the blockchain, where full-nodes keep the network alive. We need to maintain a proper structure for the network to be fully operational. 

The Smilo Core connects default to the network as a client and becomes a node when it is connected to enough nodes and ready to receive messages.

For visualisation, lets say that a full-node has 3 network adapters: adapter1, adapter2 and adapter3.

![](https://i.imgur.com/G26jx78.jpg)

Full-nodes are connected to 2 node-networks (adapter1 and adapter2), clients are connected to adapter3 (each full-node has an adapter3 for clients). 

There is no need to track clients on adapter3, we only receive Transactions and Messages from clients, NO BLOCKS.
We also broadcast transactions, messages and blocks to clients, when received from adapter1 or adapter2 and verified.

* Received Blocks, Transactions, Messages from adapter1 are, after verification, broadcasted to adapter2 & adapter3
* Received Blocks, Transactions, Messages from adapter2 are, after verification, broadcasted to adapter1 & adapter3
* Received Transactions, Messages from adapter3 are, after verification, broadcasted to adapter1 & adapter2


### **What do we store in the peers-list?**

We only store full nodes in the peers.list:

**node_id:** public key that signs blocks 

**node_ip:** ip-address to connect to 

**version:** Smilo protocol version 

**blacklisted:** false/true (default false) 


### **What do we store after connecting?**

**network_adapter:** adapter1/adapter2 

**node_id:** public key that signs blocks 

**node_ip:** ip-address to connect to 

**version:** Smilo protocol version 

**node_network:** if new > timestamp of network create date + first 5 chars of public key



# Network of networks
When the Smilo Core client becomes a full node, it will connect to a network of networks.

The client connects to two node networks, consisting of 20 unique nodes. Since your own client is one of those 20, there will be 38 ((20-1)*2) unique nodes connected to each node. This is the same for every node, which will result in a network of networks. 

This is an important feature for Smilo's protocol: Smilo Byzantine Fault Tolerance with Smilo Proof of Resource Time (SPoRT). Where the network that generated the last block broadcasts a challenge to their surrounding network, which will determine the next speaker (which generates the next block). More information about SPoRT can be found on the [SPoRT page](https://github.com/Smilo-platform/Wiki/wiki/SPoRT)

# Blacklist
Within the network there will be a blacklist feature. There are three requirements for a node and/or network to be blacklisten from the network:
* The hash is valid
* The signature is valid
* One or more transactions are invalid (which will result in invalid blocks)
If the hash or signature are invalid, then the block will never be broadcasted in the first place. 

Blocks can become invalid if:
* A node tampered with the block, this results in invalid hash and/or signature
* There are invalid transactions in the block, the block generating code is corrupt
* A node can blacklist another node

A node will be blacklisted when:
* A node sends false block(s) (blocks which contain invalid transactions) and will be disconnected from the network if there is less than 66% consensus. 

A network will be blacklisted when:
* A network verifies false block(s) (blocks which contain invalid transactions and will be disconnected from the network if there is less than 66% consensus. 

All the nodes that approved the invalid block will be blacklisted and disconnected from the network. This will result in a split, where the blacklisted nodes will become a new network (also known as a fork). 

