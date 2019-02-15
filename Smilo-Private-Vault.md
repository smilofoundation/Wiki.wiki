Smilo Private Vault (SPV) is a P2P software that stores and shares your private smart contract state across the network. 
It’s is a software program written in Golang that makes use of Ethereum P2P capabilities to find peers and transfer encrypted data. 
The responsibilities of the Smilo Private Vault are to encrypt and share private transactions via P2P, outside of the blockchain. The protocol will search the network and identify the Vault peer that matches with the peer that is supposed to receive the data at the time of creating the transaction. 
The smart contract state is never  saved in the blockchain, only a hash that is consequently used as a checksum so nodes can validate weather they have a received a valid state or not. A not valid state is automatically refused and the peer who sent the faulty data is blacklisted temporarily.
Public smart contracts cannot interact with Private smart contracts, as private smart contracts are only known to certain entities. However a private smart contract can make use of a public smart contracts information to change its own state. But will never be able to change the Public smart contract’s state.
The data that is sent via P2P to a node, is encrypted using TweetNACL "crypto library in a 100 tweets" in Golang. 

Ref: [link](http://nacl.cr.yp.to/secretbox.html)

Smilo Vault calculates a 32 byte shared key for the hashed key-exchange described for curve 25519 and uses this key plus a random nonce to encrypt and secure the smart contract state.

Ref: [link]( http://nacl.cr.yp.to/box.html)

TweetNACL was audited and the source code was found to be bug-free. 

Ref: [link](https://tweetnacl.js.org/audits/cure53.pdf) 
