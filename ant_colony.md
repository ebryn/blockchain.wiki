# Ant colony as distributed system

In an ant colony, the state machines acting in concert are the ants, and the computational goals include:
* building a home
* creating and caring for fertilized eggs
* collecting food (or farming or herding livestock)
* ensuring the queen survives winter.

In an ant colony, no individual ants are responsible for orchestrating or performing these complex actions. The mechanisms that bring together the individual ants' behaviors and produce these organized efforts are called _consensus mechanisms_. Developing consensus mechanisms to achieve particular goals is a (very) active area of research in distributed computing. In what follows, we'll consider how an ant colony achieves its goal of ``finding and gathering food."




## Ants as nodes

In this (part of the) system, ants that leave the colony's home to hunt for food are the nodes. We will model the ants as a distributed system by considering:
1. what states individual ants can take
1. how they pass messages to other ants
1. how received messages interact with the ant's state change.

A food-hunter ant's state is described by:
* its position
* what it smells (note: this will almost always depend on its position)
* whether or not it has acquired food.


## Scent trails / local state

The ants change state by the following simple rules:
* If the ant has not yet acquired food, and it has not found food:
    - If there is a strong scent of food in a particular direction, there is a correspondingly strong likelihood the ant moves in that direction.
    - Otherwise, step at random.
* If the ant has not yet acquired food, and it finds food:
    - acquires food
    - activates its food scent trail production mechanism (in proportion to how much food it found).
* If the ant has acquired food, it returns home.

## Organized behavior / global state

Once an individual hunter has found a significant food source, an ant colony will reliably deploy a stream of hunters to bring the food back home. This indicates a change in global state (it is a good exercise to consider: what are the states that model the colony as a whole, and how have they changed?), in the sense that ants that were previously hunting without purpose are now mining a particular resource.

## From local to global state / consensus mechanisms