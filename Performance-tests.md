# Introduction
Smilo platform understands the significance of the Smilo platform capacity and bandwidth tests and we are going to conduct it in most credible way. The process will be divided in three stages which will be performed step by step.

 1. Internal load testing
 2. External load testing
 3. Stress-test

### Internal load testing
Internal load testing is conducted to determine how quickly the network operates under a certain load. Aimed to check and confirm system attributes such as scalability, reliability and resource consumption, it will be carried out exclusively using the resources of the Smilo team. Outside parties will not participate at this stage.

### External load testing
External load testing will be carried out with the help of community members. Everybody will be allowed to participate and run a node. We are planning to engage bounty-hunters and Smilo advisors to take part as well.

### Stress testing
Stress-test software testing type which is aimed to evaluate reliability and stability of the system in conditions of exceeding the limits of normal operation. We will test how consensus protocol, transport protocol and database are working under critical conditions.

In this article we will share information about process and environment of internal load test . We also will determine points which will be included in test report to facilitate correct understanding of future results. Сommunity can follow testing process in real time mode. According to our calculations testing process will take approximately 8 hours.

# General information
Load capacity test of Smilo platform will be conducted strictly according to the requirements stated in this document.
 
We have several aims to be determined during testing process:
* Peak network capacity which will be measured in transactions per second;
* Peak network bandwidth;
* Pattern of platform capacity with network load increase

# Testing process:
Network is loaded with the help of an internal transaction generator which is a programming code added to network clients. Transaction goes directly from client to network and then in a pool of pending transactions waiting for verification which is processed on the current SPEAKER;

There will be 5 clients in network which will generate transactions;
Network load will continue until its full inoperative failure or until the moment of when peak system load will be achieved in transactions adding and processing.

# Testing stages
 1.  Each of 5 clients generates transactions and send them to the network
 2.  Transactions are collected by the nodes in the pending transactionpool
 3.  Nodes distribute transactions on pending transactionpool
 4.  SPEAKER generate a valid block and sign it
 5.  Block is distributed and new SPEAKER is selected
 6.  After this process is finished new round of receiving, validation and verification of transactions begins.

# Testing environment
During the testing process we will use the following equipment:

To be determined

# Test results
