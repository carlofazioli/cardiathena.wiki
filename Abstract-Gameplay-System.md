The abstract system design document describes the relevant gameplay system components and their relationships.  

Each of these components are defined in base classes (although the `State` and `Action` are described as data types, in Python it makes sense to make these classes as well).  

These base classes should be derivable into a suite of classes representing any other particular game, including Hearts.  It could be a useful exercise to implement something simpler, e.g. tic tac toe, as a way to move forward.  

# Data Types

## State

`State` is a data structure that represents a snapshot of a game at a particular moment in time.  This includes locations of pieces, cards, or other game components, as well as score and any other data.  The state is updated every turn.  

The philosophy of state design is that it should be both complete and lightweight.  These characteristics are often at odds.  For example, in tic-tac-toe, it could be argued that for completeness the state should include an indication of the current active player.  However, to be lightweight we would want to omit that information from the state under the argument that it can be inferred from the number of X's and O's on the board.  

## Action

`Action` is a data structure that indicates a player's chosen behavior at a particular moment in time.  This includes pieces/destinations, cards, bets, etc, or any other information which may indicate a player's behavior.  

# Classes

## Agent

Agent is a class whose core functionality is the method:
* `get_action(masked_state : State)` accepts an instance of data type State (representing partial information masked out of ground truth if necessary) and returns an instance of data type `Action`.  

The philosophy here is that an agent takes in information that it can see (the masked state), and uses that information (as well as any internal information; e.g. previously remembered masked states) to make a determination of which action to take.  

## Adjudicator

Adjudicator is a class which represents the rules of the game.  It has several methods that implement the game rules and logic:
* `start_game() : State` sets the internal state data member to an initial (possibly randomized) state
* `step_game(state: State, action_list: list<Action>) : State` accepts instance of type State and list of type Action (the action chosen by the `Agent`(s) whose turn it is) and returns an instance of type `State` (the resulting outcome of the input `Action`(s)).
* `get_state() : State` returns the current actual state of the game; the 'ground truth'
* `is_finished(state: State) : boolean` inspects the internal state to determine if the game is over.
* `agent_turn(state: State) : int, State` inspects the current state to determine which agent's turn it is, as well as which (potentially masked) state they should be shown.

The philosophy here is that the adjudicator is the part of a game that makes a judgement.  It's basically the rule book that accompanies a board game.  The adjudicator doesn't know which agents are playing, it doesn't keep track of the score during any particular game, etc.  What the adjudicator DOES do is specify what happens in all scenarios.  No matter what state a particular game is, the adjudicator can determine whose turn it is, what legal moves they have, what the masked states are for the various players, etc.  It also determines what is the resultant state when any player takes their turn.  

Note that these are the minimum required methods for the adjudicator to interface with the Game Manager.  Other class methods can (and should) be implemented to facilitate code readability and reuse, etc.  

## GameManager

GameManager is a class which tracks the course of a game and moderates interactions between the adjudicator and agents.  Its data members include:
* `state : State` an instance of the `State` class, tracking the evolution of the game.
* `player_list : list<Agent>` a list of instances of the `Agent` class who are participating in the game.
* `adjudicator : Adjudicator` an instance of the `Adjudicator` class, used to update states after agents choose their actions.
* `state_history : list<State>` a list of instances of the `State` data type, which represents the state of the game at each point throughout.
* `action_history : list<Action>` a list of instances of the `Action` data type, which represents the action taken at each state in `state_history`.

Its class methods include:
* `play_game() : None` moderates all interactions between the adjudicator and the agents, and stores the entirety of the game in its histories.  This method will basically look like a `for` or `while` loop that serves game states to agents and retrieves their actions.  
* `save_game() : None` encodes the state and action histories into the database format.  Writes to DB (maybe?). 

# Derived Classes

For a particular game, the base classes are derived to implement the details of the game.  However, only the state, action, agent, and adjudicator need to be derived.  The Game Manager should be sufficiently general to mediate any game.  
