The Smilo BFT+ will be implemented in phases.
In the first phase,  Smilo BFT+ aims to be a performant and safe to use proof-of-authority (PoA) protocol based on ETH Clique implementation but adding important and must have features such as Round, Fullnodes, Speaker and Fullnode elections / evictions.

By dividing our implementation in phases, we are more confident to deliver the software faster. 
Initially on its first phase of development of BFT+ there will be two kinds of nodes: Fullnode (masternode) and normal nodes. Fullnodes are the ones responsible for creating the blocks. Blocks will be created between 1 to 10 seconds and with single confirmation (no regular forks).
Fullnodes are going to be configured on a permissioned network. The permissioned network is temporary and will be lifted as soon as the protocol becomes more mature. 
          BFT+ consensus can tolerate at most F Byzantinum or Faulty nodes in a N Fullnodes. F = (N) / 3. 

In Smilo BFT+ a round starts every time a block is committed in the (2F+E) Fullnodes in the blockchain. Before each block creation, an election takes place to choose the Speaker. The Speaker is then responsible to create the block. The block will be validated and only approved if 66% of the Fullnodes approve it.
For the selection of the Speaker, initially on this phase only the Round robin algorithm will be supported.
A Fullnode can vote to elect a new Candidate or evict an elected Fullnode. The network requires 2F+E Fullnodes agreeing to it.
The votation process makes use of APIs exposed to Web3.js

The second phase of the implementation of the consensus will deal with: Smilo Network Protocol (SNP), Masternode blacklisting and Smilo Proof of Resources and Time (SPoRT).


          
          

