# Purpose 
Manages the adjudicator and agents. It also converts data to be stored into database.

# Game Manager

## Game Manager Variables 
* `agent_list : list<Agent> ` is a list of agent objects who are playing.

* `adjudicator : Adjudicator` is a hearts adjudicator operating on a single game.

* `state_action_history : list<State, Action>` a list of every state from a single game of hearts

* `agent_state_pair : list<Agent, State>` a list of agents with associated state?

## Game Manager Functions

* `play_game()` Plays the game by calling functions in the adjudicator and agent. Stores received states and actions into a database.
* `save_game()` Convert state, actions, and players into a format to store into database. Store in an excel sheet for prototype.

## Game Manager pseudocode/algorithm

play_game():

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;adj = Adjudicator()

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;agent_list = start_game()

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;While not is_finished():

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;get_state()

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;step_game(agent_list[agent_turn(int)].[get_action](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document#types)([agent_turn(state)](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#hearts-adjudicator-function))

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pair state and action and add to state_action_history

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;End While

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;save_game()


save_game(): (temporary to complete milestone)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Create new excel sheet

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Loop through state_action_history

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Store components into excel sheet

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Save excel sheet

	¯\_(ツ)_/¯