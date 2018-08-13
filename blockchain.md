# Blockchain

## What is a blockchain, and how does it solve the [trouble with clocks](digital_currency)?

The goal of a blockchain is to create a consistent ordering of events across the network. The basic idea is simple: every ten minutes, a group of messages is gathered together, given a name ("block number XXXXX"), and linked to the previous block. Messages that occur in earlier blocks are agreed to be earlier than messages which occur in later blocks. Messages in the same block are simultaneous. 

In order for a blockchain to enable a digital currency to function, block creation must be **consistent**: 
* new blocks cannot contain messages that are in conflict with messages in previous blocks. If "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #11 cannot include the transaction "Avery transferred bitcoin #113 to Choti." 
* new blocks cannot contain messages that conflict with messages within that same block. Again, if "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #10 cannot also include the transaction "Avery transferred bitcoin #113 to Choti." 

In order for blockchain to enable a digital currency to be decentralized, block creation itself must be decentralized. 

## Decentralized block creation, aka distributed consensus, aka proof-of-work

Bitcoin's consensus mechanism for block creation relies on the existence of a special hash function H that:
* transforms a string of arbitrary length into a unique 256-bit string
* is easy to compute
* is impossible to predict (small changes in input create drastic changes in output).

With such a function, it is possible to create decentralized system of block creation. In the bitcoin protocol, any user can propose a new block. Nodes in the network only accept new blocks that:
* are backward-consistent and self-consistent (see above)
* satisfy the following arbitrary and very unlikely to occur constraint: the hash value of "(previous block, proposed block, guessing number)" must be very very small. 

In other words, if a node wants to create a new block, that node must collect a group of valid transactions, and begin searching for a guessing number that makes H(previous block, current block, guessing number) small enough. Because the previous block is fixed, and changes to the current block are limited, the fastest strategy for finding a valid block is to:
1. collect a group of valid transactions
1. compute the hash value H(previous, current, N)
1. if the hash value is small, announce the triple (previous, current, guessing number) valid block
1. otherwise, set N = N+1 and return to step 2.

When a user finds a guessing number that makes their block valid, they announce the new block, along with the valid guessing number, to the network. How does this solve the problem?
* Because the function H changes drastically with small changes to its input, the hash value for the same proposed block will change dramatically when the guessing number is changed.
* Because D was chosen to be small enough, most guessing numbers will not produce valid blocks.
* Because H is impossible to predict and essentially random, users attempting to propose the next block must expend significant computing power trying different guessing numbers until a valid one is found.

## How does this generate agreement across the network?
