The Smilo BFT+ algorithm will be implemented in various phases. By implementing the algorithm in these phases, Smilo is more confident to deliver our software without any hesitation.

# Phase 1
In the first phase, Smilo’s platform will be an effective and secure proof-of-authority (PoA) protocol based on Ethereum’s Clique implementation. However, Smilo’s implementation will add important features, such as: Round, Fullnodes, Speaker, and Fullnode elections/ evictions. We should also give credit to the amazing implementation and concepts written on EIP-650, without it we would not be able to have such a solid and strong implementation from the start. Many thanks to the developers and contributors who worked on it and delivered the implementation licensed as part of the geth client.

Initially, during the first stage of the development of the Smilo BFT+ algorithm, there will only be two kinds of nodes: Full nodes (masternodes) and normal nodes. Full nodes are responsible for creating the blocks of the blockchain. The blocktime will be between one to ten seconds, with a single confirmation (no regular forks). At the beginning, Full nodes will be configured on a permissioned network. However, this permissioned network is temporary and will be lifted as soon as the protocol becomes more mature. The BFT+ consensus can tolerate at most F Byzantinum or Faulty nodes in a N Fullnodes. F = (N) / 3.

Within the algorithm, a new round start every time a block is committed by the (2F+E) Full nodes in the blockchain. Before each block creation, an election takes place to choose the Speaker. The Speaker is then responsible to create the block. The block will be validated, and it will only be approved if 66% of the Full nodes approve it.

During this first stage of development, only the Round Robin algorithm will be supported for the selection of the speaker. A Full node can vote to elect a new candidate or evict an elected Full node. The network requires 2F+E Full nodes agreeing to it. The voting process makes use of APIs exposed to Web3.js

# Phase 2
During the second stage of the implementation, Smilo will implement the Smilo network Protocol (SNP), Masternode blacklisting, and the Smilo Proof of Resources and Time (SPoRT) will be complete.       

The ultimate goal is to have a full decentralized and automated voting process that will facilitate the governance of the fullnode activities in a fair and distributed way.
          

