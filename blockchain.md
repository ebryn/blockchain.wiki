# Blockchain

## What is a blockchain, and how does it solve the [trouble with clocks](digital_currency#the-trouble-with-clocks)?

The goal of a blockchain is to create a consistent ordering of events across the network. The basic idea is simple: every ten minutes, a group of messages is gathered together, given a name ("block number XXXXX"), and linked to the previous block. Messages that occur in earlier blocks are agreed to be earlier than messages which occur in later blocks. Messages in the same block are simultaneous. 

In order for a blockchain to enable a digital currency to function, block creation must be **consistent**: 
* (backward consistent) new blocks cannot contain messages that are in conflict with messages in previous blocks. If "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #11 cannot include the transaction "Avery transferred bitcoin #113 to Choti." 
* (self consistent) new blocks cannot contain messages that conflict with messages within that same block. Again, if "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #10 cannot also include the transaction "Avery transferred bitcoin #113 to Choti." 

In order for blockchain to enable a digital currency to be decentralized, block creation itself must be decentralized. 

## Decentralized block creation, aka distributed consensus, aka proof-of-work

Bitcoin's consensus mechanism for block creation relies on the existence of a special function H that:
* transforms a string of arbitrary length into a (almost always) unique 256-bit string
* is easy to compute
* is impossible to predict (small changes in input create drastic changes in output).

Let's call any function H with those properties our "hash function." The hash function enables the decentralization of block creation by being used to create an additional computational constraint that a block must satisfy in order to be valid: the value 
`H(current block, proposed block, guessing number)` 
must be very very small.

In the bitcoin protocol, any user can propose a new block. In order to do so, a  node following protocol will collect a group of valid transactions, and begin searching for a guessing number that makes `H(current block, proposed block, guessing number)` small enough. Because the current block is fixed, and changes to the proposed block are limited, the fastest strategy for finding a valid block is to:
1. collect a group of valid transactions
1. compute the hash value H(current, proposed, 0)
1. if the hash value is small, announce the triple (current block, proposed block, guessing number) as a valid block
1. otherwise, increment the guessing number by one and repeat.

<--! If a valid block is announced before this node finds a guessing number to make their own proposed block valid, they should update their current block to the recently announced block, collect a group of valid transactions possibly the same group as before if none of them were included / conflict with the current block, and begin trying guessing numbers. -->


### A node's beliefs

TBD (Blocks are communicated across the network in the same way messages are: that means that a given node may receive information )

## How does this protocol generate agreement on blocks across the network?

### Timing

The more difficult block creation is, the less likely it is that any one node will stumble across a guessing number that makes their new block valid. This means that it is even more unlikely that two nodes will be able to find valid blocks at the same time. If the space between discovery of valid blocks is big enough, then we can expect (in the sense of probability theory) that each new block will have enough time to spread across the network before a possibly incompatible competing block will be validated. 

### Stable history



### Timing, again


