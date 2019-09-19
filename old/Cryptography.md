# Merkle Tree
The Smilo platform uses Merkle Trees so transactions can be signed without having to access your private key. 

When you set up your Smilo wallet for the first time, a private key will be generated which will set up the corresponding Merkle Tree. 

The Merkle Tree consists of several branches and several layers , where each branch contains a private key. The combination of all this data in these branches will make it possible to trace back to the corresponding public key or public address. The Merkle Tree itself will be private, so uninvited guests can't trace the Merkle Tree back to the private and/or public key. 


![Merkle Tree Example](https://github.com/smilofoundation/Wiki/blob/master/images/Merkle%20Tree%20(1).jpeg?raw=true)


In the image above, you can see a simple visualization of the Merkle Tree. Each transaction executed by the user will be signed with a different combination within the Merkle Tree. Let's take the image above as an example:

This Merkle Tree has 4 different combinations: 012, 013, 045 and 046. The user's first transaction will use combination 012, the second one 013, the third 045 and the fourth 046. When bad actors try to steal your keys, having different kinds of combinations makes it harder for them to crack the code. 

Smilo platform will have 14 layer Merkle Trees and supports by default up to 18 layers. Which will result in a large number of combinations. Smilo uses this technique for their wallets to make sure they are quantum proof. 



# Lamport Signature
The Smilo Platform uses Lamport Signatures to sign transactions. Using a Lamport Signature a user can proof the transaction was send by him/her without being altered in any way.

We will first explain how a Lamport Signature is constructed using a simple example. Next we will take a look at how Lamport Signatures are used in the Smilo Platform.

Imagine you have a message you want to send to your friend. You cannot give the message in person because your friend lives far away. You decide to send a letter to your friend containing the message. This creates a problem however: someone could open the letter while underway to your friend and change its contents. Effectively using this method your friend will never be 100% certain the message was actually written, unaltered, by you!

Using a Lamport Signature we can give your friend this guarantee. For this to work though you and your friend must communicate a set of numbers. These numbers can then be used to verify the signature.

You only plan on sending very simple yes/no messages to your friend. Therefore you pick only two numbers: x1 and x2. These are your private numbers which for the time being you will keep private. Next you generate a second pair of numbers based on the private numbers. We call these x1' and x2'. To calculate these numbers you use a hashing function. Effectively with a hashing function it is impossible to go back from x1' to x1. x1' and x2' will be your public numbers. You give these to your friend so he can use these at a later time (this of course assumes you are in a position to share these public numbers in person at some point in the past).

Let's say we want to send a simple 'yes' message to our friend.

Based on if the message is a 'no' or 'yes' we send either the private number x1 or x2 along with our message. So in this case because we want to send 'yes' we also send the value of x2 to our friend. x2 in this case is your signature.

Next your friend receives the 'yes' message and the value of x2 as signature. He can now get started on verifying the signature. First of your friend determines that a value of 'yes' would mean you should have send the second private number. Next he must determine if the value send is in fact the second private number. To determine this he also uses the hashing function previously described. If, after hashing, the value of x2 is the same as the second public number (x2') your friend can be certain the message was send by you in it's unaltered form.

If someone intercepted the message along the way and changed its content from 'yes' to 'no' the value of x2 would no longer be valid. It would also be practically impossible to 'forge' a value for the first private number which is valid.

After using the value x1 and x2 to create a signature these values may never be used again! A Lamport Signature can only be used to create one-time-signatures only. 

The above process is in essence how the Smilo Platform uses Lamport Signatures. However because transactions are not simply 'yes' or 'no' messages the process is a little bit more advanced.

Because a Lamport private key should only be used once we need a way to easily generate many private keys while still attaching them to a single public key (otherwise your wallet address would change after each transaction). To easily generate many private keys we use a Merkle Signature Scheme. This is closely linked to the Merkle Tree described in the previous chapter.

Next when signing a transaction we first hash the entire transaction using SHA256. Next we take the first 100 bits of this hash. We will use these 100 bits to build the Lamport Signature. Because we use 100 bits we should have generated 200 private keys (because each bit can be either 0 or 1 and we have 100 of these bits). We follow the same process as described above (e.g. if the bit is 0 we take the first value of a private key pair, otherwise the second). 

We concatenate all these private keys together in one large string. We also include the hash of each private key not included. This is our signature. A valid signature for the bits 1011 could look something like this:
`HASHED_PRIVATE_KEY_1:PRIVATE_KEY_2::PRIVATE_KEY_3:HASHED_PRIVATE_KEY_4::HASHED_PRIVATE_KEY_5:PRIVATE_KEY_6::HASHED_PRIVATE_KEY_7:PRIVATE_KEY_8`.

However, we are not done yet. Now we must prove the 100 private keys and 100 public keys are derived from the Merkle Tree we used to generate the private keys. To do this we'll also add an authentication path to the signature.

The authentication path allows someone who wants to verify the signature to recreate a small part of the sender's Merkle Tree. The goal is to reconstruct a single path in the Merkle Tree from bottom (leaf) to top (root). At the root of the Merkle Tree we will find the address of the sender. Effectively if the reconstructed path's root element matches the sender address we can be certain the signature was created by the actual sender.

Let's say we have a Merkle Tree with 4 leaf nodes. This means we have a tree with three layers. The leaf nodes are numbered (from left to right) 1 to 4. The next layer (which contains 2 nodes) is numbered 1 to 2. The final layer (which only contains the root node) is simply numbered 1. In this scenario we used the private keys part of the leaf node 1 to create the initial signature. Because we included half the private key in its original form and the other half in a hashed form we can recreate the hashed value of leaf node 1. To reconstruct the value of its parent however we would also need the value of leaf node 2. Because of this we include this value as part of the authentication path. Right now a user can reconstruct the value of the center node 1 (because he can calculate the hashed value of leaf node 1 and has been given the hashed value of leaf node 2). Again we want to calculate the value of the node one layer up (in this case the root node). To do this we would also need the value of the center node 2. So this is the second value we include in the authentication path. At this point someone who wants to verify the signature has all the information he needs to reconstruct a path from a leaf node to the root node.

When the authentication path is appended to the signature it might look like this:
`HASHED_PRIVATE_KEY:PRIVATE_KEY::PRIVATE_KEY:HASHED_PRIVATE_KEY::HASHED_PRIVATE_KEY:PRIVATE_KEY::HASHED_PRIVATE_KEY:PRIVATE_KEY,AUTH_VALUE_1:AUTH_VALUE_2`

# ZK-snarks
zk-SNARKs is introduced by Zcash in the zcash protocol as a zero-knowledge cryptography.
The acronym zk-SNARK stands for “Zero-Knowledge Succinct Non-Interactive Argument of Knowledge,” and refers to a proof construction where one can prove possession of certain information, 
e.g. a secret key, without revealing that information, and without any interaction between the prover and verifier.

“Zero-knowledge” proofs allow one party (the prover) to prove to another (the verifier) that a statement is true, without revealing any information beyond the validity of the statement itself. For example, given the hash of a random number, the prover could convince the verifier that there indeed exists a number with this hash value, without revealing what it is.

“Succinct” zero-knowledge proofs can be verified within a few milliseconds, with a proof length of only a few hundred bytes even for statements about programs that are very large. In the first zero-knowledge protocols, the prover and verifier had to communicate back and forth for multiple rounds, but in “non-interactive” constructions, the proof consists of a single message sent from prover to verifier. Currently, the only known way to produce zero-knowledge proofs that are non-interactive and short enough to publish to a block chain is to have an initial setup phase that generates a common reference string shared between prover and verifier. We refer to this common reference string as the public parameters of the system.

In order to have zero-knowledge privacy, the function determining the validity of a transaction according to the network’s consensus rules must return the answer of whether the transaction is valid or not, without revealing any of the information it performed the calculations on. This is done by encoding some of the network's consensus rules in zk-SNARKs. At a high level, zk-SNARKs work by first turning what you want to prove into an equivalent form about knowing a solution to some algebraic equations. In the following section, we give a brief overview of how the rules for determining a valid transaction get transformed into equations that can then be evaluated on a candidate solution without revealing any sensitive information to the parties verifying the equations.



**Computation → Arithmetic Circuit → R1CS → QAP → zk-SNARK**

The first step in turning our transaction validity function into a mathematical representation is to break down the logical steps into the smallest possible operations, creating an “arithmetic circuit”. Similar to a boolean circuit where a program is compiled down to discrete, single steps like AND, OR, NOT, when a program is converted to an arithmetic circuit, it’s broken down into single steps consisting of the basic arithmetic operations of addition, subtraction, multiplication, and division (although in our particular case, we will avoid using division).

Here is an example of what an arithmetic circuit looks like for computing the expression (a+b)*(b*c) :

![](https://github.com/smilofoundation/Wiki/blob/master/images/zk-snarks.png?raw=true)
