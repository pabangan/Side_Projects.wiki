# Documentation
[Homepage](https://github.com/pabangan/Side_Projects/wiki)

## Problem Statement
Write an application that inputs a numeric check amount that's less than $1000 and writes the word equivalent of the amount. The driver class will input a numeric amount, and then print the word equivalent to the screen.

## User Documentation
When a new Money object is created, you must specify in the parameter what the money value is. When printTotalValue is called, the word equivalent of the money value will be printed to the console. The Money class contains only two methods. One is the printTotalValue method, and the other is the printMoneyValue method. The printMoneyValue method prints the value of the money rounded to the nearest hundredth along with a money symbol.

## Developer Documentation
The Money class divides up the value that was inputted into separate integers. The reason is because the word equivalent depends on the value of a particular digit. Within the Money class, contains the two major methods that were made public. The class also contains two other crucial private methods, and several other get and set methods. The two important private methods take in the value of a particular digit and returns a string that will be used to describe that digit. The two methods do similar things except that they return different strings for the same integer value. Which method to use depends on which digit the user is working with.

## UML Diagram
![UML](https://raw.githubusercontent.com/pabangan/Side_Projects/master/CheckWriter/doc/diagram.png)

## Source Code
[Source Code](https://github.com/pabangan/Side_Projects/tree/master/CheckWriter/src)

## JavaDoc
[Link]()