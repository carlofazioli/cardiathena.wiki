# Purpose

Agents receive the information they should have access to and makes an action based on their decision-making process. This action is sent back to the adjudicator which uses it to determine the next game state.

# Agents

Agents receive (masked) [states](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#state) from the [game adjudicator](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document).  

Agents return [actions](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#actions).

## Types 

The scope of this project supports the development of several types of agents. While different games will require different types of agents, there are some basic agents that can be represented in any game:
* **Base Agent:**
  A basic agent that sets up the structure for all future agents.

  `get_action(partial_state : State) : Action`

* **Random Agent:**
  An agent that makes a random decision based on available legal moves.

  `get_action(partial_state : State) : Action` receives an encoded state and then chooses a random action based on what is acceptable for the game and returns it to the adjudicator.

* **Learning Agent:**
      An agent that will use prior knowledge built using game data and updated knowledge from the games it plays to determine the best action.

  [sklearn decision tree](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html#sklearn.tree.DecisionTreeClassifier.set_params)