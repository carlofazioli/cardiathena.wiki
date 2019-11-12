The abstract system design document describes the relevant gameplay system components and their relationships.  

Each of these components are defined in base classes (although the `State` and `Action` are described as data types, in Python it makes sense to make these classes as well).  

These base classes should be derivable into a suite of classes representing any other particular game, including Hearts.  It could be a useful exercise to implement something simpler, e.g. tic tac toe, as a way to move forward.  

# Data Types

## State

`State` is a data structure that represents a snapshot of a game at a particular moment in time.  This includes locations of pieces, cards, or other game components, as well as score and any other data.  

## Action

`Action` is a data structure that indicates a player's chosen behavior at a particular moment in time.  This includes pieces/destinations, cards, bets, etc, or any other information which may indicate a player's behavior.  

# Classes

## Agent

Agent is a class whose core functionality is the method:
* `get_action(partial_state : State)` accepts an instance of data type State (representing partial information masked out of ground truth if necessary) and returns an instance of data type `Action`.  

## Adjudicator

Adjudicator is a class which represents the rules of the game.  It tracks the current state of a game with an instance of data type State.  It has several methods that implement the game rules and logic:
* `start_game() : State` sets the internal state data member to an initial (possibly randomized) state
* `step_game(action: Action) : State` accepts an instance of type Action (the action chosen by the `Agent` whose turn it is) and returns an instance of type `State` (the resulting outcome of the input `Action`).
* `get_state() : State` returns the current actual state of the game; the 'ground truth'
* `is_finished() : boolean` inspects the internal state to determine if the game is over.
* `agent_turn() : int, State` inspects the current state to determine which agent's turn it is, as well as which (potentially masked) state they should be shown.

## GameManager

GameManager is a class which tracks the course of a game and moderates interactions between the adjudicator and agents.  Its data members include:
* `player_list : list<Agent>` a list of instances of the `Agent` class who are participating in the game.
* `adjudicator : Adjudicator` an instance of the `Adjudicator` class, used to update states after agents choose their actions.
* `state_history : list<State>` a list of instances of the `State` data type, which represents the state of the game at each point throughout.
* `action_history : list<Action>` a list of instances of the `Action` data type, which represents the action taken at each state in `state_history`.

Its class methods include:
* `play_game() : None` moderates all interactions between the adjudicator and the agents, and stores the entirety of the game in its histories.  This method will basically look like a `for` or `while` loop that serves game states to agents and retrieves their actions.  
* `save_game() : None` encodes the state and action histories into the database format.  Writes to DB (maybe?). 