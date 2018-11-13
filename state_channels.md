# State channels

## A game between two players

Suppose Zuri and Yomna want to play a game of poker for money, and they don't trust one another. One blockchain solution is for the two of them to put money into an Ethereum smart-contract whose code implements a poker game between them. Each move that the players (and the contract!) make would take time to be recorded in the blockchain, and more time still for that block to become probabilistically final; approximately 1 hour to be put on-chain and have five more blocks follow it, assuming that each move makes it into the next block on-chain. That takes `(1 hour) x (number of moves in the game) + (time it takes to play the game)`

Another option is for Zuri and Yomna to set up a smarter contract: this second contract knows the rules of poker and holds onto the initial state of the game (how much money each player puts in, for example), but it does not implement the game. Instead, Zuri and Yomna will play amongst themselves (off-chain); each time one of them makes a move in the game, *both players* cryptographically sign the *new state* of the game to signify they agree that it has happened. At any point in time, the contract accepts an update to its state deposit in the form of *new state* signed by both parties: Zuri and Yomna can pass state-updates back and forth, always assured that if the one of them tries to break the rules, the other can refuse to sign the new (disputed) state, and return to the blockchain contract with the most recent valid state. This means that in the situation where both participants play correctly, the game will take `(2 hours) + (time it takes to play the game).` 

## The general picture

State channels implement the description above by initializing a smart contract that:
- is initialized with the signatures of the participants in the channel
- is initialized with a pair `(STATE DEPOSIT, nonce)` where the state deposit is of the appropriate type (e.g. the state of a poker game, the state of a loan between two parties, etc) and the nonce is a number indicating when the state occurred
- is initialized with contract code that instructs it to replace `(CURRENT STATE DEPOSIT, nonce)` when it receives `(POTENTIAL NEW STATE, new state's nonce)` if:
    - `(POTENTIAL NEW STATE, new state's nonce)` is signed by (an appropriate collection of) the participants
    - `new state's nonce > nonce`
- is initialized with contract code that instructs it to behave in certain ways in response to its state deposit. In the example of Zuri and Yomna's poker game, if the contract receives a state update that indicates that Yomna has won some of Zuri's money, the contract may reflect that change by issuing a payout to Yomna.

As participants update, share, and sign new state, they also keep track of how new the state is by incrementing the state's nonce: the initial deposit has 0 nonce, the first update will have nonce 1, and as participants sign these updates, they are acknowledging both that the state update and the nonce update are valid.

## Safety, liveness, and the timeout period

While the nonce can safeguard against the contract accepting state updates that occurred before its current update, what stops a malicious user from submitting state that is newer than the state deposit, but older than the most recent state in the channel? 

The answer is nothing. In order to prevent a user from using **stale state**, State Channel contracts also include a *time out* period between accepting new state and acting on that new state. This means that if newer, but still old, state is accepted by the contract, other users will have time to submit their newer state before any consequences are implemented on-chain.

The time-out mechanism provides **safety**, but it does so by assuming **liveness**: participants must constantly monitor updates to the blockchain contract, and in particular, they must maintain fairly regular internet access. While liveness can never be guaranteed, marketplace solutions already exist: third-parties who act as "on-chain state monitors" for a fee. 

## Griefing

What if Yomna, realizing she is going to lose the poker game, just stops playing? Can she hold Zuri's money hostage? This behavior is called *unavailability griefing*, and state channel contracts must manage this possibility, as well as its identical twin: that Yomna actually lost her internet connection.

Many strategies exist for mitigating griefing, but one simple one is to have the state channel contract contain protocol for what happens if state is unavailable for too long. This mitigates the risk of griefing, but the possibility still exists: the time-out period for declaring someone unavailable, and the time-out period for exiting the state channel can be a risk to the user.

## Scaling

Since state channels move interaction off-chain, the only blockchain fees (in time and gas) that are incurred are in the initialization of the channel and in its on-chain resolutions. Once the channel exists, and until the participants want to act on-chain (e.g. withdraw your poker winnings to pay rent), operating on it is as quick as passing messages.
