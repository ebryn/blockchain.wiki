# Blockchain (Bitcoin)

## What is a blockchain, and how does it solve the [trouble with clocks](digital_currency#the-trouble-with-clocks)?

The goal of a blockchain is to create a global ordering of events across the network. The basic idea is simple: every ten minutes, a group of messages is gathered together, given a name ("block number XXXXX"), and linked to the previous block. Messages that occur in earlier blocks are agreed to be earlier than messages which occur in later blocks. Messages in the same block are simultaneous. 

In order for a blockchain to enable a digital currency to function, block creation must be **consistent**: 
* (backward consistent) new blocks cannot contain messages that are in conflict with messages in previous blocks. If "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #11 cannot include the transaction "Avery transferred bitcoin #113 to Choti." 
* (self consistent) new blocks cannot contain messages that conflict with messages within that same block. Again, if "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #10 cannot also include the transaction "Avery transferred bitcoin #113 to Choti." 

In order for blockchain to enable a digital currency to be decentralized, block creation itself must be decentralized. Creating new blocks is known as "mining."

### Decentralized block creation via proof-of-work

Bitcoin's consensus mechanism for block creation relies on the existence of a special function H that:
* transforms a string of arbitrary length into a (almost always) unique 256-bit string
* is easy to compute (computing the hash of something is simple)
* is impossible to predict; in other words, impossible to back-solve. For a given output of H, the best algorithm for finding what produced it is to guess-and-check. In particular, small variations in the input produce drastic changes in the output.

Let's call any function H with those properties our "hash function." The hash function will act as a gatekeeper for new blocks: in the bitcoin protocol a new block of (consistent) transactions is only acceptable by the network if a number N is found so that the hash value `H(current block, proposed new block, N)` has a very rare property. It doesn't matter what the property is, only that it is easily verifiable, and that its unlikelihood can be adjusted to compensate for increasing computer power. In the bitcoin protocol, the hash value `H(current block, proposed new block, N)` is required to begin with a certain number of 0's (this is the same as asking for the hash value to be small). 

Given our assumptions about H, the best strategy for creating a valid block is
```
while MINING:
   PROPOSED BLOCK = list of consistent transactions
   N = 0
   while CURRENT BLOCK is the most recent valid block:
      if H(CURRENT BLOCK, PROPOSED BLOCK, N) small enough:
         announce (CURRENT BLOCK, PROPOSED BLOCK, N) to network
      else:
         N = N+1
   update CURRENT BLOCK
```

### Incentives to mine (create new blocks)

Mining is integral to the bitcoin network. It is also computationally difficult, and thus financially expensive. Miners are incentivized to do this work in two ways:
1. In addition to recording valid transactions, each new block also creates a pre-determined number of bitcoin. The owner of these bitcoin is determined by the miner. 
1. Fees: each transaction is expected to include a small bounty, essentially saying "whoever includes this transaction into a valid block gets X bitcoin." Currently, each such transaction fee is around $0.5 US, but can be adjusted, which enables prioritization of transactions by price.

One result of requiring new blocks to satisfy the hash-condition in order to be valid is that the right to create the next block of transactions is distributed randomly across the network. The distribution follows the rule: the probability that a node X is "chosen" to create the next block is `{computational power X has devoted to mining} / {computational power the entire network has devoted to mining}.`



## How do these components work together to create agreement among nodes?

Proof-of-work allows block creation to be decentralized, but in doing so the network has relinquished **determinism** . Suppose again that Avery announces both "Avery transfers Bitcoin #113 to Bei" and "Avery transfers Bitcoin #113 to Choti" to the network. Valid blocks must be consistent, so in general we expect that only one of these transactions will be incorporated into the blockchain. 

That is what typically happens. Some miners will incorporate "Avery transfers Bitcoin #113 to Choti" in their proposed blocks, while others will incorporate "Avery transfers Bitcoin #113 to Bei." Because of how unlikely it is to discover valid blocks, once a valid block is discovered it usually has time to spread throughout the network before any other blocks can be discovered. If that block includes "Avery transfers Bitcoin #113 to Bei," then as soon as it is announced and accepted by the network, miners will no longer attempt to incorporate the transaction "Avery transfers Bitcoin #113 to Choti" in any future blocks. 

Sometimes, two blocks can be discovered close enough in time that they each spread to some parts of the network. In this case, the blockchain has become **forked**: the network is in disagreement about which transactions comprise the current block. In this case, the value of Bitcoin #113 is in jeopardy: Choti can spend that coin on the part of network that adopted the block with her as the recipient, while Bei can spend that coin on the part of the network that adopted the the block with him as the recipient. A currency cannot survive constant subdivision of the nodes that will accept it as legal tender.

Part of bitcoin's consensus mechanism includes protocol on how nodes should decide which blockchain is correct.


### Node belief

In the bitcoin network, nodes following protocol will accept the longest valid chain of blocks as the global state of the network.

How does this help in the case of the network forking over ownership of Bitcoin #113? In that case, each blockchain is the same length. The extreme unlikelihood of finding a valid block helps again: it makes it very likely that one of these blockchains---either the Bei chain or the Choti chain---will find a valid next-block first. If the Bei chain finds one first, many of the nodes currently holding the Choti-block **will discard the Choti block in order to adopt the Bei-chain** because it is longer. While it's certainly possible that an unlikely series of block discoveries will occur that add blocks to the Choti-block, what's more likely is that the vast majority of mining nodes will switch to the longer chain, and begin mining a new block there, improving the strength of the Bei-chain's mining pool. This in turn makes it even more likely that the newest block will appear on the Bei-chain, eventually bringing over the remainder of the nodes from the Choti block, even Choti herself.

### Finality

What does this mean about permanence of transactions? In the example above, both Choti and Bei saw their transactions from Avery incorporated into the blockchain, and yet after another few block creations, Choti's transaction (in fact the whole Choti-block) disappeared from the network. 

This is an important feature of **global state** in the bitcoin network: mathematically, there is always a (super super tiny) possibility that Choti could mine on the Choti-chain and have a series of incredibly lucky accidents that makes the Choti-chain a longer blockchain than the Bei-chain. In reality though, this possibility is so tiny, and the cost of mining so expensive, that the expected value for this behavior is negative. Conventional wisdom is that transactions roughly 5 blocks old are considered permanent, or final. (There are estimates for the probability that a block with K blocks after it will be replaced in the blockchain.)