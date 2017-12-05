# Documentation
[Homepage](https://github.com/pabangan/Side_Projects/wiki)

## Problem Statement
A program that simulates a game of Hangman using a GUI. It contains a place to enter the word to be guessed, and then hidden so the guesser cannot see it. Each round should show the number of guesses the guesser has left, and the incorrect letters guessed so far. There additionally must be a way for the guesser to enter letters. Display the number of characters in the word and which ones the guesser has guessed, then indication of when the game is over. The graphic should progressively draw the hangman diagram as the guesser guesses wrong letters.

## User Documentation
When a new ImagePanel object is created, a window will become visible that shows three sections of information. The top is an image of the hangman, the bottom-left is information of the state of guesser, and the bottom-right is a panel for the guesser to input information. Each time the guesser enters a letter, the event is printed to the console. Once the guesser guesses the complete word, or incorrectly guesses enough for the full hangman image, a message will print stating whether they won/lost along with the correct word. The program then exits, once the guesser clicks enter, or the exit button (x).

## Developer Documentation
This program consists of one main class, S21_HangmanGUI_Hard. The class default constructor contains a JPanel consisting of six JPanels, two JTextAreas, one JTextfield, and one JButton. The action handler controls what happens each time the guesser enters a value: the method of checking the letter and the information sent to the screen will be modified. The constructor creates a new Hangman_Game object, that contains a paintComponent of the hangman graphics. The class also contains methods to adjust values if the guess was incorrect or correct. 

## UML Diagram
![UML](https://raw.githubusercontent.com/pabangan/Side_Projects/master/Hangman/doc/diagram.png)

## Source Code
[Source Code](https://github.com/pabangan/Side_Projects/tree/master/Hangman)

## JavaDoc
[Link]()