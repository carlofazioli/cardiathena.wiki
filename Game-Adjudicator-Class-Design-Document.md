# Purpose

The Game Adjudicator class is basically an input-output function which takes a current state, together with player action(s), and produces a subsequent state.

# Inputs/Outputs

## State

Player Keys - an array of the player strings

Agent Type - a dictionary holding the agent object for each player. Initialized in the beginning and then never changed throughout the game

Score - a dictionary holding each players’ score

Player hands - a dictionary holding each players hand represented as an array

Current Player - a string variable that keeps track of which player is going to play their card to move to the next state

Legal Cards - an array of all the legal cards for the current player

Trick - a dictionary that gets updated to include the player and what card they played. A trick has been completed when every player has played a card

Trick Winner - a variable that stores the player currently set to take the trick. When all players have played, the trick winner takes that trick and starts the next trick

Trick Number - an int variable to keep track of which trick is being played currently. A round is over when all thirteen tricks have been played

Round Number - an int variable that stores the current round number. Updates when all thirteen tricks have been played

Pass Type - an int variable to keep track of which pass is used for the round. Increments with each round and resets to zero when it reaches four

Cards Passed - a dictionary keeping track of which cards each player passed on. Can be used with pass type to discover who gained it and it will be empty when keep


## Action(s)

Play Card - the current player from the game state is given their legal cards and makes their choice based on their AI

Encoding: 52 entry vector was mentioned... Is that like which cards were played during each state?


!!Aleks

here is what I meant by 52 vector for the action. You can use the structure hearts has to your advantage. Every card in a 52 card deck will has to be played in a round since we don't allow incomplete games.  

Suppose you have any trick and hand like this ![hearts state](https://github.com/c-to-the-fazzy/cardiathena/blob/master/documentation/img/State.png)

The action vector that represents all of actions you could take could look something like this ![](https://github.com/c-to-the-fazzy/cardiathena/blob/master/documentation/img/Action%20Vector.png)

Element 0 of the vector is the probability of playing the 2 of clubs, element 1 is the 3 of clubs and so on. 

In this case all illegal moves have a probability of 0, the only legal moves left have a non zero estimated probability of playing that particular card that trick. 

this would be convenient because it bundles and standardizes the information we want to save e.g. every round will have 4 (players) x 13 (tricks) of these standard vectors.

you can also represent the state in the same format. 

***


# Etc...
***
