# Alternative ways of preventing conflicting Transactions

Blockchains solve the [trouble with conflicting transactions](currency#conflicting-transactions) but they have some challenges with scaling. This observation has spawned a global search to find newer protocols which have Bitcoin's properties but which are capable of higher transaction rates.

[Avalanche](https://ipfs.io/ipfs/QmUy4jh5mGNZvLkjies1RWM4YuvJh5o2FYopNPVYwrRVGV) is one of the results of this search. Like in Bitcoin, Avalanche nodes communicate amongst themselves and decide which transactions they consider valid. Avalanche is different than Bitcoin in some key ways:

- As explained below, Avalanche assumes a synchronous network, something which does not exist in the real world.

- Avalanche requires knowing the set of network participants, nodes cannot arbitrarily leave and join the network like they can in Bitcoin.

- It's not a full system, Avalanche only provides the consensus layer. There's discussion of how the algorithm would survive gradual changes to the set of network participants but no concrete proposal for how it would be done. On the currency side, the paper states:

  > Deploying a full cryptocurrency involves bootstrapping, minting, staking,
    unstaking, and inflation control. While we have solutions
    for these issues, their full discussion is beyond the scope
    of this paper. (page 13)

- Where Bitcoin provides a total ordering of all transactions (for every pair of transactions you can say which happened first), Snowflake only provides a partial ordering.

- If there are two transactions which attempt to spend the same coins Bitcoin generally accepts one of them. Avalanche might pick one of them but makes no guarantees; conflicting transactions might stay in limbo forever. They argue this is a feature: the risk of having funds stuck in limbo is carried only by those users who act against protocol by publishing conflicting transactions (trying to double spend).

### Gossip

Avalanche is inspired by the world of [gossip protocols](https://en.wikipedia.org/wiki/Gossip_protocol). Gossip protocols are an efficient (message complexity and latency scale sub-linearly with the network) way of propagating information through a network and generally work by having nodes share information by randomly connecting to other nodes. In large data centers, for example, it's a surprisingly difficult problem to reliably know which nodes are currently part of the network. [Gossip protocols](http://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf) have [solved this problem](https://www.serf.io/docs/internals/gossip.html) well.

Save [one attempt](https://arxiv.org/abs/1311.4805) in 2013 (surprisingly, this paper is not referenced by Avalanche) gossip protocols have not been used for consensus. This is in part because they're probabilistic whereas consensus protocols try to provide certainty. Bitcoin demonstrated that [probabilistic consensus](bitcoin#what-does-agreement-look-like) can be good enough to run a currency, and Avalanche continues that line of thought using gossip instead of proof of work.

If all other protocols eschew it, why does Avalanche use gossip? One of the key ideas behind Bitcoin is that being 99.99[...] sure you've all agreed is often good enough and much easier to provide than absolute certainty; Avalanche continues that line of thought.

### A sketch of how it works

Avalanche nodes try, for each transaction, to decide whether they should accept the transaction. To be a useful consensus algorithm, a peer should accept the transaction if and only if their peers will also accept the transaction (this property is sometimes called Agreement, sometimes Safety).

Bitcoin nodes achieve this by judging the blocks they see. They have a rule (the heaviest chain wins) for deciding which of two blocks to accept. Because every node follows the same rule nodes can be sure that once everyone has seen all the blocks they'll all accept the same blocks.

In Avalanche, every node polls their peers randomly. If most of the peers they poll have accepted a transaction, this means that most of the entire network has accepted the transaction, so the polling node decides they'll also accept. Safety is a bit hard to prove for this algorithm, but there turns out to be a threshold where, once enough nodes have decided to accept the transaction, it is inevitable that the rest of the nodes will.  Nodes can even detect that this has happened, and once they do the transaction has been confirmed.

### Byzantine Fault Tolerance

Bitcoin and Avalanche are part of a wider field called Byzantine Fault Tolerant (BFT) algorithms. Informally, they work even when some proportion of the nodes are malicious and doing everything they can to prevent the protocol from working. There's [a proof](https://people.eecs.berkeley.edu/~luca/cs174/byzantine.pdf) that providing BFT is impossible if more than 1/3 of the nodes are malicious, but there exist many protocols which can survive up to 1/3 byzantine nodes.

Avalanche improves upon them by being drastically easier to implement and also by requiring far fewer messages, Avalanche requires a number of messages which is linear with the size of the network, whereas traditional BFT algorithms are quadratic or worse. ([the introduction to this paper](https://dahliamalkhi.files.wordpress.com/2018/03/hot-stuff-arxiv2018.pdf) is a good starting point for learning more)

It's worth reiterating that while this is an incredible improvement, it's only possible because Bitcoin (which uses even fewer messages) and Avalanche have given something up, they don't deal with certain but with probabilistic guarantees. This is similar to how [bloom filters](https://en.wikipedia.org/wiki/Bloom_filter) or [hyperloglog counters](https://en.wikipedia.org/wiki/HyperLogLog) work. Hyperloglog counters require an incredible amount less storage than they "should" and they do it by giving up some accuracy.

### Synchrony

Avalanche, compared to Bitcoin, has another big difference, it was designed with a different model of the world in mind: **Avalanche assumes the network is synchronous: all messages are immediately delivered and attackers cannot interfere with those messages.**

In the real world, however, messages are occasionally dropped and attackers can exercise control over parts of the network. It's possible for the network to lose touch with itself and temporarily be in a state where there are multiple independent networks, this is called a network partition. This causes a problem with Avalanche. The assumption of a synchronous network is used to prove properties such as safety (no two parts of the network will consense upon different values) and liveness (the network will eventually reach consensus). In environments where partitions are possible, such as nearly every real-world network, those proofs are no longer valid.

In fact, this is easy to show informally. Say you take a network which is running Snowflake and [break it into pieces](https://en.wikipedia.org/wiki/Great_Firewall), then create two conflicting transactions and give one of them to each side of the network. If both sides of the network accept the transaction they were given then safety has been violated. If neither side of the network accepts the transaction then liveness has been violated. A potential resolution is for just one side of the network to accept the transaction but if you cut the network into two pieces of equal size this option is no longer available; both sides are running the same algorithm and for the proofs to stay valid they must always reach different results.
