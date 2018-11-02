# Challenges to scaling blockchains

The core datastructure in Bitcoin and Ethereum is an ever-growing sequence of blocks. A
bitcoin block appears every 10 minutes and each one is [around 1
MB](https://www.blockchain.com/en/charts/avg-block-size). The average transaction is
[around 360 bytes](https://tradeblock.com/bitcoin/historical/1h-f-tsize_per_avg-01101),
and if you add that all up the bitcoin network supports roughly 5 transactions per second.

Ethereum has slightly different parameters which all add up to 15 transactions per second.

Both of these numbers are quite small! They're often compared to VISA, which runs [150
million transactions per
day](https://usa.visa.com/run-your-business/small-business-tools/retail.html), or 1700 per
second. This problem alone makes the current versions of Bitcoin and Ethereum incapable of
replacing your credit card.

# What about making blocks bigger or more frequent?

There are a few ways you could improve transaction throughput by making some tweaks to the
parameters. Most of them run into the same problem, which is that blocks do not instantly
propogate through the network. Once a block has been mined it must be broadcast to the
rest of the network. Honest miners will always mine off of the longest chain they know,
but when a block has been mined it's still possible that an honest miner will discover
their own block before they hear of the first one.

When this happens the network is split. Within a few hours the network will have chosen
one of the two blocks but the network does not yet know which one it will accept. This
leads to a couple different problems:

- If a transaction is in one of the blocks but not the other, it is unclear whether that
  transaction will have been acepted by the network. The more splits which occur, the
  longer it takes for transactions to be processed.

- When splits resolve a block is orphaned. If both blocks were mined by honest miners
  (which is almost always the case) some of the work of an honest miner fails to be
  incorporated into the chain. This reduces the effective hash strength of the network,
  and makes it easier to perform a 51% attack.

- If a miner can quickly send their blocks to most of the network they'll win splits where
  the other miner isn't on a very good internet connection. If splits are common, this
  creates a strong incentive to collaborate with other miners and join centralized
  entities such as mining pools and overlay networks.

All of these problems become more pressing as blocks take longer to propogate through the
network. So, it's possible to increase the block size or to increase the rate at which
blocks are produced, but that's not a solution which will continue to work.

# Some more scaling challenges

- All blocks are stored on every node. This means that as the blockchain gets longer, it
  becomes more difficult to join the network. The Bitcoin chain (as of October 2018) is
  around 180GB, so you must download that much data before being able to use Bitcoin while
  trusting as few people as possible.

- All transactions must be sent to every miner, because you don't know which miner will
  mine the last block. This is not a large problem while the transaction rate stays at
  7 per second, but sending 1700 transactions per second to thousands of miners without
  incentivizing them to centralize is a significant challenge.

- When miners are told of a new block, they verify it before telling their peers of the
  new block. This verification time introduces a delay before the block is forwarded, and
  increases the amount of time blocks spend propogating through the network.
