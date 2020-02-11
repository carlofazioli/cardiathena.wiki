# Purpose

Agents receive the information they should have access to and makes an action based on their decision-making process. This action is sent back to the adjudicator which uses it to determine the next game state.

# Agents

Agents receive (masked) [states](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#state) from the [game adjudicator](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document).  

Agents return [actions](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#actions).

## Types 

The scope of this project supports the development of several types of agents:
* **Base Agent:**
  A basic agent that sets up the structure for all future agents.

  `get_action(partial_state : State) : Action`

* **[Minimizing Agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Minimizing-Agent):**
  An agent that aims to take as few points as possible.

* **Random Agent:**
  An agent that makes a random decision based on available legal moves.

  `receive() : None` parses through the masked deck and places all the values with 1 into a valid_cards list.

  `get_action(partial_state : State) : Action` gives the deck to the receive function and then chooses a random value from the valid_cards list and returns it to the adjudicator.
* **Stretch Goals:**
    * **Card Counting Agent:**
      An agent that keeps track of which cards have already been played and uses statistics to determine the best action.

      [Basic Probability Lesson](https://www2.southeastern.edu/Academics/Faculty/dgurney/Math241/StatTopics/Bas%20Prob.htm)

      Initial state: random shuffled deck + card passing.

      Calculations should be done on a need-to-know basis instead of from the very start to avoid calculating information that is never used. The player that plays last will not even need to calculate the possibility of what cards everyone has (unless we want them to calculate to prepare for future tricks but this can be worked on AFTER we have a basic card-counting agent if we decide it is a good idea).

       I believe the most important thing to calculate first is if any of the players playing afterwards are void of a suit. In some instances, this may not even need to be calculated considering once you see they are void for the first time, you know they are void for all future plays in that trick. Knowing other players are void in that suit can help calculate the chances for other players as well since it lowers the total available spaces for those cards to hide from the player.

        After we either know any of them are void of a suit or their chances of it, the agent starts calculating the chance that they will receive points, either through the queen of spades or hearts. Most important to worry about is the queen of spades just due to the fact that it is worth half of the available points. The card-counting agent should also calculate the chances of success with shooting for the moon in the first trick and use this to determine its future plays. If the agent is shooting for the moon and any other players take a point, it should immediately switch tactics to least amount of points. (Although, we could also have it calculate the chances of success of shooting for the moon each round so that if chances lower, it can change its tactic earlier instead of finding out after it has taken a majority of the points).

        Another important calculation is the chance that players will be forced to play a higher card than the agent so the agent can determine who is most likely to take the trick. The agent should try to play their highest, safe card. This could mean predicting if the next player(s) has something larger than what they have played or they could go based off of certainty by going lower than currently played cards. There will also be times where they are forced to take the trick but they should be able to calculate the chance that the next player will take it.

        There are now a possible 52-13 = 39 outcomes. You can now calculate the probabilities for each card that player 2 could possibly have.

        P(2C) = 0 if Player 1 has it already or if it has been played.

        P(3C) = (1/39) if Player1 doesn't have it.

        ...

        P(2D) = etc....

        The total outcome decreases for player3 which would be 39-1 = 38. And when it's player 4's turn its 38 -1 = 37.

        To predict what the next player might want to play... It's likely that they would play a lower numbered card... If we're thinking dumb bots that only play lower cards if available.






        So take all the probabilities of cards lower than the card you intend to play and divide by the total. 

        example:

        Say this is during an already progressing game, these are the cards that could be in any of the other player's hands except for player1. available cards : P2,P3,P4 [3C, 4D, 6H, 7D, 9C, KS] + P1 [5S, 10C].

        player 1 = [ 5S, 10C ]

        player 2  = [7D, 9C]

        player 3 = [3C, KS]

        player 4 = [4D, 6H]

        player 1 already knows what's been played from previous iterations. (ie. p(2c) = 0, p(3c) = ? , p(4c) = 0,....etc)


        Player 1's chances of winning the trick:

	   Let Px(5S) = the probability that Player x has cards lower than player 1.

	   P2(5S) = (2/6) ... 2 cards of the avail are less than 5S

	   P3(5S) = (1/6) ... 1 card is less than 5S

	   P4(5S) = 0 ... no cards less than 5S

	   P(5S) = (2/6) * (1/6) * 0 = 0 ... Player 1 is safe to play 5S without winning the trick.

        Calculating Player 2's chances of winning the trick will be slightly different since player 2 knows what player 1 played.

       Case1:

       P1 plays 5S

       P2's lowest card is 7D, there are 3 cards lower than 7D so Player 2 calculates the probabilities:

       P3(7D) = (3/5)

       P4(7D) = (2/5)

       P(7D) = (3/5) * (2/5) = 1 ... Player 2 is going to win the trick, so player 2 might decide to play his/her 's highest card 9C.

	
        Case 2:

	    P1 plays 10C for whatever reason, say it's P1's lowest card...

	    Player 2 is safe to play any card regardless of what player 3 or player 4 decide to play

    * **Learning Agent:**
      An agent that will use prior knowledge built using game data and updated knowledge from the games it plays to determine the best action.

      [sklearn decision tree](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html#sklearn.tree.DecisionTreeClassifier.set_params)