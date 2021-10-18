# Use Cases
*For cs2263 group project*



## New Game
|                           Users                          |                                              Game Engine                                              |
|:--------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------:|
| From the main screen a user decides to start a new game. |                                                                                                       |
|                                                          | The system should recognize that a new game is being requested and launch game setup in a new window. |

### Game Setup
|                                                   Users                                                   |                                                            Game Engine                                                            |
|:---------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------:|
| From the game setup window the user will determine the number of players and if assets are hidden or not. |                                                                                                                                   |
|                                                                                                           | The system will read the users inputs, close the game setup window, and  initialize a new game based upon the requested settings. |
#### Policies
- There must be at least 2 players
- There must be at most 4 players
- The player that goes first will be random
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
|                                                     Players                                                     |                                                                                                                                Game Engine                                                                                                                               |
|:---------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| At the start of a player's turn they will be able to place one of their tiles on the gameboard                  |                                                                                                                                                                                                                                                                          |
|                                                                                                                 | The system will determine if the players move is valid and either place the tile and move to the next phase or return an error and have  the player select a new tile.  (optimally players won't be able to select invalid tiles. They should be greyed out if invalid.) |
| The player can end this phase at any time with an end phase button which also serves to confirm tile placement. |                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                                                                             |
#### Policies
- This is the first part of each turn
- A tile is only allowed on its corresponding board space
- Two diagonally adjacent tile are unincorporated
- Two horizontally/vertically adjacent tile are a corporation
  - When a corporation is formed the creator gets to select a business to place on any one of the corporation's tiles.
  - When a corporation is formed the creator gets one free stock in that business
    - No bonus stock is given if players are already holding all stocks for that business
- Players with no money still play a tile on their turn (if possible)
- There can be only 7 coporations in a game.
  - Any tile that would form an 8th corporation is unplayable
    - If a merger would take place then this the tile would be playable if it frees up another corporation marker
- If a tile is placed and connects two or more corporations a merger begins
  - The largest corporation absorbs those smaller than it
    - If any corporations are the same size the player that started the merger decides which corporation is absorbed
      - Corporations are absorbed smallest to largest
    - During a merger all stock in the failing corporaton must be revealed if hidden.
    - There is a majority pay out to the player with the most stock and a minority pay out to the player with the second most stock in the failing corporation
      - If there is a tie for majority holder then all bonuses are pooled together and split evenly (rounded up) to all majority holders.
      - If there is a tie for minority holder (and there is still a minority bonus) then the minority bonus is split evenly (rounded up) to all minority holders
        - all rounding is up to the next $10x10
      - Bonus amounts depend on the corporation and the tiles it contained
      - Bonus amounts are paid out by the banker
      - After bonuses are paid out then players each get a chance to make an action (hold, sell, or trade) with their remaining stock in the failing corporation starting with the merge maker then continuing in normal turn order for players with stock
        - Every 2 stock in the failing corporation is worth one stock in the surviving corporation (if any remain)
  - Corporations of 11 or more tiles are "safe" and cannot be absorbed by any other corporations
    - No tiles can be placed if they would connect two "safe" corporations
      - Tiles that are unplayable in this way can be discarded for another tile during the tile drawing phase of the tile owner's turn


### Buy a Stock
|                                                        Players                                                        |                                                   Game Engine                                                  |
|:---------------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------:|
| During the second phase or "buying" phase players will be able to buy stock in any  active corporations on the board. |                                                                                                                |
|                                                                                                                       | The system will determine if the players  is able to purchase the stock and return  them their stock if valid. |
| The player can end this phase at  any time with an end phase button.                                                  |                                                                                                                |
#### Policies
- This is the second part of each turn
- Stocks can only be bought from active corporations
- There is a limit of three purchasable stocks per turn
  - Players do not have to buy stock on their turn
  - Stock purchased does not have to all belong to a single corporation


### Draw a new tile
|                                                                                                                     Players                                                                                                                     |                                                                                   Game Engine                                                                                   |
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|                                                                                                                                                                                                                                                 | During the third phase of a players turn they will first get a new tile.                                                                                                        |
| They player will be able to select and trade out any amount of unplayable tile for new random available tiles. They will need to confirm their choice with a button. They can select the button with no tiles selected to pass on tile trading. |                                                                                                                                                                                 |
|                                                                                                                                                                                                                                                 | The system will process any selected tiles and return the same number of random tiles from the pool of remaining tiles back. Then automatically move the player the next phase. |
#### Policies
- This is the third part of every turn
- Tile selection is random
- A player only gets one new tile per turn
- Any unplayable tiles can be exchanged for a random new tile
  - If any unplayable tiles are drawn during this exchange the player must wait for their next turn to exchange them again


### Ending the game
|                                                   Players                                                   |                                                                                 Game Engine                                                                                 |
|:-----------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|                                                                                                             | During the fourth and final the system will determine if the game can be ended. If the conditions are not right this phase is skipped.                                      |
| If the conditions are right the player will be given the option to end the game or pass. Ending their turn. |                                                                                                                                                                             |
|                                                                                                             | The system will process the player's selection and either end the game and determine a winner or end the player's turn and start the first phase of the next player's turn. |
#### Policies
- At the end of a player's turn they have the option to end the game if either (All active corporations are safe) or (one corporation has 41 or more tiles in play)
- A player does not have to end the game if they don't want
- All bonuses are payed out to active corporations after the turn of the player who ended the game.
  - All stocks are also sold back to the bank at their current prices
    - Stock in corporations not on the board are worthless
- The player with the most money wins the game



## Game State
### Save the game
|                               Players                               |                                                                                   Game Engine                                                                                   |
|:-------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| The player's can select to save the game at any time during a game. |                                                                                                                                                                                 |
|                                                                     | When the save button is selected then the system should save the game and present the players with a confirmation that the game has been saved. The game will continue playing. |
#### Policies
- This should use Gson
- This should be available anytime during a turn as long as no other action is executing
- This should retain all player and board information

### Load the game
|                                                        Players                                                        |                                                             Game Engine                                                            |
|:---------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------:|
| From the main screen the players will be able to load in a save state of a previous game that was saved to load into. |                                                                                                                                    |
|                                                                                                                       | The system will detect that the load button was selected and open the file  explorer for the players to select a save.             |
| The players will navigate the file explorer to find a single saved game to load.                                      |                                                                                                                                    |
|                                                                                                                       | The system will process the selected file, determine that it is valid, and resume the saved game from the state that it was saved. |
#### Policies
- This should use Gson
- This should be available on the main screen
- This should retrieve all player and board information

### Use Case Diagram
!(C:\Users\Galac\Documents\Assignments\New folder\cs2263_proj.wiki\images/UseCaseDiagram.png "UseCaseDiagram")