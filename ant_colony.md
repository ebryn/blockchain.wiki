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
* If the ant has not yet acquired food:
- If there is a strong scent of food in a particular direction, there is a correspondingly strong likelihood the ant moves in that direction.
- Otherwise, step at random.
* If the ant has not yet acquired food, and it finds food, it:
 - acquires food
 - activates its food scent trail production mechanism (in proportion to how much food it found).
* If the ant has acquired food, it returns to the nest.




As other ants cross its scent trail, they will incorporate the scent trail's information. If they're not doing something else (dictated maybe by a stronger scent trail they may have crossed) they respond with FOLLOW. If there is more food at the end of the trail, they will also perform the grab-food-go response, thereby strengthening the scent trail. In a short time, there may be thousands of ants bringing food home from an abundant food source. On the other hand, when the food is gone, the ants will slowly GO HOME as the food scent trail becomes too weak to override that behavior.

The information a single ant carries at any point in time is called its \textbf{local state}, and the responses/actions it can take within the system are called \textbf{local actions}.

## Organized behavior / global state



## From local to global state / consensus mechanisms