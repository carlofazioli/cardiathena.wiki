The beginning of all ideas for the minimizing agent should go here.

Keep in mind the suggestion Carlo gave us at our Friday meeting where we start basic and then add to that when coming up with new ideas.

The first implementation of the minimizing agent will aim to keep there points low by looking at what has been played and aiming to not take the trick if their are points down.

Obviously, a player can play a bit better than that if they are aiming to not take points so future implementations should also consider the players that are going to play after them and future tricks. Players can look at what cards have already been played when looking at their partial_state and use that to determine chances of players having specific cards. We might also want to look into having a way to keep track of which players are void in what suit because then you know they might play cards with points when that suit was led. I can not think of any way our players could infer this from our state but I might be wrong about that. Another thing to keep in mind is when the player plays their card to avoid taking a suit, the player will want to aim to get rid of their highest card while still remaining under the current highest card. This will help them in future tricks because they will be less likely to be forced into taking the tricks.

### First version
`get_action(partial_state : State) : Action` The agent will look through the played cards in the trick to see if any cards with points have been played. If there are cards with points, the player will choose a card that is lower than the current highest card if they can. The agent will randomly choose their cards when passing. 