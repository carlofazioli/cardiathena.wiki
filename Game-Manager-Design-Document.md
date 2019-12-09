Fill this in!

# Game Logic (Temporarily holding this here)

Player Keys - an array of the player strings

[Agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) Type - a dictionary holding the [agent](https://github.com/c-to-the-fazzy/cardiathena/wiki/Agent-Class-Design-Document) object for each player. Initialized in the beginning and then never changed throughout the game

Current Player - a string variable that keeps track of which player is going to play their card to move to the next state

Trick Winner - a variable that stores the player currently set to take the trick. When all players have played, the trick winner takes that trick and starts the next trick

Round Number - an int variable that stores the current round number. Updates when all thirteen tricks have been played

Pass Type - an int variable to keep track of which pass is used for the round. Increments with each round and resets to zero when it reaches four

Game Manager Design Document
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