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

As participants update, share, and sign new state, they also keep track of how new the state is by attach an extra number, also called a *nonce*, to the state: the initial deposit has 0 nonce, the first update will have  nonce 1, and as participants sign these updates, they are acknowledging both that the state update and the 

