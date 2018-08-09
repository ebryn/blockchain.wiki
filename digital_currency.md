# Digital currency

A [_currency_](https://en.wikipedia.org/wiki/Currency) is "money in any form when in actual use or circulation".

A _digital currency_ is a type of currency only available in digital form. 

Traditionally, currencies are issued by an organization or group of organizations: a nation-state (e.g. USD), a collective of nation-states (e.g. EUR), or a bank (see [here](https://en.wikipedia.org/wiki/Private_currency#Private_bank_notes) for a history). Such currencies are also known by their retronym: _centralized currencies_. The value of a centralized currency is typically assessed by the ability and willingness of the entity issuing the currency to protect its value. Protecting a currency's value can take many forms, including: developing stable markets, inflation rates (related to rate of currency creation and even counterfeit protections), protecting geopolitical interests of the issuing authority.

A currency that is issued without reliance on specific users with special privileges is called a _decentralized currency_. One example of a decentralized currency is gold. Typically, the phrase decentralized currency is used to refer to a digital currency that is also decentralized.

## The trouble with clocks

In daily life, we rightly imagine that events occur in a discernible order, and that later events are constrained by earlier events. If I spend a particular dollar bill at 9:00am at the grocery store, I can't spend it again just a few minutes later at the cafe.

Digital currencies, on the other hand, are transferred by passing messages in a digital network. In order for Avery to give a particular bitcoin to Bei, Avery announces to the network "Avery is giving bitcoin #113 to Bei." What is to stop Avery from making this announcement and also making the announcement "Avery is giving bitcoin #113 to Choti"? 

The natural answer is: nothing! Digital currencies are information, and information can be easily duplicated. In order for a digital currency to perform its function, users must have a [mechanism](consensus_mechanism) by which they can agree on who owns what. But why can't we just imitate physical currency? What's wrong with building a system where the owner of bitcoin #113 is whichever announcement happened first?

The problem is that in an information network, messages spread through the network from node to node. While one node may receive Avery's transfer to Bei first, another node could receive Avery's transfer to Choti first. In a network that has [topology](graph_topology), there is [no guarantee of a coherent ordering of events](https://amturing.acm.org/p558-lamport.pdf). In other words, different nodes in the network will receive messages in different order. Without a coherent, global ordering of transactions, digital currencies are unable to perform their function. 

In a CPU, this problem is solved by central authority: a single node generates a clock signal which all other nodes use as a reference for ordering events. **The innovation of bitcoin was the invention of a decentralized strategy for global agreement on the ordering of events in a peer-to-peer network: the [blockchain](blockchain).**