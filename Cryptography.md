# Merkle Tree
The Smilo platform uses Merkle Trees so transactions can be signed without having to access your private key. 

When you set up your Smilo wallet for the first time, a private key will be generated which will set up the corresponding Merkle Tree. 

The Merkle Tree consists of several branches and several layers , where each branch contains a private key. A certain combination of all this data in these branches will make it possible to it trace back to the corresponding public key or public address. The Merkle Tree itself will be private, so uninvited guests can't trace the Merkle Tree back to the private and/or public key. 


![Merkle Tree Example](https://github.com/Smilo-platform/Wiki/blob/master/images/Merkle%20Tree%20(1).jpeg?raw=true)


In the image above, you can see a simple visualization of the Merkle Tree. Each transaction executed by the user will be signed with a different combination within the Merkle Tree. Let's take the image above as an example:

This Merkle Tree has 4 different combinations: 012, 013, 045 and 046. The user's first transaction will use combination 012, the second one 013, the third 045 and the fourth 046. When bad actors try to steal your keys, having different kinds of combinations makes it harder for them to crack the code. 

Smilo platform will have 14 layer Merkle Trees and supports up to 18 layers. Which will result in large number of combinations. Smilo uses this technique for their wallets so they become quantum proof. 



# Lamport-Signature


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

![](https://github.com/Smilo-platform/Wiki/blob/master/images/zk-snarks.png?raw=true)