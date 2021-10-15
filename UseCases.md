# Use Cases
*For cs2263 group project*


## Game Setup
### Number of players
#### Policies
- There must be at least 2 players
- There must be at most 4 players

### Who goes first?
#### Policies
- This should be random

### Asset Visibility?
#### Policies
- Visible assets is strongly recommended and default

### Start
#### Policies
- The gameboard should always be a 10x10 grid
- The system will be the banker
  - The banker will start each player with $6,000
  - There will be no limit of bank funds
- All players start with 6 tile "cards"


## Game Play
### Who's turn is it
#### Policies
- The order should be randomized before the first turn
- The order should be consistent throughout the entire game

### Play a Tile
#### Policies
- This is the first part of each turn
- A tile is only allowed on its corresponding board space
- Two diagonally adjacent tile are unincorporated
- Two horizontally/vertically adjacent tile are a corporation
  - When a corporation is formed the creator gets to select a business to place on any one of the corporation's tiles.
  - When a corporation is formed the creator gets one free stock in that business
    - No bonus stock is given if players are already holding all stocks for that business
- There can be only 7 coporations in a game.
  - Any tile that would form an 8th corporation is unplayable
    - If a merger would take place then this the tile would be playable if it frees up another corporation marker
- If a tile is placed and connects two or more corporations a merger begins
  - The largest corporation absorbs those smaller than it
    - If any corporations are the same size the player that started the merger decides which corporation is absorbed
  - Corporations of 11 or more tiles are "safe" and cannot be absorbed by any other corporations
    - No tiles can be placed if they would connect two "safe" corporations
      - Tiles that are unplayable in this way can be discarded for another tile during the tile drawing phase of the tile owner's turn

### Buy a Stock
#### Policies
- This is the second part of each turn
- Stocks can only be bought from active corporations
- There is a limit of three purchasable stocks per turn

### Draw a new tile
#### Policies
- This is the third part of every turn
- Tile selection is random


## Game State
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
