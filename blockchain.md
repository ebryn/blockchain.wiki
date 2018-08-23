# Blockchain (Bitcoin)

## What is a blockchain, and how does it solve the [trouble with clocks](digital_currency#the-trouble-with-clocks)?

The goal of a blockchain is to create a global ordering of events across the network. The basic idea is simple: every ten minutes, a group of messages is gathered together, given a name ("block number XXXXX"), and linked to the previous block. Messages that occur in earlier blocks are agreed to be earlier than messages which occur in later blocks. Messages in the same block are simultaneous. 

In order for a blockchain to enable a digital currency to function, block creation must be **consistent**: 
* (backward consistent) new blocks cannot contain messages that are in conflict with messages in previous blocks. If "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #11 cannot include the transaction "Avery transferred bitcoin #113 to Choti." 
* (self consistent) new blocks cannot contain messages that conflict with messages within that same block. Again, if "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #10 cannot also include the transaction "Avery transferred bitcoin #113 to Choti." 

In order for blockchain to enable a digital currency to be decentralized, block creation itself must be decentralized. 

### Decentralized block creation via proof-of-work

Bitcoin's consensus mechanism for block creation relies on the existence of a special function H that:
* transforms a string of arbitrary length into a (almost always) unique 256-bit string
* is easy to compute (computing the hash of something is simple)
* is impossible to predict; in other words, impossible to back-solve. For a given output of H, the best algorithm for finding what produced it is to guess-and-check. In particular, small variations in the input produce drastic changes in the output.

Let's call any function H with those properties our "hash function." The hash function will act as a gatekeeper for new blocks: in the bitcoin protocol a new block of (consistent) transactions is only acceptable by the network if a number N is found so that the hash value `H(current block, proposed new block, N)` has a very rare property. It doesn't matter what the property is, only that it is easily verifiable, and that its unlikelihood can be adjusted to compensate for increasing computer power. In the bitcoin protocol, the hash value `H(current block, proposed new block, N)` is required to begin with a certain number of 0's (this is the same as asking for the hash value to be small). 

Given our assumptions about H, the best strategy for creating a valid block is
```
while mining:
   PROPOSED BLOCK = list of consistent transactions
   N = 0
   while CURRENT BLOCK is the most recent valid block:
      if H(CURRENT BLOCK, proposed block, N) small enough:
         announce (proposed block, N) to network
      else:
         N = N+1
   update CURRENT BLOCK
```

### Incentives to mine (create new blocks)

Creating new blocks, or mining, is integral to the bitcoin network. It is also computationally difficult, and thus financially expensive. Miners are incentivized to do this work in two ways:
1. In addition to recording valid transactions, each new block also creates a pre-determined number of bitcoin. The owner of these bitcoin is determined by the miner. 
1. Fees: each transaction is expected to include a small bounty, essentially saying "whoever includes this transaction into a valid block gets X bitcoin." Currently, each such transaction fee is around $0.5 US, but can be adjusted, which enables prioritization of transactions by price.

One result of requiring new blocks to satisfy the hash-condition in order to be valid is that the right to create the next block of transactions is distributed randomly across the network according to the rule: the probability that a node X is "chosen" to create the next block is: `{computational power X has devoted to mining} / {computational power the entire network has devoted to mining}.`


### Node belief

In the bitcoin network, nodes following protocol will accept the longest valid chain of blocks as the true / global state of the network.


## How do these components achieve global network consensus?


