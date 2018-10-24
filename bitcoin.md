# Bitcoin

Like a physical currency, Bitcoin aims to create a database that 
* generates bitcoin over time
* records who owns which bitcoin.

Each node in the network stores its own version of the entire transaction history of every bitcoin. In the bitcoin network, at almost every moment in time, almost every node is in agreement about the history of every bitcoin transaction. This is a great achievement, and it comes with a price: the agreed history today may not be the agreed history tomorrow.

## The blockchain

In the Bitcoin network, the blockchain refers to a technique for creating a global ordering of transactions across the network. The basic idea is every ten minutes a group of messages (transactions) is gathered together, given a name ("block number N"), and linked to the previous block (block number N-1). Transactions that occur in earlier blocks are agreed to be earlier than messages which occur in later blocks. Messages in the same block are simultaneous. 

### How does a blockchain solve the [trouble with clocks](currency#the-trouble-with-clocks)?

In order for a blockchain to enable a digital currency to function, block creation must be **consistent**: 
* (backward consistent) new blocks cannot contain messages that are in conflict with messages in previous blocks. If "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #11 cannot include the transaction "Avery transferred bitcoin #113 to Choti." 
* (self consistent) new blocks cannot contain messages that conflict with messages within that same block. Again, if "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #10 cannot also include the transaction "Avery transferred bitcoin #113 to Choti." 

In order for blockchain to enable a digital currency to be decentralized, block creation itself must be decentralized. Creating new blocks is known as "mining."

### Decentralized block creation via proof-of-work

Bitcoin's consensus mechanism for block creation relies on the existence of a special function H that:
* transforms a string of arbitrary length into a (almost always) unique 256-bit string
* is easy to compute (computing the hash of something is simple)
* is impossible to predict; in other words, impossible to back-solve. For a given output of H, the best algorithm for finding what produced it is to guess-and-check. In particular, small variations in the input produce drastic changes in the output.

Let's call any function H with those properties our "hash function." The hash function will act as a gatekeeper for new blocks: in the bitcoin protocol a new block of (consistent) transactions is only acceptable by the network if a number N is found so that the hash value `H(current block, proposed new block, N)` has a very rare property. It doesn't matter what the property is, only that it is easily verifiable, and that its unlikelihood can be adjusted to compensate for increasing computer power.

In the bitcoin protocol, the hash value `H(current block, proposed new block, N)` is required to begin with a certain number of 0 bits. To see why this works, think of the hash function as assigning a random number to every possible input. The hash function will yield an output where the first bit is 0 for about half of all the possible inputs. So, to come up with a block with one leading 0 bit we'll need to try two different values of N, on average. The hash function will return a bit string with two leading 0 bits for about a quarter of all inputs, so if we're trying to build a block which has a hash with two leading 0 bits we can expect to need to try four different Ns before we find one which works. You can see how this gets hard very quickly! As of October 2018 the bitcoin network is trying 55x10^18 values of N every second but only finds a block every 10 minutes.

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
1. In addition to recording valid transactions, each new block also creates some new bitcoin. The owner of these bitcoin is determined by the miner. 
1. Fees: each transaction is expected to include a small bounty, essentially saying "whoever includes this transaction into a valid block gets X bitcoin." Currently, each such transaction fee is around $0.5 US, but can be adjusted, which enables prioritization of transactions by price.

One result of requiring new blocks to satisfy the hash-condition in order to be valid is that the right to create the next block of transactions is distributed randomly across the network. The distribution follows the rule: the probability that a node X is "chosen" to create the next block is `{computational power X has devoted to mining} / {computational power the entire network has devoted to mining}.`



## What does agreement look like?

Proof-of-work allows block creation to be decentralized, but in doing so the network has relinquished **determinism**. Consider the following scenario.

Avery announces "Avery transfers Bitcoin #113 to Bei" and "Avery transfers Bitcoin #113 to Choti" to the bitcoin network. Valid blocks must be consistent, so in general we expect that only one of these transactions will be incorporated into the blockchain. 

That is what typically happens. Some miners will incorporate "Avery transfers Bitcoin #113 to Choti" in their proposed blocks, while others will incorporate "Avery transfers Bitcoin #113 to Bei." Because of how unlikely it is to discover valid blocks, once a valid block is discovered it usually has time to spread throughout the network before any other blocks can be discovered. If that block includes "Avery transfers Bitcoin #113 to Bei," then as soon as it is announced and accepted by the network, miners will no longer attempt to incorporate the transaction "Avery transfers Bitcoin #113 to Choti" in any future blocks. 

It can happen that two valid blocks are discovered close enough in time that each spreads to some portion of the network. In this case, the blockchain has become **forked**: the network is in disagreement about which transactions comprise the current block. This kind of disagreement puts the value of Bitcoin #113 in jeopardy: Choti can spend Bitcoin #113 on the part of network that adopted the block with her as the recipient, while Bei can spend that coin on the part of the network that adopted the the block with him as the recipient. A currency cannot survive constant subdivision of the nodes that will accept it as legal tender.

Part of bitcoin's consensus mechanism includes directions for how nodes should decide between competing valid blocks.


### Node belief

In the bitcoin network, nodes following protocol will accept the longest valid chain of blocks as the global state of the network.

How does this help in the case of the network forking over ownership of Bitcoin #113? In that case, each blockchain is the same length (they have both added one new block to their shared history). The extreme unlikelihood of finding a valid block helps again: it makes it very likely that one of these blockchains---either the Bei chain or the Choti chain---will find a valid next-block first. If the Bei chain finds one first, many of the nodes currently holding the Choti-block **will discard the Choti block in order to adopt the Bei-chain** because it is longer. 

Nodes engaged in mining bring their computational power along with them, and as a result, it becomes more likely that the Bei-chain will outpace the Choti-chain. Eventually, as the Bei-chain continues to outpace the Choti-chain, the remainder of the nodes holding the Choti block switch over to the Bei-chain, including Choti herself!

### Finality

What does this mean about permanence of transactions? In the example above, both Choti and Bei saw their transactions from Avery incorporated into the blockchain, and yet after another block or two were created, Choti's transaction (in fact the whole Choti-fork) was abandoned by the network. 

This is an important feature of **global state** in the bitcoin network: just like the [ant colony](ant_colony), there is no internal-to-the-system mechanism that indicates when local state (an announced transaction, a few ants finding food) becomes global state (a transaction recognized by the network, the ant colony acting at large to retrieve the food).

There is always a (super super tiny) possibility that someone could mine on the Choti-chain and have a series of incredibly lucky hash-accidents that make the Choti-chain longer than the Bei-chain, even if the Bei-chain is several blocks ahead. In reality though, this possibility is so tiny (and gets smaller every time a new block is added to the Bei-chain) and the cost of mining so expensive that the expected value for this behavior is very negative. Conventional wisdom is that transactions roughly 5 blocks old are considered permanent, or _final_. 


**Food for thought:**
* What stops someone from mining blocks in advance?
* What stops someone from taking a newly mined block, replacing the miner's address with their own address, and claiming the block as their own?
* How many kinds of "global state" can you imagine in the bitcoin network? When do they agree?
