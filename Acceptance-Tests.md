
# Acceptance Tests

### New Game and Game setup

##### Initial Screen

-Start Application
  - Given project application
  - When the user starts the application
  - An initial Screen will appear with a button for 'start', 'load',and 'exit'

- Start Button
  - Given an Initial Screen
  - When the user selects start
  - The user is taken to the start screen with a series of buttons labled '2', '3', '4', 'begin', and 'back'

- Load Button
  - Given an Initial Sceen
  - When the user selects load
  - The user is taken to a load screen with a list and 2 buttons labled 'begin' and 'back'

- Exit Button
  - Given an Initial Screen
  - When the user selects exit
  - The application will close

##### Start

- Choose Number of Players
  - Given a start screen
  - When the user selects a number of players
  - Then that number is indicated by a depressed/litup button

- Begin
  - Given a start screen
  - When the user presses 'begin' button
  - And the user has selected a number of players
  - Then the game will begin with a gameboard created

- False Start
  - Given a start screen
  - When the usere presses 'begin' button
  - And the user has not selected a number of players
  - Then an error message will be displayed asking for the number of players and the gameboard will not be created

- Back
  - Given a start screen
  - When the user presses 'back' button
  - The user will return to the initial screen

##### Load

- Load Game
  - Given a load screen
  - When user selects a load file
  - And hits begin button
  - Then the previous game state is loaded including a gameboard

- Select a load file
  - Given a load screen
  - When the user clicks on a load file
  - Then the load file is highlighted/depressed/indicated somehow

- Fail to load game
  -Given a load screen
  -When user presses 'begin' button
  -And the user has not selected a load file
  -Then an error message will appear asking the user to select a load file

- Back
  - Given a load screen
  - When the user selects 'back' button
  - Then the user will return to the initial screen

##### Gameboard

- Number of Player Screens
  - Given start screen
  - When the  user has selected a number of players
  - And the user has pressed 'start' button
  - A gameboard will be created with between 2-4 player screens with a 'balance', an 'exit' button, a 'save' button, an 'endgame' button, an 'endturn' button,  an area for stock, an area for tiles, and a view of the gameboard

- Gameboard
  - Given start screen
  - When the user has started the game
  - Then a board with 108 tiles will be created that each player can view.


##### Starting Setup

- Balance
  - Given a new player screen
  - When the game starts
  - Each player will have a balance of $6,000

- Starting Tiles
  - Given a new player screen
  - When the game starts
  - Each player will be given 6 random tiles to begin play

### Gameplay

##### Turn order

- Indicate player
  - Given a player's turn
  - When he begins his turn
  - The player will be indicated as the 'going' player

- Pass turn
  - Given a player's turn
  - When he presses 'end turn' button
  - The player to the left of him will take his turn and be indicated as the 'going' player

##### Play a tile

- Play a tile
  - Given player turn
  - When player indicates a tile they wish to play
  - Then the tile is placed on the gameboard, this tile will either found a coporation or initiate one or more mergers

##### Found a Coporation

- Found a coporation
  - Given a tile is placed on the gameboard
  - When there are no incorporated tiles next to it horizontally or vertically
  - Then the player who placed the tile founs a coporation. The coporation will be indicated, the player will recieve a free founder's bonus stock,

- Fail to found a coporation
  - Given a tile is placed on the gameboard
  - When there are already 8 coporations
  - The tile cannot be placed, an error message will be displayed indicating that there are already 8 coporations, the player will be able to choose another tile to play, gameplay will continue.

##### Mergers

- Single merger
  - Given a tile is placed on the gameboard
  - When next to two corporations
  - And neither coporation is considered 'safe' by having 12 tiles
  - Then a  merger will be initiated the smaller coporation by tile number is considered defunct while the larger will survive

- Multiple mergers
  - Given a tile is placed on the gameboard
  - When next to three or more coporations
  - Then a merger will take place as above starting with the smallest coporation by number of tiles, than the next largest and so forth until all coporations are merged with the largest one.

- Majority and Minority Stockholders' bonuses are paid
  - Given a merger takes place
  - When a coporation is considered defunct
  - Then majority and Minority stockholders' bonuses are paid out based on number of tiles and what coporation has gone defunct as show on the information card

- Mergekmaker
  - Given a merger takes place
  - When a player places a tile
  - Then the player is indicated as the mergemaker

- Merge Screen
  - Given a merge has taken place
  - When the time comes to sell, trade, or keep stock
  - All players will get a merge screen where they can indicate which stock they will sell, trade, or keep along with a 'finished' button.

- Finish Merge
  - Given a merge screen
  - When a player presses the 'finished' button
  - All stock will be either sold, traded to the stock exchange, or held, additionally gameplay will not continue until all players have finished with the merge screen

- Fail to finish merge
  - Given a merge screen
  - When a player presses the 'finished' button
  - And they have stock that aren't indicated as sold, traded, or kept
  - Then an error message will be displayed indicating that they have stock left to sell, trade, or keep and merge sceen will not close

- Sell Stock
  - Given a merge screen
  - When player indicates that they are finish
  - And they have stock indicated as being sold
  - Then players balance is updated and the stock is removed from the player's player screen

- Trade Stock
  - Given a merge screen
  - When the player indicates that they are finished
  - And they have stock indicated as being traded
  - Then the stock will be traded at 2:1 to stock in the new coporation

- Hold Stock
  - Given a merge screen
  - When the player indicates that they are finished
  - And the have stock indicated as being held
  - The stock is kept by the player for if/when the defunct coporation returns to the gameboard

- Ressurect Stock
  - Given a player has stock in a defunct company
  - When the defunct company returns to the gameboard
  - Then make sure that the held stock is updated as live stock


##### Buy a Stock

- Buy a Stock Phase
  - Given that a player has played a tile
  - When all events have been completed
  - Then it moves to the 'Buy a Stock' phase

- Information Card
  - Given a coporation
  - When a player clicks on it
  - An information card will be displayed with the coporations name, stock price, and any other relavant information including a 'buy stock' button

- Buy a Stock
  - Given an information card
  - When the player clicks the 'buy stock' button
  - And they haven't bought 3 stock this turn
  - Then the player will have their balance reduced by the stock price and they will have a new stock displayed in the stock area of the player screen and the counter for how much stock they've bought is updated by +1

- Fail to buy a stock I
  - Given an information card
  - When the player clicks the 'buy stock' button
  - And the player has bought 3 stock this turn
  - Then an error message is displayed indicating that they've bought 3 stock already and cannot buy any more stock, gameplay will continue

- Fail to buy a stock II
  - Given an information card
  - When the player clicks the 'buy stock' button
  - And the player has less money in his balance than is required to purchase the stock
  - Then an error message will be displayed indicating that the player needs more money to purchase the stock, the stock is not placed in the 'stock area' of the player screen, and gameplay continues


##### Draw a Tile

- Drawing a tile
  - Given a player turn
  - When that player presses the 'end turn' button
  - Then the player is givne a randomly selected tile

- Unplayable tiles
  - Given a player turn
  - When that player presses the 'end turn' button
  - And they have a tile (tiles that would merge two safe coporations)
  - Then the unplayable tiles are removed from the game and the player is given randomly selected tiles for each tile removed this way


##### End of Game

- End of Game
  - Given a player turn
  - When that player presses the 'end game' button
  - And there are 41 tiles on the gameboard or all active coporations are considered safe as determined by the machine
  - Then each player has their stock sold at current price, each player recieves their shareholders' bonus for each coporation this is applicable, and each player has their balance updated. The player with the most money is the winner and is indicated as such.

- Fail to end game I
  - Given a player turn
  - When that player presses the 'end game' button
  - And there is not 41 tilse played
  - Then an error message will be displayed indicating that there's not enough tiles on the board and gameplay will continue

- Fail to end game II
  - Given a player turn
  - When that player presses the 'end game' button
  - And not all coporations are considered 'safe'
  - Then an error message will be displayed indicating that there's one or more coporations that aren't considered safe and gameplay will continue


##### Save Game

- Save Screen
  - Given a gameboard
  - When a player presses the 'save game' button
  - Then a Save Screen will appeear with a list of save file and 2 buttons labeled 'save', and 'back'

- Save
  - Given a save screen
  - When a player presses the 'save' button
  - And the player has indicated a save file to save to
  - Then the game state will be saved to that save file

- Indicating a save file
  - Given a save screen
  - When a player clicks on a save file
  - Then that file will be highlighted to indicate the save file

- Fail to Save
  - Given a save screen
  - When a user prsses the 'save' button
  - And the user has not indicated a save file to save to
  - Then an error message will be displayed indicating that theuser needs to indicate a save file.

- Back
  - Given a save screen
  - When a user presses the 'back' button
  - Then the user will be returned to the gameboard and gameplay will continue



