# Ethereum

## Social contracts

Large-scale human cooperation networks are often embedded in / supported by "soft technologies" like:
- legal frameworks / governments
- value systems
- belief / ideology
- identity. 

These frameworks provide rules by which individuals can expect to be treated by the network and its components; each particular configuration of rules provides an environment in which cooperative networks form and interact. Call any such configuration a *social contract*. As an example: providing goods and services in exchange for money on a particular date and time is an example of such an interaction. In the state of Texas, if the agreement by the parties is accompanied by a handshake, both parties can expect their agreement to be enforced by the Texas court system. In this case, Texas law (and its willingness / ability to enforce its laws) provides a framework for the two parties to cooperate. 

The Ethereum network is a digital environment for managing human cooperation through blockchain ([proof of work](bitcoin#decentralized-block-creation-via-proof-of-work)) enforcement of algorithmically-specified contracts.

## What does that mean?

The Ethereum network generalizes Bitcoin by introducing a new kind of user: the contract. In the Ethereum network, a contract account has *contract code*, which is an algorithm that determines what this account should do when it is messaged. The contract may:
- perform computations
- message another account
- send Ether along with its message
- send data along with its message
- make changes to its (private, persistent) storage. 

Some examples of contract accounts that might be useful:
- decentralized [escrow account](https://en.wikipedia.org/wiki/Escrow)
- executor of any contract whose conditions can be determined by the blockchain (At present, conditionals that depend on the state of the physical world seem out of reach. For example, a group of people living in a neighborhood with poor road maintenance might want to issue a contract that pays out X dollars in Ether for every pothole fixed within a certain area. How would the blockchain know whether there is a pothole in a given place, and whether it was actually fixed?)
- contracts that manage and generate their own tokens; these "sub-tokens" of Ether would have their own rules (enforced by Ethereum's rules!) and a value relative to Ether.


In the Bitcoin network, every account is controlled externally. In particular, transactions between accounts are generated **outside** the Bitcoin network, and then processed by the network. Recall that Bitcoin miners bundle transactions, verify that they are valid (that the accounts in question have the money they want to spend), and then search for a small hash value for their bundle.


In Ethereum, a message between external accounts is processed similarly. A message to a contract account (either from an externally owned account, or from another contract account!) must be processed on-chain by mining like any other blockchain transaction; in particular, the contract code that must be executed as a response to the message is also processed on-chain by mining. 

Miners, then, are required to do more than bundle up transactions, verify a finite list of inequalities, and find an appropriately small hash for their bundle. They must bundle up transactions, and perform the computations triggered by these transactions, and perform the computations triggered by those, etc... It is quite possible that the list of things to do never ends, as in the case of two contracts [calling each other back and forth](https://www.pcmag.com/article2/0,2817,2384102,00.asp).

## Gas

The problem presented by Turing complete contracts on the blockchain is even worse than stated: determining whether a particular program (or collection of programs interacting) has finite runtime is known to be [undecidable by any algorithm](https://en.wikipedia.org/wiki/Halting_problem). Unaddressed, this problem leaves the Ethereum network susceptible to attack. 

In order to prevent these infinite loops, Ethereum uses a fundamental unit of computation, called *gas*. Each transaction submitted to the network must also specify its:
- ``STARTGAS``, a number representing the maximum number of computational steps the transaction may use
- ``GASPRICE``, a number representing the fee (in ETH) the transactor will pay per unit of gas used.

If a transaction runs out of gas before it can be completed, all changes made by that transaction are reverted to their original state, with the exception of gas fees which are still paid to the miner (provided the miner's block is actually incorporated into the blockchain). 

When a new block is announced to the network, users verify that the block is valid (just as they did for Bitcoin), but the verification is slightly more involved (see [here](https://github.com/ethereum/wiki/wiki/White-Paper#ethereum-state-transition-function)):
1. Check the transaction is well-formed
1. Verify that the sender can afford to pay STARTGAS x GASPRICE
1. Initialize gas, subtract gas to cover the cost of the *data* in the message (before performing computation)
1. Transfer transaction value from sender's account to receiving account. If the receiving account does not exist, create it. If the receiving account is a contract, run the contract's code to completion or until the execution runs out of gas.
1. If the value transfer failed, revert all state changes except the payment of fees, and add the fees to the miner's account.
1. Otherwise, refund the fees for all remaining gas to the sender, and send the fees paid for gas consumed to the miner.

Some observations:
- each node in the Ethereum network executes the code for any contracts called by transactions in the new block when verifying the validity of new blocks.
- global state in the Ethereum network is *probabilistic* as in the [Bitcoin network](bitcoin#what-does-agreement-look-like); in this case the state in question is more complicated than a ledger.