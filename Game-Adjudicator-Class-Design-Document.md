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



TEST
<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 1; ALERTS: 3.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Adjudicator 


# **Game Logic **

Local Variables that the adjudicator will use for its class



*   **Player Keys** - an array of the player string
*   **[Agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) Type** - a dictionary holding the [agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) object for each player. Initialized in the beginning and then never changed throughout the game
*   **Current Player **- a string variable that keeps track of which player is going to play their card to move to the next state
*   **Trick Winner** - a variable that stores the player currently set to take the trick. When all players have played, the trick winner takes that trick and starts the next trick
*   **Trick Number** - an int variable that stores the current trick number. 
*   **Pass Type **- an int variable to keep track of which pass is used for the round. Increments with each round and resets to zero when it reaches four
*   **Recognize suite(Naming can be changed)** — This can be a data type that keep track of which card is in the lead. Receive card should use this and the players hand to enforce the rules for playing cards. 
*   **Score - **Dictionary or List that keep tracks of player scores. 
*   Make a separate sql class for data storage? Or . put it in adjudicator.


# **Adjudicator Function **

Functions that the adjudicator will need to enforce the rules of the games. 

**First Trick **— Player leading the very first trick. Adjudicator will seek out the Player with the 2C. This can be done by seeing who is the player that holds the value of the first indices of the Card Deck vector. Adjudicator should update** Current Player** and have that Player play their card right away. The recognize suite should change as clubs. Update **Trick Number.**

**Following Trick** — Not for the very first trick of a round. Adjudicator will seek out the Player who took the last trick. This can be done by examining the **Trick Winner**. Adjudicator should update **Current Player** and have that Player play their card right away. The recognized suite should change to the suite of the card played by the player leading this trick (**Current Player**). Update **Trick Number.**

**Send Legal Cards **— A function that will alter the Card deck state so as to mask any cards a player should not see and to set illegal cards to -1 so the player knows not to choose from them. Playable cards will be set to 1. If the player has no cards that belongs to the Recognized suite then that player can break suit. It will pass this modified list to the player so that the player can access it while making an action.



1. If a 2 of clubs is played state. Then no hearts card can be played and no queen of spades cannot be played.  In rare cases when the player only has hearts or queen spades then that player can play that card.
2. Following Suit — Players can only play cards that belong to the recognized suit.
3. Not following Suit — If a player cannot follow suit, they can place down any card they like (unless it is the very first trick, Queen of Spades and Hearts cannot be played).



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Adjudicator0.jpg). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Adjudicator0.jpg "image_tooltip")


**Received Card** – Function that will request a players input and then received the input. This will call Set the board based on the players move. 

**Set the board** — Changes the state according to what card is received from the players.

**Declare Leader** — Once all four players have played their cards, find the player with the card with the highest value following the starting suite and assign all the played cards under that player and make them the leader for the next trick. 

Basic idea: Find the leader, change states of his winning cards, assign them as the current player,and then move to the next trick. 



1. A String value of the current toper . As soon as a card is played it will decide if the card played is less than or greater than the current player. If the card played is greater than the current topper then that player is now assigned as the current Topper. The Current topper at the end of the last card played is declared as the topper.  The Card deck state is changed according to the encoding to the winning player.
2. Scans the Card State vector and find the winner. Changes state as well. 

**Record Game Deck State**  — A thought is that the Game Manger will assign a server connection and Unique Game ID.  This will allow the Adjudicator to write the data in batches of rounds. SQL or database function that will write the game states . This function will require a unique game ID and record the history of the game. TBD (Need a separate design doc?)

**push to database**: Adjudicator will send the list to the database class for interpretation before writing.  

NOTE: 

Waiting on specifics ( Carlo :-) )

Need to expand this section


# **Initial State of a Round**

The Card deck state will be initialized as zeros.

**Deal the deck:** The Adjudicator will have a **random deal cards generator** function to deal the cards to all of the players. A list called card list is initialized with indices as the value of its index is generated. i.e. index 0 is initialized with 0, index 1 is initialized with 1, and so on. An adjudicator list is initialized with null values. Random indices are popped from the card list and assigned to the corresponding index in the adjudicator list. The value assigned to the adjudicator list at the matching index are the values 1 to 4 which represents that players. 



1. For shuffling: Initialize a list with values 0-51 (aka all indices for adjudicator vector) -> rotate through the four players and pop a random value from the initialized list -> store the player number value in the adjudicator list at the received index value.
2.  Player hand represented as 1-4 (1 for player 1, 2 for player 2…), Trick won represented as 11-14 (11 for player 1, 12 for player 2…), Cards played represented as 22-24

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Adjudicator1.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Adjudicator1.png "image_tooltip")


    Deck dealing visualization


**Card passing**: Player/agent must choose 3 cards. The Adjudicator will take those cards and swap them with the appropriate exchange move. 1-4 values will be swapped.

For CW, CCW, and straight passes, the adjudicator will handle the cards passed between the agents. Players will send the cards to pass to the adjudicator and the adjudicator will pass the cards to the correct player.



1. Clockwise (CW): player1 -> player2 -> player 3 -> player4 -> player1
2. Counter-Clockwise(CCW): player1 -> player4 -> player3 -> player2 -> player1
3. Straight: player1 <-> player 3 and player2 <-> player4
4. Keep: no passing


# **After dealing**



1. **First trick** — Player who has the 2 of Clubs leads the first trick
    1. **First Trick** for a Player
    2. Adjudicator calls **Send Legal Cards **for all remaining players.
    3. Player attempts to play a card, uses Adjudicator function **Received Card**.
    4. TBD (Is there game state saving during this?)
2. **Following tricks** — Player who collected last trick leads the next.
    5. **Following Trick **for a Player
    6. Adjudicator calls **Send Legal Cards **for all remaining players.
    7. Player attempts to play a card, uses Adjudicator function **Received Card**.
    8. TBD (Is there game state saving during this?)


# **End of Round Phase**

**Update Score** — This is the last move of the round  before resetting the Game Deck State. This will scan the part  of the Game State Deck where all the hearts and the Queen of Spades are located.  The adjudicator will update the scores of the player by assigning the player with the queen of spades 13 points and the players with hearts each point earns one point. 

**Game Over —  **scan the score list  and if any player has 100 points or more. Then the game is stopped and the player with the lowest score is found. This can be a boolean function that can be used with a while loop. That way a whole game can play through. 

**Reset Game **— Reset the game 

**Adjudicator Algorithm**

The Adjudicator itself, it uses the **Adjudicator Functions**, the** Initial State** algorithms, the **After Dealing **functions and the **End of Round Phase** functions.

The Adjudicator algorithm is a while loop that will loop until the score for one player reaches 100. Inside the loop:

First starts **random deal cards generator** function

Next is **Card passing**

Followed by Tricks (**After Dealing **section)

	**First Trick**

**	**Loop this:** Following Trick**

**	Push to database after each Trick**

Last step is the **End of Round Phase**

	**Update Score**

End of Loop

**Game Over or Reset Game**


<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: Definition &darr;&darr; outside of definition list. Missing preceding term(s)? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>