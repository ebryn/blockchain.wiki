# Ant colony as distributed system

In an ant colony, the state machines acting in concert are the ants, and the computational goals include:
* building a home
* creating and caring for fertilized eggs
* collecting food (or farming or herding livestock)
* ensuring the queen survives winter.

In an ant colony, no individual ants are responsible for orchestrating or performing these complex actions. The mechanisms that bring together the individual ants' behaviors and produce these organized efforts are called _consensus mechanisms_. Developing consensus mechanisms to achieve particular goals is a (very) active area of research in distributed computing. In what follows, we'll consider how an ant colony achieves its goal of ``finding and gathering food."




## Ants as nodes with finite state

In this (part of the) system, ants that leave the colony's home to hunt for food are the nodes. We will model the ants as a distributed system by considering:
1. what states individual ants can take
1. how they pass messages to other ants
1. how received messages interact with the ant's state change.


A food-hunter ant's state is described by:
* its position in space
* what it smells (note: this will almost always depend on its position)
* whether or not it has acquired food.

The state of any particular node is often referred to as _local state_.

## Scent trails / messages

The ants communicate with one another by depositing scent-trails. In this example, an ant can
* leave a FOOD scent-trail in varying strengths.

## Ant behavior / good users

A healthy ant changes state by the following simple rules:

* If it has not acquired food:
    - If there is a strong scent of food in a given direction, there is a correspondingly strong likelihood the ant moves in that direction.
    - Otherwise, explore at random.
* If it has not acquired food, and it finds food:
    - it acquires food
    - it activates its FOOD scent trail production mechanism (in proportion to how much food it found).
* If it has acquired food, it returns home.


There are circumstances in which ants do not behave this way; in some cases these faulty nodes jeopardize the goals of the colony. This is often the case in distributed systems, and analyzing these concerns is what people mean when they talk about ``security."


How does this behavior aggregate to form concentrated highways of ants (new global state) toward rich food sources? 

## From local to global state / consensus mechanisms


A sketch: as ants wander away from home, there is some small but significant chance that one of their number will stumble on a new food source (e.g. carcass, discarded candy). When this happens, the ant heads home with its prize, leaving behind a FOOD scent trail from the food source to the hive. As the ant gets closer to the hive, the trail it leaves behind is more likely to be encountered by fellow hunters. In the absence of stronger signals, these ants will follow this FOOD trail to its source, acquire food, _and return home along the same trail, strengthening its scent_. The richer the new food source in comparison to others, the more likely it is that more ants will follow this trail, thereby reinforcing it. As the food source becomes depleted, returning ants will reinforce the trail less and less, until it fades away entirely and the organized effort is dispersed. 

(Similar scent-based models explain how ants organize care for eggs, construction of the colony's home, and preparation for winter.)

Which part of this process is the mechanism that causes these emergent aggregate behaviors?