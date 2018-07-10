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


### **What do we store after connecting? (STORE IN ARRAY?!)**

**network_adapter:** adapter1/adapter2 

**node_id:** public key that signs blocks 

**node_ip:** ip-address to connect to 

**version:** Smilo protocol version 

**node_network:** if new > timestamp of network create date + first 5 chars of public key



# Network of networks


# Blacklist