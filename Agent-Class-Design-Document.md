# Purpose

Agents receive the information they should have access to and makes an action based on their decision-making process. This action is sent back to the adjudicator which uses it to determine the next game state.

# Agents

Agents receive (masked) [states](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#state) from the [game adjudicator](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document).  

Agents return [actions](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#actions).

## Types 

The scope of this project supports the development of several types of agents:
* **Base Agent:**
  A basic agent that sets up the structure for all future agents.

  receive(Adjudicator list): Receive the masked list and assign them to lists such as hand, valid_cards, trick_won1, trick_won2, trick_won3, trick_won4, and currently_played.

  play(): Use the received lists to determine an action based on the agent type.
* **Random Agent:**
  An agent that makes a random decision based on available legal moves.

  play(): Chooses a random value from the valid_cards list and return it to the adjudicator.
* **Stretch Goals:**
    * **Card Counting Agent:**
      An agent that keeps track of which cards have already been played and uses statistics to determine the best action.
    * **Learning Agent:**
      An agent that will use prior knowledge built using game data and updated knowledge from the games it plays to determine the best action.