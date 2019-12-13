# Purpose

The Game Adjudicator is basically an input-output function which takes a current [state](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#state), together with player [actions](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#actions), and produces a subsequent state.

# Data Types

## Hearts State

The hearts game state indicates the location of each card through card_deck, useful information contained in game logic, and the current score at a single instance of the game.

* [`card_deck : Card Deck`](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#hearts-state): A data structure of the state of every card in the deck.

* [`Game Logic`](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#hearts-state): contains useful information such as the current player's turn, trick number, pass type, and points.

* [`score : int`](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#hearts-state): updated at the end of a round.

## Hearts Game Logic

* `current_player : int` identifies the player that used the current state to create an action.

* `trick_number : int` counts how many tricks have been played in a round - zero means players pass card.

* `trick_winner : int` a variable that stores the player currently set to take the trick. When all players have played, the trick winner takes that trick and starts the next trick.

* `pass_type : int` keeps track of how players will be passing their cards in the beginning of the round.

* `points : list<int>` keeps track of how many points each player has accumulated during a round.


## Hearts Actions

Using the masked deck state vector output by the game adjudicator, an [Agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) is tasked with choosing a card from their hand to play.  This card is indicated easily by the card's index (`0-51`) in the deck state vector.  


During pass rounds, the cards to be passed are indicated by a list of 3 indices.  So, the cards passed are not data members on the game adjudicator class.  

# Hearts Adjudicator Class

## Hearts Adjudicator Variables

Local Variables that the adjudicator will use for its class.

* `agent_types : list<String>` is a list of agent types i.e. random agent, card counter agent, etc. The adjudicator will make a list of the agents from this list and give it to the game manager to populate its [agent_list](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Manager-Design-Document#hearts-game-manager-variables).

* `lead_suit:???` tracks of what is the leading suit to enforce the rules of playing cards.

* `pass_actions : list<Action>` keeps track of all the players' decisions for passing their cards. Will be used to update the state once all four players have decided on which cards to pass.

## Hearts Adjudicator Functions

Functions that the adjudicator will need to enforce the rules of the games. 

* `start_game() : list<Agent>` starts by creating the list of agents by randomly choosing from available agent classes. It then deals cards to the four players. It should return the list of agents so the Game Manager can use them to step the game.

* `step_game(action: Action): state` - receives an action from the agent who decided on their action for their turn. If the players are choosing cards to pass, the state should not update until all four players have made their choice at which point those four actions will be used to update state. All players will have chosen their card to pass when the fourth agent has chosen their cards to pass and then step_game will update the state based on all the decisions by passing the cards based on the pass type. If a player plays a card and is not the last player in that trick, the state will update so that the played card is currently in play. When the last player of the trick plays their card, the state should update all the cards currently in play to go to the trick winner and the trick winner should be set to play next. When all thirteen tricks are played, the score should be updated, the deck reshuffled, and the pass_type should be set up to be the next pass type.

* `get_state() : State` returns the state variable.

* `is_finished() : Boolean` returns true if one of the player scores has reached one hundred or greater.

* `agent_turn() : int, state` - determines the player whose turn it is by using the information from the state. This function masks the current state so the player can receive a form they are allowed to see. If all four players have passed their cards, the player that owns the two of clubs is found (done by using the number found in index 0 of the deck list) and they received a masked state that only allows them to play the two of clubs. Returns the number of the player that should play and the masked state they should receive.

![](https://github.com/c-to-the-fazzy/cardiathena/blob/master/documentation/img/Masking_tech.jpg)



***



**First Trick** — Player leading the very first trick. The adjudicator will seek out the Player with the 2C. This can be done by seeing who is the player that holds the value of the first indices of the Card Deck vector. The adjudicator should update **Current Player** and have that Player play their card right away. The recognize suite should change as clubs. Update **Trick Number.**

**Following Trick** — Not for the very first trick of a round. The adjudicator will seek out the Player who took the last trick. This can be done by examining the **Trick Winner** . The adjudicator should update **Current Player** and have that Player play their card right away. The recognized suite should change to the suite of the card played by the player leading this trick (**Current Player**). Update **Trick Number.**

**Send Legal Cards**— A function that will alter the Card deck state so as to mask any cards a player should not see and to set illegal cards to -1 so the player knows not to choose from them. Playable cards will be set to 1. If the player has no cards that belong to the Recognized suite then that player can break suit. It will pass this modified list to the player so that the player can access it while making an action.



1. If a 2 of clubs is played state. Then no hearts card can be played and no queen of spades cannot be played.  In rare cases when the player only has hearts or queen spades then that player can play that card.
2. Following Suit — Players can only play cards that belong to the recognized suit.
3. Not following Suit — If a player cannot follow suit, they can place down any card they like (unless it is the very first trick, Queen of Spades and Hearts cannot be played).






**Received Card** – Function that will request a player's input and then received the input. This will call Set the board based on the players move. 

**Set the board** — Changes the state according to what card is received from the players.

**Declare Leader** — Once all four players have played their cards, find the player with the card with the highest value following the starting suite and assign all the played cards under that player and make them the leader for the next trick. 

Basic idea: Find the leader, change states of his winning cards, assign them as the current player, and then move to the next trick. 



1. A string value of the current Leader. As soon as a card is played it will decide if the card played is less than or greater than the current player. If the card played is greater than the current Leader then that player is now assigned as the current Leader. The Current Leader at the end of the last card played is declared as the Leader.  The Card deck state is changed according to the encoding to the winning player.
2. Scans the Card State vector and find the winner. Changes state as well. 

**Record Game Deck State**  — A thought is that the Game Manger will assign a server connection and Unique Game ID.  This will allow the Adjudicator to write the data in batches of rounds. SQL or database function that will write the game states. This function will require a unique game ID and record the history of the game. TBD (Need a separate design doc?)

**push to database**: Adjudicator will send the list to the database class for interpretation before writing.  

NOTE: 
Need to expand this section


# **Initial State of a Round**

The Card deck state will be initialized as zeros.




**Card passing**: The player/agent must choose 3 cards. The Adjudicator will take those cards and swap them with the appropriate exchange move. 1-4 values will be swapped.

For CW, CCW, and straight passes, the adjudicator will handle the cards passed between the agents. Players will send the cards to pass to the adjudicator and the adjudicator will pass the cards to the correct player.



1. Clockwise (CW): player1 -> player2 -> player 3 -> player4 -> player1
2. Counter-Clockwise(CCW): player1 -> player4 -> player3 -> player2 -> player1
3. Straight: player1 <-> player 3 and player2 <-> player4
4. Keep: no passing



# **After dealing**



1. **First trick** — Player who has the 2 of Clubs leads the first trick
    1. **First Trick** for a Player
    2. Adjudicator calls **Send Legal Cards** for all remaining players.
    3. The player attempts to play a card, uses Adjudicator function **Received Card**.
    4. TBD (Is there game state saving during this?)
2. **Following tricks** — Player who collected the last trick leads the next.
    1. **Following Trick** for a Player
    2. Adjudicator calls **Send Legal Cards** for all remaining players.
    3. The player attempts to play a card, uses Adjudicator function **Received Card**.
    4. TBD (Is there game state saving during this?)


# **End of Round Phase**

**Update Score** — This is the last move of the round before resetting the Game Deck State. This will scan the part of the Game State Deck where all the hearts and the Queen of Spades are located.  The adjudicator will update the scores of the player by assigning the player with the queen of spades 13 points and the players with hearts each point earns one point. 

**Game Over** — scan the score list and if any player has 100 points or more. Then the game is stopped and the player with the lowest score is found. This can be a boolean function that can be used with a while loop. That way a whole game can play through. 

**Reset Game** — Reset the game 

# **Adjudicator Algorithm**

The Adjudicator itself, it uses the **Adjudicator Functions**, the **Initial State** algorithms, the **After Dealing** functions and the **End of Round Phase** functions.

The Adjudicator algorithm is a while loop that will loop until the score for one player reaches 100. Inside the loop:

      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; First starts **random deal cards generator** function   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Next is **Card passing**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Followed by Tricks (**After Dealing** section)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **First Trick**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Loop this: **Following Trick**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **Push to a database after each Trick**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The last step is the  **End of Round Phase**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **Update Score**

End of Loop

**Game Over or Reset Game**


