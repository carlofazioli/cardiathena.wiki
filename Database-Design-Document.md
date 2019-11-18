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
DBMS: PostgresSql

## Database Schema
### Tables
* `States`: A gm_uuid (uuid) would assigned to each GameManger to link it to its state and action histories. The state_history, action_history, and agent_list(make this uuid also?) would be stored as an integer array. State_history is a multi-dimensional array which also contains a list of the current state and a list of the current score. Primary key: * `gm_uuid` : uuid
* `end_of_round`: A table that contains all of the end of round scores. Primary key: eor_number : bigserial, Foreign key: gm_uuid

## Functions
* `run()`: Run as a service, constantly check for connections. 
* `Insert()`: Generates uuid for each gm (GameManager) and inserts data into appropriate tables.

