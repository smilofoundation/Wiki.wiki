# SPoRT

SPoRT stands for Smilo Proof of Resource Time. The SPoRT challenge determines which node (speaker) will generate the upcoming block. After a certain block is generated, the SPoRT challenge will start over again to determine the next node (speaker) that will generate the upcoming block and so on. The last generated block network is responsible for selecting the next speaker. 

The speaker of the last generated block will start a new SPoRT challenge. This challenge is a mathematic calculation which is based on the timestamp and difficulty. The speaker will send the challenge to the nodes within his own network, which is 38 unique nodes. These 38 nodes within the same network won't be able to become the next speaker, which gives a fair chance to all nodes within the network to become the next speaker. 

These 38 nodes will broadcast the challenge within their own network. Each node has one network to broadcast the challenge to, since one of their two networks is the one where the current speaker is located. If all surrounding networks are experiencing maximum capacity (which is 20 nodes per network), then there will be 38*19=722 nodes participating in the challenge per block (one of the 20 nodes is broadcasting the challenge and not allowed to participate in the challenge itself). 


