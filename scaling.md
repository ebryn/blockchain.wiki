
# Challenges to scaling blockchains

0. Bitcoin can handle something like 7tps, Ethereum maxes out at 15.

1. If blocks do not propagate quickly enough they risk becoming orphaned
2. When a block is orphaned it does not contribute to the security of the network, so the
   effective hash strength of the network is reduced, and it becomes easier to attack.
3. When there are many forks it's less likely that the current longest chain will
   eventually be the winning chain, so you must wait longer before accepting transactions.

4. Larger blocks are more likely to be orphaned
5. Increasing the block rate also increases the chance of orphans (the ratio of time spent
   propagating a new block is concomitantly increased)
6. (4) and (5) mean the obvious ways of increasing throughput have their limits.

7. Even before larger blocks cause dangerous orphan rates, they start to give increasingly
   unfair advantage to well-connected miners. That it takes so long to propagate blocks
   incentivizes large mining pools to directly connect to one another, this gives them an
   advantage over miners not part of those large mining pool, and decreases
   decentralization.

8. All blocks are stored on every node. This makes bootstrapping increasingly difficult,
   you must download the entire chain.

9. Nodes validate blocks before forwarding them, which slows down block propagation.
