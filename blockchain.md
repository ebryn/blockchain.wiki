# Blockchain

## What is a blockchain, and how does it solve the [trouble with clocks](digital_currency)?

The goal of a blockchain is to create a consistent ordering of events across the network. The basic idea is simple: every ten minutes, a group of messages is gathered together, given a name ("block number XXXXX"), and linked to the previous block. Messages that occur in earlier blocks are agreed to be earlier than messages which occur in later blocks. Messages in the same block are simultaneous.

In order for a blockchain to enable a digital currency to function, block creation must be **consistent**: 
* new blocks cannot contain messages that are in conflict with messages in previous blocks. If "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #11 cannot include the transaction "Avery transferred bitcoin #113 to Choti." 
* new blocks cannot contain messages that conflict with messages within that same block. Again, if "Avery transferred bitcoin #113 to Bei" is included in block #10, then block #10 cannot also include the transaction "Avery transferred bitcoin #113 to Choti." 

In order for blockchain to enable a digital currency to be decentralized, block creation must not rely on a central authority. 

## Decentralized block creation, aka distributed consensus, aka proof-of-work

Bitcoin's consensus mechanism relies on the existence of a hash function H that:
* transforms a string of arbitrary length into a 256-bit string
* is easy to compute
* is impossible to predict (small changes in input create drastic changes in output).

With such a function, it is possible to create decentralized system of block creation, by allowing any user to propose a new block that:
* is backward-consistent and self-consistent (see above)
* satisfies an arbitrary and unlikely constraint: the value `H(previous block, proposed block, guessing number)` is less than D (where D is chosen to be small enough so that this outcome is highly unlikely to occur).

When a user finds a guessing number that makes their block valid, they announce the new block, along with the valid guessing number, to the network. How does this solve the problem?
* Because the function H changes drastically with small changes to its input, the hash value for the same proposed block will change dramatically when the guessing number is changed.
* Because D was chosen to be small enough, most guessing numbers will not produce valid blocks.
* Because H is impossible to predict and essentially random, users attempting to propose the next block must expend significant computing power trying different guessing numbers until a valid one is found.

## How does this generate agreement across the network?

Suppose for a moment that the network is in agreement up to block #10. How is block #11 generated? Various users across the network are announcing transactions. Any participant in the network is free to bundle up any valid (backward- and self-consistent) group of transactions and begin searching for guessing numbers that will validate their new block.