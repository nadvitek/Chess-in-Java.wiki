# Vít Nademlejnský
As a topic of my semestral work I chose <b>Chess</b>. It is a desk game, where everything depends on the strategy of players. The goal of the game is to give the enemy player <b>Checkmate</b> that means to give enemy king <b>Check</b> so he can't move anywhere else and can't put any other figure between him and the attacking piece.<br>
<br>
## Everything you need to know about chess
* [Pieces](https://github.com/nadvitek/Chess-in-Java/wiki/Pieces)
* [Check and Checkmate](https://github.com/nadvitek/Chess-in-Java/wiki/Check-and-Checkmate)
* [Rules](https://github.com/nadvitek/Chess-in-Java/wiki/Rules)
* [Special Moves](https://github.com/nadvitek/Chess-in-Java/wiki/Special-Moves)
## Class Diagram
<b>The whole project</b>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/whole_with_dependencies.png)
<b>Package Model</b>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/model_package.png)
<b>Package View</b>
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/model_package.png)
## States of Appliaction
* <b>The Main Menu</b>
  * Play - sends you to the menu, where you choose settings of the game
  * Documentation - opens the browser on this website
  * Exit - quits the application
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/main_menu.png)
* <b>Settings of the game</b>
  * Player vs Player - launches game immediately, where both players control one mouse
  * Player vs AI - sends to the menu, where you choose the color of your pieces vs AI
  * Custom Board - sends you to the menu, where you create your own game
  * Back - returns you back in the main menu
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/play_menu.png)
* <b>Menu for choosing a color for your figures against AI</b>
  * White - begins game where you play as a white player against AI
  * Black - begins game where you play as a black player against AI
  * Back - returns you back in the play menu
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/choose_color.png)
* <b>Menu for creating your own game</b>
  * You can choose a piece from the right panel and when you click on a chessboard with the left mouse button, you will place a piece on the tile
  * When you click on the tile with piece on it with the right mouse button, you will erase the piece
  * On the left panel, you can choose, who will be on the turn
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/custom_board.png)
* <b>The Game</b>
  * Clicking on the tile with a piece with the LMB will show you possible moves of the piece
  * It will execute the move when you click on some tile with the possible move
  * On the right, the player can give up or offer a tie
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/game.png)
* <b>Menu in the game</b>
  * Return to Main Menu - returns you to the main menu
  * Save Game - you can save your game in one of three slots
  * Load Game - you can load some of your games from one of three slots
  * Restart Game - restarts the game with the same settings
  * Exit - quits the application
![](https://github.com/nadvitek/Chess-in-Java/blob/main/wiki_images/menu_in_game.png)
## Used technologies and libraries
* <b>GitLab</b><br>
  * Update and upload of my work
* <b>Swing</b><br>
  * GUI for my application<br>
  * Library for Java
* <b>IntelliJ IDEA</b><br>
  * Integrated development environment
  * To update and save my work
* <b>DrawIO<b>
  * Software for drawing class Diagrams
* <b>Adobe Ilustrator</b>
  * For creating graphical schemes
* <b>lichess.org</b><br>
  * Used for creating various situations
  * Used to explain rules
## Spend time
* Documentation
  * 10 hours
* Coding
  * 65 hours

