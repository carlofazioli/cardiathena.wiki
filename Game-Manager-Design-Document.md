# Purpose 
Manages the adjudicator and agents. It also converts data to be stored into database.
Variables 
agent_list : list<Agent> 

agent_types_list: list<String>  

adjudicator : Adjudicator

state_action_history : list<State, Action>

agent_state_pair : list<Agent, State>

# Functions
play_game():   
  adj = Adjudicator(maybe stuff)

  List of available agents

  Loop through four:

    Choose four agent types randomly from list of available agent types
    Populate the agent_list with select agent type

  End Loop

  start_game()

  While not is_finished():

    step_game(agent_list.get_action(adjudicator.get_state())

  End While

  save_game()
   
save_game(): Convert state, actions, and players into a format to store into database. Not needed for prototype

	¯\_(ツ)_/¯