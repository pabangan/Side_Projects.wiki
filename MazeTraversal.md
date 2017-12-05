# Documentation
[Homepage](https://github.com/pabangan/Side_Projects/wiki)

## Problem Statement
Create a grid of #'s and dots(.) that is a two-dimensional array representation of a maze. The #'s represent the walls of the maze. A move can be made only to a location in the array that contains a dot. Write a recursive method to walk through mazes. The method should receive as arguments 12-by-12 character array representing the maze and the current location in the maze. As the method attempt to locate the exit, it should place the character x in each square in the path. Program the method to display the maze after each move so the user can watch as the maze is solved. The final output of the maze should display only the path needed to solve the maze. It's helpful to mark spots that result in a dead end with another character such as O.

## User Documentation
The driver class creates a new Maze object. The class then calls the mazeTraversal method to start working its way through the maze. The method uses an algorithm that from the current location in the maze, try to move one space in any of the possible directions. If it's possible to move in at least one direction, call mazeTraversal recursively, passing the new spot on the maze as the current spot. When it isn't possible to go in any direction, "back up" to previous location in the maze and try a new direction for that location. When the method is run the user has to hit one and enter each time the method is called recursively so that it is visible how it moves.

## Developer Documentation
There are two main public methods. The mazeTraversal method calls itself recursive when it moves to a particular direction. If the particular location has hit a dead end, it calls the backtrack method which moves in the previous location and marks the location as a dead end by marking it with a O. It will continually to do that until it hits possible location that it has not gone before. In the maze class there contain some extra methods that check to see what the value of the space around the particular location is. There is an additional class that's the SingleCell class. This is a class that stores values that pertain to that particular location. Such that each location knows its particular location, and what value that it's containing.

## UML Diagram
![UML](https://raw.githubusercontent.com/pabangan/Side_Projects/master/MazeTraversal/doc/diagram.png)

## Source Code
[Source Code](https://github.com/pabangan/Side_Projects/tree/master/MazeTraversal/src)

## JavaDoc
[Link]()