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

These types of transactions have practical use cases, such as: Anonymous donations, voting for political parties or presidents, sending personal tax reports etc. 


## Private Tx
Private transactions are anonymous transactions where both the sender and receiver are unknown. The privacy protocol used by Smilo Platform is the zk-SNARKS protocol. The protocol makes it possible for each entity to verify the other that they have a specific set of information without having to reveal the information itself. 

The transactions are publicly registered, but the information about the transaction is private and not publicly visible. 

# Messages
Contracts have the ability to send “messages” to other contracts. Messages are virtual objects that are never serialised and exist only in the Smilo execution environment. They can be conceived of as function calls.

# Smart Contracts
One of the best features which will be implemented into the Smilo platform are hybrid smart contracts. Hybrid smart contracts are smart contracts which can be configured to be public or private. 

Public smart contracts are visible through the blockchain explorer and hosted on full-node clients.

Private smart contracts are only visible by the author and are hosten on the same full-node clients. 

# Scalability
Where other blockchain platforms struggle with a large amount of transactions, is Smilo platform theoretically able to handle 8,000 transactions per second. This can only be reached with 16 second block times. 

This amount of transactions per second makes Smilo platform ready for the future, where we expect large amounts of transactions to occur. 

# Speed
Each 16 seconds, a new block will be automatically generated and processed by users who manage nodes through our full node client. The full node client will become available on this GitHub when it is ready.

# Safety
Safety is essential for Smilo platform to become a successful blockchain platform. Smilo platform uses a lattice-based cryptographic mechanism. At present, quantum computers are presumably unable to quickly solve the shortest vector problem and the closest vector problem, which are the foundation of the Smilo platform's cryptography. 