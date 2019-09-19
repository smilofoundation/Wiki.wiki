# Hybrid
Smilo is aiming to become a full-featured hybrid blockchain platform, where hybrid means that certain features on the platform will be available in both **public** and **private** form. 

Smilo platform will contain the following hybrid features:
* Hybrid smart contracts
* Hybrid decentralised applications
* Hybrid transactions

For a more detailed description of these hybrid features: See the feature specific pages and/or paragraphs.

# Transactions
Smilo platform will give you the possibility to send different types of transactions. These transactions are not limited to sending and receiving cryptocurrency: You will also be able to send and receive specific information or data on the Smilo platform. Some examples of transactions may be:
* Medical records
* Personal identification
* Submitted vote
* Charity donations 

 Smilo platform provides three different types of transactions: Normal, Swift and Private transactions.

## Normal Tx
Normal transactions are quite similar to your every day blockchain transaction, where public address A sends cryptocurrency to public address B. These transactions are publicly registered on the blockchain and tracable within our blockchain explorer. 

All the relevant information in a normal transaction is transparant, such as: The sender's public address, the receiver's public address, the amount of cryptocurrency transferred, transaction hash, block number etc.

## Swift Tx
Swift transactions are a combination of both normal and private transactions, where public address A sends cryptocurrency to an unknown entity or where an unknown entity sends cryptocurrency to public address B. Swift transactions can roughly be compared to you withdrawing FIAT paper money from your bank account and spending it somewhere. 

For example: You withdraw one US Dollar paper bill from your local ATM and spend it somewhere. After some time, a person receives the exact same one US Dollar paper bill you originally spend. But nobody knows what has happened to this paper bill in the meantime. Until this same one US Dollar paper bill is retreived by the publisher itself (the central bank or the Federal Reserve in this example), the bill will be circulating somewhere within the financial system. 

The example may technically be incorrect, but the idea is that one side of the transaction (the sender or receiver, not both) is anonymous/private. The transactions are registered in the blockchain, but not all information will be publicly available. 

A swift transaction allows a user to convert a specified number of non-anonymous tokens (from some address) into the same number of tokens belonging to a specified Smilo address. The swift transaction itself consists of a cryptographic commitment to a new coin, which specifies the coin's value, owner address, and (unique) serial number. The commitment is based on the SHA-256 hash function, and hides both the coin's value and owner address.

For a swift transaction, the commitment contained therein is constructed so that anyone can verify that the committed token has the claimed value.

These types of transactions have practical use cases, such as: Anonymous donations, voting for political parties or presidents, sending personal tax reports etc. 


## Private Tx
Private transactions are anonymous transactions where both the sender and receiver are unknown. The privacy protocol used by Smilo Platform is the zk-SNARKS protocol. The protocol makes it possible for each entity to verify the other that they have a specific set of information without having to reveal the information itself. 

A private transaction allows a user to make a private transaction, by consuming some number of coins (owned by this user) in order to produce new coins. Roughly, a private transaction, for (up to) two input coins and (up to) two output coins, involves proving, in zero knowledge, that:
* the user owns the two input coins;
* each one of the input coins appears in some previous swift transaction or as the output coin of some previous private transaction; and
* the total value of the input coins equals the total value of the output coins.
The private transaction consumes the input coins by revealing their serial numbers, but does not reveal any other information such as the values of the input or output coins, or the addresses of their owners. Optionally, the private transaction can also output some (non-anonymous) tokens. This last feature can be used to transfer tokens back into (non-anonymous) tokens or to pay transaction fees.

For a private transaction, anyone can verify that the zero-knowledge proof contained therein is valid (and that a few other simple invariants hold). For efficiency, however, Smilo does not use "any" zero-knowledge proof, but leverages zero-knowledge Succinct Non-interactive Arguments of Knowledge (zk-SNARK) systems, which are zero-knowledge proofs that are particularly short and easy to verify. Specifically, Smilo uses zk-SNARKs constructed by [SCIPR Lab](http://www.scipr-lab.org/), which are described in BCTV14; such proofs are less than 300 bytes long and can be verified in only a few milliseconds.

# Messages
Contracts have the ability to send “messages” to other contracts. Messages are virtual objects that are never serialised and exist only in the Smilo execution environment. They can be conceived of as function calls.

In other words, these messages are not like your typical WhatsApp conversation. These messages are included in transactions on the blockchain and contain variables and/or data, which will trigger a certain action or execution within a smart contract. 

# Smart Contracts
One of the best features which will be implemented into the Smilo platform are hybrid smart contracts. Hybrid smart contracts are smart contracts which can be configured to be public or private. 

Public smart contracts are visible through the blockchain explorer and hosted on full-node clients.
Private smart contracts are only visible by the author and are hosted on private or trusted full-node clients.

# Scalability
Where other blockchain platforms struggle with a large amount of transactions, is Smilo platform theoretically able to handle more then 5,000 transactions per second. This can only be reached with 16 second block times.
Our consensus protocol exist of the [Smilo BFT](https://github.com/smilofoundation/Wiki/wiki/Smilo-BFT) and a [network of networks](https://github.com/smilofoundation/Wiki/wiki/Network#network-of-networks), which allows us to easily implement sharding on our blockchain.

This amount of transactions per second makes Smilo platform ready for the future, where we expect large amounts of transactions to occur. 

# Speed
Each 16 seconds, a new block will be automatically generated and processed by users who manage nodes through our full node client. The full node client will become available on GitHub when it is ready.

# Safety
Safety is essential for Smilo platform to become a successful blockchain platform. Smilo platform uses Lamport signatures combined with a Merkle signature scheme.

> The Post Quantum Cryptography Study Group has recommended the use of Merkle signature scheme (XMSS) for long term security protection against quantum computers [Post-Quantum Cryptography for Long-Term Security](https://pqcrypto.eu.org/docs/initial-recommendations.pdf)

Smilo platform uses the zk-SNARK protocol for the verification of its private transactions. More information regarding the zk-SNARK protocol within the Smilo platform can be found [here](https://github.com/smilofoundation/Wiki/wiki/Cryptography).
