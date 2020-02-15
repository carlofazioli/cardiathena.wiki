The gameplay database should hold records of game states and player actions.  Additionally, the records should hold information on game outcomes; e.g. the final scores.  

* As detailed in the [card deck](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#card-deck) section, the location of each card at any point in time can be encoded by a 52-vector.
* Scoring information:
    * A 4-vector of current scores
    * A 4-vector of end-of-round scores
    * A 4-vector of end-of-game scores  
* There may be some game logic information required, but we need to think this through:
    * The led-suit for a trick can be inferred from cards already in the trick
    * Whether hearts have been broken can be inferred from cards already won in previous tricks
    * Basically, is there any game logic that cannot be inferred from the state of the card deck?
* There may be some history-tracking data required; for example, a [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) shared by all states from a given game
* We may with to track the players that participated in a given game
    * This would probably imply the existence of a database of players?  How would we structure this?

## Database
DBMS: MySQL

## Database Schema
### Tables
* `history`: A table that contains game state data. This includes a uuid to link state data to a game. The state of the game, the agent action, and scoring information. 



## Functions
* `run()`: Run as a service, constantly check for connections. 
* `Insert()`: Generates uuid for each gm (GameManager) and inserts data into appropriate tables.

