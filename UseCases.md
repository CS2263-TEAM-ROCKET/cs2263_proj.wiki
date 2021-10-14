# Use Cases
*For cs2263 group project*

## Setup Cases
### Number of players
#### Policies
- There must be at least 2 players
- There must be at most 4 players

### Who goes first?
#### Policies
- This should be random

## Game play
### Who's turn is it
#### Policies
- The order should be randomized before the first turn
- The order should be consistent throughout the entire game

### Play a Tile
#### Policies

### Buy a Stock
#### Policies

### Draw a new tile
#### Policies

### Save the game
#### Policies
- This should use Gson
- This should be available anytime during a turn as long as no other action is executing
- This should retain all player and board information

### Load the game
#### Policies
- This should use Gson
- This should be available on the main screen
- This should retrieve all player and board information
