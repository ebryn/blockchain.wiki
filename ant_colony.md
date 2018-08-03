# Ant colony as distributed system

In an ant colony, the state machines acting in concert are the ants, and the computational goals include:
* building a home
* creating and caring for fertilized eggs
* collecting food (or farming or herding livestock)
* ensuring the queen survives winter.

In an ant colony, no individual ants are responsible for orchestrating or performing these complex actions. The mechanisms that bring together the individual ants' behaviors and produce these organized efforts are called _consensus mechanisms_. Developing consensus mechanisms to achieve particular goals is a (very) active area of research in distributed computing. In what follows, we'll consider how an ant colony achieves its goal of ``finding and gathering food."

## Ants / nodes

In this (part of the) system, ants that leave the colony's home to hunt for food are nodes. Their local state is described by:
* their position
* what scent they detect

The ants behavior can be described in a few cases:
* If there is a strong scent of food in a particular direction, there is a correspondingly strong likelihood the ant moves in that direction.
* If the ant finds food, it
 - takes some food
 - activates its food scent trail in proportion to how much food it found
 - heads back to the nest (creating a food scent trail from the food source to the nest)



## Scent trails / local state
A single ant processes only the information \emph{that it comes across}, even though its behavior often becomes part of large coordinated efforts that are best thought of as being performed by the whole ant colony. Consider the way a colony finds sources of food. When an ant who is looking for food finds it, it responds with three simple actions.

As other ants cross its scent trail, they will incorporate the scent trail's information. If they're not doing something else (dictated maybe by a stronger scent trail they may have crossed) they respond with FOLLOW. If there is more food at the end of the trail, they will also perform the grab-food-go response, thereby strengthening the scent trail. In a short time, there may be thousands of ants bringing food home from an abundant food source. On the other hand, when the food is gone, the ants will slowly GO HOME as the food scent trail becomes too weak to override that behavior.

The information a single ant carries at any point in time is called its \textbf{local state}, and the responses/actions it can take within the system are called \textbf{local actions}.

## Organized behavior / global state



## From local to global state / consensus mechanisms