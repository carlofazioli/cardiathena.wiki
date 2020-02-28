The beginning of all ideas for the minimizing agent should go here.

Keep in mind the suggestion Carlo gave us at our Friday meeting where we start basic and then add to that when coming up with new ideas.

The first implementation of the minimizing agent will aim to keep there points low by looking at what has been played and aiming to not take the trick if their are points down.

Obviously, a player can play a bit better than that if they are aiming to not take points so future implementations should also consider the players that are going to play after them and future tricks. 

Players can look at what cards have already been played when looking at their partial_state and use that to determine chances of players having specific cards. 

We might also want to look into having a way to keep track of which players are void in what suit because then you know they might play cards with points when that suit was led. I can not think of any way our players could infer this from our state but I might be wrong about that. 

Another thing to keep in mind is when the player plays their card to avoid taking a suit, the player will want to aim to get rid of their highest card while still remaining under the current highest card. This will help them in future tricks because they will be less likely to be forced into taking the tricks.

#
We could consider this agent which uses the same strategy as above but covers different situations (ie passing, leading, following, and [sloughing](https://github.com/c-to-the-fazzy/cardiathena/wiki/General-Hearts-Strategies#terms)). Although given that the first iteration of the agent is to be basic, some aspects can be omitted.

## The Low-Layer ( Minimizing Agent ):
The low-layer plays defensively, and wants to minimize points.

### Passing: 
Its bad to be holding high cards if there aren’t enough low cards of the same suit. The Low-layer doesn’t consider building void suits in its strategy. 
<br></br>
* Method 1: Pass highest cards in trouble suits: suits where the lowest card is higher than any other lowest card in other suits. If the player becomes void, then pass off the next high cards from the next trouble suit.
* Method 2: Average the face cards in each suit, and pass the highest cards from the suit with the highest average. (J = 11, Q = 12, K = 13, A = 14). Repeat if void.

### Leading: 
* Case 1: not holding the QS and not in spades trouble (not holding KS or AS or has enough low spades to cover for the KS or AS). Lead with any spades to draw out the QS.

* Case 2: Has no spades or the QS has been played, lead with the lowest card of any suit. Or lead with the suit that has been played the least.
      
### Following:
Play the highest card that is under the highest card on the table. Otherwise, if the player is the last to play, then play the safest high card.

### Sloughing:
Use the methods in the passing section to pick the highest card from a trouble suit.

### Problems with the low-layer:
Since the low-layer often plays lower cards, a situation can arise where the low-layer is left with high cards near the end of a round. 

### Final version functions

`get_action(partial_state : State) : Action` The agent will look through the played cards in the trick to see if any cards with points have been played. If there are cards with points, the player will choose a card that is lower than the current highest card if they can. The agent will randomly choose their cards when passing.

`select_card(partial_state: HeartsState):` The agent will check to see if it's leading and choose whether to play with spades in order to try and lure out the Queen. If it does not choose to lead with spades, then it will lead with a low non-spades card. If the agent is not leading, then checks are performed to see whether it is void in the suit or not. If it is not void in the suit then the agent will pick the lowest card it can, otherwise it will try and slough off high cards from trouble suits.

`is_lead(partial_state : State) : Boolean` Check if the agent should lead this current trick to properly choose an action based on that information. This function will return true when the agent should lead and will return false when the agent is following another player's lead. To accomplish this, the function will count the cards > 20 in the partial state and determine that this played is leading when the length is four. This is because the last state has finished when all four players have played and now the player needs to start the next trick.

`not_void(partial_state : State) : Boolean` Check if the agent is not void in the suit that was led for this trick. It will return true if it has any playable cards in that suit and will return false if the player is void in that suit. It will call the lead_suit function from the agents adjudicator to determine the range of the suit it should follow if it can.

`get_highest_low_card(partial_state : State) : Action` Find the card that is currently winning the trick, find all the player cards lower than that, and choose the highest one. If there are no cards that are lower than the winning card, just play an available card.

`sort_suits(partial_state: HeartsState):` All of the cards in the agents hand are sorted by suit and returned to the caller of this function.

`passing_smart_sequence(partial_state: HeartsState):` The unused passing function that represents Method 1. It passes cards from a trouble suit where the lowest card is higher than any other lowest card in any other suit. If the player becomes void, then pass off the next high cards from the next trouble suit.

`passing_smart_facevalues(partial_state: HeartsState):` The used passing function that represents Method 2. It averages the face cards in each suit, and passes the highest cards from the suit with the highest average. (J = 11, Q = 12, K = 13, A = 14). Repeat if void. 

`pick_trouble_card_suit(sorted_hands):` A helper function for `spade_lead_check(self, partial_state: HeartsState):`, it picks the suit with the least amount of cards.

`has_qs_been_played(partial_state: HeartsState):` This function will return true if the queen has been played, false otherwise.

`pick_trouble_card(sorted_hands):` This function chooses the suit with the least amount of cards and passes those starting with the highest card unimplemented so far. 

`average_suit_weight(Suit_list):` This function uses the face card values in order to calculate the average for the passed in suit.

`sloughing(partial_state: HeartsState):` This function will select the highest card it can from the trouble suit (found by `bad_suit()`)

`bad_suit():` This helper function will count the number of problem cards in each suit and return the suit with the highest number of problem cards.

`spade_lead_check(self, partial_state: HeartsState):` This function checks to see if the agent has problem cards in the Spades suit, if the agent does not, then true is returned in order to allow for the agent to play a card to try and draw out the Queen of Spades. Note that the agent will be leading with the selected card.

`lead_low_check(self, partial_state: HeartsState):` This function returns true based on whether the Queen of Spades has been played or if the agent has no spades, and false otherwise.

Reference: [Mark's Hearts Strategies](http://mark.random-article.com/hearts/hearts_tips.pdf)