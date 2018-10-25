## Currency

A [_currency_](https://en.wikipedia.org/wiki/Currency) is "money in any form when in actual use or circulation". Another way to think about currency is as a unit of measure: much in the way an inch is an arbitrary and useful measure of length, a dollar is an arbitrary and useful measure of value. 

In most of recent human history currencies have been physical tokens issued by an organization or group of organizations: a nation-state (e.g. USD), a collective of nation-states (e.g. EUR), or a bank (see [here](https://en.wikipedia.org/wiki/Private_currency#Private_bank_notes) for some history). Such currencies are also known by their retronym: _centralized currencies_. 

The value of any currency is defined by the value people are willing to trade it for. This willingness to trade value for a token representing value depends on the belief that the token can be exchanged again for something (else) of value. Centralized currencies are often protected (manipulated) by their issuing authority. The United States government deploys many strategies to enhance the value of the US dollar, including: 
* counterfeit prosecution
* creating and enforcing stable markets for the dollar (domestically and internationally, diplomatically and structurally and with military force)
* managing inflation and [monetary crises](https://en.wikipedia.org/wiki/Quantitative_easing)


## Digital currency 

A _digital currency_ is a currency (only?) available in digital format. Until the invention of Bitcoin, most currencies satisfying this definition were digital representations of a physical, centralized currency. Examples include e-Banking, digital wallets such as Google Pay, Apple Pay, and Venmo, and the [central bank digital currency system](https://en.wikipedia.org/wiki/Central_Bank_Digital_Currency).


A currency that is issued without relying on a fixed-set users with special privileges is called a _decentralized currency_. One example of a decentralized currency is gold, because it is a fiat currency issued by culture rather than government.  In this wiki, the phrase decentralized currency is used to refer to a digital currency that is also decentralized.


## Specs for digital currency

There is only one specification for any currency: people believe it has value. In order to be used as a physical currency would be, there are some basic principles that should be implemented:

- tokens must be verifiable 
- token ownership must be verifiable
- tokens ownership must change once the token is used (If I give you a token I can't then give the same token to
  someone else; this is called the Double-Spend Problem)

## Cryptography and ownership

[Public key encryption](https://en.wikipedia.org/wiki/Public-key_cryptography) enables verifiable digital signatures. Users have two keys, a public key and a private key. A digital signature can be attached to some data (such as a transaction), and is proof that the creator of the signature had possession of the private key (or access to non-public advances in cryptography). In a transaction, bitcoin are sent [to public keys](https://en.bitcoin.it/wiki/Transaction#Pay-to-PubkeyHash), and may only be spent with a signature which matches the public key they were sent to. In this way, Bitcoin coins are "owned" by whoever knows the private key which can spend them.

## The trouble with clocks

In daily life, we rightly imagine that events occur in a discernible order, and that later events are constrained by earlier events. If I spend a particular dollar bill at 9:00am at the grocery store, I can't spend it again just a few minutes later at the cafe.

Digital currencies, on the other hand, are transferred by passing messages in a digital network. In order for Avery to give a particular bitcoin to Bei, Avery announces to the network "Avery is giving bitcoin #113 to Bei." What is to stop Avery from making this announcement and also making the announcement "Avery is giving bitcoin #113 to Choti"? 

The answer is: nothing! Digital currencies are information, and information can be easily duplicated. In order for a digital currency to perform its function, users must have a [mechanism](consensus_mechanism) by which they can agree on who owns what. 

In an information network, messages spread through the network from node to node. While one node may receive Avery's transfer to Bei first, another node could receive Avery's transfer to Choti first. In a network that has [topology](graph_topology), there is [no guarantee of a coherent ordering of events](https://amturing.acm.org/p558-lamport.pdf). In other words, various nodes in the network will receive messages in varying order. Without a coherent (globally agreed-on) ordering of transactions, digital currencies are unable to perform their function. 

In a CPU, this problem is solved by central authority: a single node generates a clock signal which all other nodes use as a reference for ordering events. **The innovation of [bitcoin](bitcoin) was the invention of a decentralized strategy for global agreement on the ordering of events in a peer-to-peer network: the blockchain.**

**Food for thought:** 
* How is an inch defined? How does it change in response to what people believe? Is the same true for a currency?
* In what way does currency behave like a distributed system? What is the global state actually computing?
* The currency specifications listed above are designed to ensure that a currency with value does not lose its value (to counterfeiting). Does a currency need to have specifications that produce value in the first place? What value does a cryptocurrency like Bitcoin provide? 
