A _distributed system_ is a collection of [finite state machines](finite_state_machine) acting in concert by message-passing to achieve a computational goal.

Examples that fit this description include: 
* networks of computers 
* [physical currency](economy)
* the CPU in a single computer
* human brain
* [ant colony](ant_colony)

The diversity of difficulty represented by this definition is worth noting: computer networking, economics, CPU design, neuroscience, and sociobiology are the study of particular kinds of distributed systems. 

The definition of distributed systems is also inherently **compositional**: a finite collection of interacting state machines is itself a state machine, which in turn implies that a finite collection of interacting distributed systems is itself a distributed system.

An example: an ant is a distributed system in which ant-organs pass messages to one another in various forms (electrical signals between nerves and muscles, chemical signals between organs and brain, etc). An ant colony is a distributed system in which ants pass messages to one another in the form of chemicals called scent trails. The fact that distributed systems are compositional means that an ant colony is also a distributed system in which ant-organs pass messages to one another using electrical signals, chemical signals, and scent trails. 

This implies that the many phenomenona will have multiple ways to be expressed as a distributed system. In studying networks of computers connecting over the internet, we might consider a block of locally networked computers as a single node. When studying that same local network itself, it is more appropriate to consider each computer as a node, passing messages across the local connections. Finally, we might consider a single modern computer itself as a distributed system in which computations are performed in parallel in a virtual workspace, or on the CPU itself. The choice comes down to: what do we consider the irreducible components of the system? 

### [Blockchain](blockchain) technologies seek to use a distributed system of networked computers to create a  distributed system of [digital currencies](digital_currency) with adjustable incentive structures.