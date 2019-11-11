### Game Deck State 
**Card Deck State** is a Data Type Class that will use a Numpy Array. Numpy array is perfect for applications like machine learning and representing vectors. For the card deck state, a Numpy in the shape of (52,1) will be used to represent a round. This is my initial thought; I believe we may be able to represent the Card Deck State as a matrix that represents a complete game. Each row would be a round and the entire game can be summarized in one matrix. For a simple implementation, we can just use Numpy as a 52 card vector. 

Critical Functions we need. Functions that you would need for a data structure.
Data Class
NumPy Array – Contains the 52 Card Vector 
Lookup Table – A dictionary that provides fast translation between the table index and sting values of the card 

**-Card Deck State ()**  -- Empty class declaration  create a NumPy Array with the shape of (52,1) and zeros out all the value

**-Card Deck State (List states)** – Constructor that will be able to take previous data and load it into the Numpy array. This a method made in mind with eventually training or benchmarking performance.  Just a thought. 

**- Set State (int encoding, String Card)**  -- Changes one of the states in the vector. This function uses two arguments. The first argument is the encoding of the desired state changed.  The second argument is the String representation of the card to be changed. I’m planning to define a dictionary that will map out the String representation into the vector index. 

**-Hide_encoding (int Player)**–Marks all the other player's state as zero. This is can be done in O(n) time. Search the Row and mark all the rows not belonging to that player as zero and return the numpy array.
 
**-GetDeck State** -- Return the card vector. We can actually implement this as __rep__ in a python class. 
Need help filling out the rest 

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
**Deal the deck:** The Adjudicator will have a **random deal cards generator** function to deal the cards to all of the players. A list called card list is initialized with indices as the value of its index is generated. i.e. index 0 is initialized with 0, index 1 is initialized with 1, and so on. An adjudicator list is initialized with null values. Random indices are popped from the card list and assigned to the corresponding index in the adjudicator list. The value assigned to the adjudicator list at the matching index are the values 1 to 4 which represents that players. 

![](https://github.com/c-to-the-fazzy/cardiathena/blob/master/documentation/img/DealDeck.png)

1. For shuffling: Initialize a list with values 0-51 (aka all indices for adjudicator vector) -> rotate through the four players and pop a random value from the initialized list -> store the player number value in the adjudicator list at the received index value.
2.  Player hand represented as 1-4 (1 for player 1, 2 for player 2…), Trick won represented as 11-14 (11 for player 1, 12 for player 2…), Cards played represented as 22-24

