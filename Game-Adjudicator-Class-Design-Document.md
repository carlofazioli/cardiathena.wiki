# Purpose

The Game Adjudicator is basically an input-output function which takes a current [state](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#state), together with player [actions](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#actions), and produces a subsequent state.

# Adjudicator Functions
The basic structure of the adjudicator. These functions will be specialized to work with different games.

* `start_game() : list<Agent>` is in charge of setting up the state to be ready for the agents so they can begin playing the game.

* `step_game(action : Action, state : State): state` - receives actions from one or more agents and updates the state based on that information.

* `get_state() : State` returns the state variable.

* `is_finished(state : State) : Boolean` returns true if the game has reached its end.

* `agent_turn(state : State) : int, state` - determines the player whose turn it is by using the information from the state and creates a masked copy of the current state so the player does not have access to information it should not know.

# Data Types

## Hearts Actions

Using the masked deck state vector output by the game adjudicator, an [Agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) is tasked with choosing a card from their hand to play.  This card is indicated easily by the card's index (`0-51`) in the deck state vector.  


During pass rounds, the cards to be passed are indicated by a list of 3 indices.  So, the cards passed are not data members on the game adjudicator class.  


