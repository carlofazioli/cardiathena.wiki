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



## Outline of Database for SQL:

![database](https://user-images.githubusercontent.com/57042811/67725341-68428780-f9b8-11e9-9223-11b591a35315.PNG)

-Still kinda messy (was worse before...)

-Need to figure out what goes in "..."