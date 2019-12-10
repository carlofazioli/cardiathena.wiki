# Purpose 
Manages the adjudicator and agents. It also converts data to be stored into database.

# Hearts Game Manager Variables 
* `agent_list : list<Agent> ` is a list of agent objects who are playing.

* `adjudicator : Adjudicator` is a hearts adjudicator operating on a single game.

* `state_action_history : list<State, Action>` a list of every state from a single game of hearts

* `agent_state_pair : list<Agent, State>` a list of agents with associated state?

# Hearts Game Manager Functions

* `play_game()` Plays the game by calling functions in the adjudicator and agent. Stores received states and actions into a database.
* `save_game()` Convert state, actions, and players into a format to store into database. Not needed for prototype.

# Hearts Game Manager pseudocode/algorithm

play_game():
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;adj = Adjudicator()

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;List of available agents

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Loop through four:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Choose four agent types randomly from [adj.agent_types](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#hearts-adjudicator-variables)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Populate the agent_list with select agent type

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;End Loop

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;start_game()

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;While not is_finished():

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;step_game(agent_list.[get_action](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document#types)([adjudicator.get_state()](https://github.com/c-to-the-fazzy/cardiathena/wiki/Game-Adjudicator-Class-Design-Document#hearts-adjudicator-function))

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;End While

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;save_game()

save_game(): 

	¯\_(ツ)_/¯