# SPoRT

SPoRT stands for **Smilo Proof of Resource and Time**. The SPoRT challenge determines which node (speaker) will generate the upcoming block. After a certain block is generated, the SPoRT challenge will start over again to determine the next node (speaker) that will generate the upcoming block and so on. The last generated block network is responsible for selecting the next speaker. 

In the following example we assume that the connected networks have reached full capacity of 20 nodes per network. 

The speaker of the last generated block will start a new SPoRT challenge. This challenge is a mathematic calculation which is based on the timestamp and difficulty. The speaker will send the challenge to the nodes within his own network, which is 38 unique nodes. These 38 nodes within the same network won't be able to become the next speaker, and will act as referees for the SPoRT challenge.

These 38 nodes (referees) will broadcast the challenge within their own network. Each node has one network to broadcast the challenge to, since one of their two networks is the one where the current speaker is located. If all surrounding networks are experiencing full capacity (which is 20 nodes per network), then there will be 38*19=722 nodes participating in the challenge per block (one of the 20 nodes is broadcasting the challenge as a referee and not allowed to participate in the challenge itself). 

The participating nodes will accept the challenge and work on their response. Depending on the **Resources an Time** available, they will calculate the SPORT challenge response. After they come up with a response, they will send their response to the referee. The referee is the node which broadcasted the challenge to the network and is within the same network as the speaker. All referees will collect the responses of the challenged nodes within their network and broadcast the first responses to the SPEAKER network.

This will result in 38 correct responses. The network, which includes the current speaker, will determine who had the fastest response. The node with the fastest response will become the new speaker for the next upcoming block.
The list of result will be signed and broadcasted by the speaker and approved/broadcasted by the referees.

The new speaker (first on the list) will generate a new block and start a new sport challenge.
The numbers 2 and up on the list will act as 'replacement' speakers.
In case: 
- the speaker is a bad actor and generate bad blocks it will leave the network due to blacklisting.
- the speaker is shutdown
- the speaker is crashed

Speaker 2 and up can start a new SPORT challenge to determine a new speaker in case of problems.
Nodes will listen to speaker 2, but only when speaker 1 hasn't published a block and started a SPoRT challenge within the determined block creation time.

The SPoRT challenge has 2 additional rules:
* **A network can not speak 2 times in a row**
* **When a node is a speaker, it can not speak for the next 4 blocks**
