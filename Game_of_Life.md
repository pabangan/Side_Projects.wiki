# Documentation
[Homepage](https://github.com/pabangan/Side_Projects/wiki)

## Problem Statement
Using swing, create a graphical display that represents the cellular automation called Game of life. Simulate and demonstrate the display by building Gosper's Glider Gun. Your display should show each successive generation at a speed that can be easily viewed. The simulation requires no input by the user, and is dependent upon the initial state. The universe of the Game of Life is an infinite two-dimensional orthogonal grid of square cells, each of which is in one of two possible states, alive or dead. Every cell interacts with its eight neighbors, which are the cells that are directly horizontally, vertically, or diagonally adjacent. At each step in time, the following transitions occur:
1. Any live cell with fewer than two live neighbors dies, as if by loneliness.
1. Any live cell with more than three live neighbors dies, as if by overcrowding.
1. Any live cell with two or three live neighbors lives, unchanged, to the next generation.
1. Any dead cell with exactly three live neighbors comes to life.

## User Documentation
When a new RulesOfLife object is created and when runGame is called, a graphical user interface will become visible and will continually change. The initial pattern constitutes the 'seed' of the system. The first generation is created by applying the above rules simultaneously to every cell in the seed — births and deaths happen simultaneously, and the discrete moment at which this happens is sometimes called a tick. (In other words, each generation is a pure function of the one before.) The rules continue to be applied repeatedly to create further generations. The runGame method contains a loop that continues until the whole grid is filled with all dead cells.

## Developer Documentation
This program consists of one main class, GameofLifeDriver. The package has three additional classes called: SingleCell, CellGrid, and RulesOfLife. The SingleCell class contains the components that only apply an individual cell; color, alive or dead, and its position in the CellGrid. The CellGrid class is a JFrame that stores a two-dimensional array of SingleCells. The CellGrid is a GUI that makes the array visible, and repaints every generation. CellGrid contains three methods. The method neighborsAlive returns the number of neighbors around a particular cell that is alive. The deadGrid method checks to see if the all the SingleCell objects in the grid are dead. The last method is a GosperGlider/Pulsar the creates an initial setup for the array.

## UML Diagram
![UML](https://raw.githubusercontent.com/pabangan/Side_Projects/master/GameOfLife/doc/diagram.png)

## Source Code
[Source Code](https://github.com/pabangan/Side_Projects/tree/master/GameOfLife)

## JavaDoc
[Link]()