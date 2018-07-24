# SPoRT

SPoRT stands for **Smilo Proof of Resource and Time**. The SPoRT challenge determines which node (speaker) will generate the upcoming block. After a certain block is generated, the SPoRT challenge will start over again to determine the next node (speaker) that will generate the upcoming block and so on. The last generated block network is responsible for selecting the next speaker. 

In the following example we assume that the connected networks have reached full capacity of 20 nodes per network. 

The speaker of the last generated block will start a new SPoRT challenge. This challenge is a mathematic calculation which is based on the timestamp and difficulty. The speaker will send the challenge to the nodes within his own network, which is 38 unique nodes. These 38 nodes within the same network won't be able to become the next speaker, which gives a fair chance to all nodes within the network to become the next speaker. 

These 38 nodes will broadcast the challenge within their own network. Each node has one network to broadcast the challenge to, since one of their two networks is the one where the current speaker is located. If all surrounding networks are experiencing full capacity (which is 20 nodes per network), then there will be 38*19=722 nodes participating in the challenge per block (one of the 20 nodes is broadcasting the challenge and not allowed to participate in the challenge itself). 

The participating nodes will accept the challenge and work on their response. After they come up with a response, they will send their response to the referee. The referee is the node which broadcasted the challenge to the network and is within the same network as the speaker. All referees will collect the responses of the challenged nodes within their network. They determine which node within their network has responded with the correct answer in the shortest amount of time. The referees will send the fastest response back to their other network, where the current speaker is located. 

This will result in 38 correct responses. The network, which includes the current speaker, will determine who had the fastest response. The node with the fastest response will become the new speaker for the next upcoming block.

The SPoRT challenge has 2 additional rules:
* **A network can not speak 2 times in a row**
* **When a node is a speaker, it can not speak for the next 4 blocks**



