## Description
Rock paper scissors is a hand game usually played between two people, in which each player simultaneously forms one of three shapes with an outstretched hand. These shapes are "rock", "paper", and "scissors". This version of the game, each player competes against a robot.
<br/>
The game was developed with ASP.NET Core Blazor.

## Features
1. Display a suitable application heading
2. Allow the player to enter their name and how many rounds make up one game
3. Let the player select between Rock, Paper and Scissors
4. Randomly selects between Rock, Paper and Scissors
5. Update the game score at the end of each round.
6. Display who the winner is at the end of a game.
7. Ask the player at the end of a game if they want to play again.
8. Restart the game if required.

## Advanced Features
1. Players leaderboard with highest scores

## Game Use Case Diagram

![use-case](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UseCaseDiagrams/App05.png)

## Use Case Descriptions

The starting point of the game is the Home page. On this page, the user should fill in its name and select how many rounds form one game. After clicking on the play button, it will be redirected to the Player Choice page where he should choose between Rock, Paper and Scissors. For example, if he chooses rock then the game will show up his choice and robot`s choice on the Round Result page. This process will loop until all rounds are not ended. At the end of the last round, the game will not show the Round Result page but it will render the Game Result page where it displays the winner if there is so.

## Game Class Diagram

[![services](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App05/services.png)](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App05/services.png)
<br/>
[![pages](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App05/pages.png)](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App05/pages.png)
<br/>
## Game Testing
### Screenshots

**Home page**
![home](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App05/home.png)
<br/>
**Player choice page**
![choice](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App05/player_choice.png)
<br/>
**Round result page**
![choice](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App05/round_1.png)
<br/>
![choice](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App05/round_2.png)
<br/>
**Defeat**
![choice](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App05/defeat.png)
<br/>
**Draw**
![choice](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App05/draw.png)
<br/>
**Win**
![choice](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App05/win.png)
<br/>
**Leaderboard**
![choice](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App05/leaderboard.png)
<br/>

## Evaluation
1. Whenever the user clicks on the play again button, the 'Home' page form will remain the same name he inputted at the beginning of the first game.
2. The game stores player`s name and result, at the end of each game. The latest game data is stored in an XML file.
3. Responsive UI using a Grid system.
4. Implementation of ASP.NET Core Blazor Dependency Injection <br/>
5. The game can be played on one computer. In other words, if two players version has been developed it would be not attractive and fun to play due to players can cheat as they see opponent choice.
