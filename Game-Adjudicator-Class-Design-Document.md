# Purpose

The Game Adjudicator is basically an input-output function which takes a current [state](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#state), together with player [actions](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#actions), and produces a subsequent state.

# State

It can be useful to break the game state into functional components.  Several components jump out:
* [Card Deck](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#card-deck): which cards are where
* [Game Logic](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#game-logic): whose turn is it, what card led the trick, etc
* [Score](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#score): updated at the end of a round

## Card Deck

We can record the state of all cards in the game using the following encoding.  

1. Let us settle a commonly-used ordering convention: grouping the cards by rank order `2-A` and alphabetical suit order `CDHS`.  

2. Let's also consider the possible 'locations' within a game that a given heart can be, and give an integer encoding to each location:
    * In a player hand - encoded by `1-4`
    * In a player's won tricks - encoded by `11-14`
    * Played in the table in the current trick - encoded by `21-24`

3. By placing these location encodings into a `52-`vector, we can encode the complete location state of the deck of cards.  For example, the vector `[ 13, 2, 1, 24, ...]` would denote that:
    * The `2C` is in Player 3's won tricks
    * The `3C` is in Player 2's hand
    * The `4C` is in Player 1's hand
    * The `5C` is in the current trick, and was played by Player 4
    * etc...

4. When showing this state to an [agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document), the hands of other players needs to be masked out.  We can accomplish this by adding another location encoding:
    * Hidden information - encoded by `0`
Thus, to extend the example above, when the state vector `[ 13, 2, 1, 24, ...]` is shown to Player 1, the data regarding the `3C` (which is in Player 2's hand) will be 'masked out' to `0`: `[ 13, 0, 1, 24, ...]`

---

Note that it is possible to reduce the number of game logic state variables by leveraging structure in the deck state vector.  
* Player hands are encoded into the deck state
* Legal cards can be inferred from the (masked) deck state: by looking at the first trick card played, an [agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) can determine the leading suit
* The trick is encoded into the deck state
* The trick number is implied by the number of cards in players' won tricks (locations `11-14`)

## Game Logic

Player Keys - an array of the player strings

[Agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) Type - a dictionary holding the [agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) object for each player. Initialized in the beginning and then never changed throughout the game

Current Player - a string variable that keeps track of which player is going to play their card to move to the next state

Trick Winner - a variable that stores the player currently set to take the trick. When all players have played, the trick winner takes that trick and starts the next trick

Round Number - an int variable that stores the current round number. Updates when all thirteen tricks have been played

Pass Type - an int variable to keep track of which pass is used for the round. Increments with each round and resets to zero when it reaches four

## Score

Score - a dictionary holding each players’ score.  

# Actions

Using the masked deck state vector output by the game adjudicator, an [Agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) is tasked with choosing a card from their hand to play.  This card is indicated easily by the card's index (`0-51`) in the deck state vector.  

During pass rounds, the cards to be passed are indicated by a list of 3 indices.  So, the cards passed are not data members on the game adjudicator class.  