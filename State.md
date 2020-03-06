# Purpose
The state is an object that contains data that can be used to store a snapshot of a part of a game. A person should be able to infer what is going on in the game by taking a look at a single state. Each game will have its own set of data.

# Functions
`save_state(action : Action) : dictionary<data, action>` takes all the important data necessary to represent a snapshot of the game and the player [action](https://github.com/c-to-the-fazzy/cardiathena/wiki/Hearts-Action) and stores them in a dictionary for database storage purposes.