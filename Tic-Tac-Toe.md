# Documentation
[Homepage](https://github.com/pabangan/Side_Projects/wiki)

## Problem Statement
For this assignment, you must make a game of 3x3 Tic-Tac-Toe. Your game must allow two players to play Tic-Tac-Toe against each other. Your program must support the following combinations of players: one human player and one computer player, two human players, and two computer players. Your computer player can be as smart or “dumb” as you desire. After each move, the current board state must be displayed and the program must check for a winner. If there is a winner or all places in the board are full, the program must display a status and end.

## User Documentation
The game must consist of the following classes:
* Board: Holds the current board configuration and ensures only valid moves are made.
* Player: Parent class for both the ComputerPlayer and HumanPlayer classes
* ComputerPlayer: Class representing a computer player. Inherits from the Player class.
* HumanPlayer: Class representing a human player. Inherits from the Player class.
The program also consists of a SingleCell class that contains variables pertaining to an individual cell in a program. It contains a value of the location along with what the value is inside a particular box. The other additional class is the RulesOfTicTacToe class that contains methods pertaining to just the game of tic tac toe. It contains methods such as checking to see if anyone has won, and who's turn it is.

## Developer Documentation
This program consists of one main class, GameofLifeDriver. The package has three additional classes called: SingleCell, CellGrid, and RulesOfLife. The SingleCell class contains the components that only apply an individual cell; color, alive or dead, and its position in the CellGrid. The CellGrid class is a JFrame that stores a two-dimensional array of SingleCells. The CellGrid is a GUI that makes the array visible, and repaints every generation. CellGrid contains three methods. The method neighborsAlive returns the number of neighbors around a particular cell that is alive. The deadGrid method checks to see if the all the SingleCell objects in the grid are dead. The last method is a GosperGlider/Pulsar the creates an initial setup for the array.

## UML Diagram
![UML](https://raw.githubusercontent.com/pabangan/Side_Projects/master/TicTacToe/doc/diagram.png)

## Source Code
[Source Code](https://github.com/pabangan/Side_Projects/tree/master/GameOfLife)