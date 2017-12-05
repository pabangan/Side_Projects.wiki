# Documentation
[Homepage](https://github.com/pabangan/Side_Projects/wiki)

## Problem Statement
Write a program that takes a message as input and encrypts it. The message is converted to capital letters and stored in a static array variable. It is encrypted by individually moving each letter in the message by a random number of letters in the alphabet. The numbers used to move up those numbers are stored in an array called "n". The program will then print to screen the new ciphered message. 
The second part of the program will be the deciphering the encryption. So given the n values, now designated as key values for decryption, the program should be able to decipher the message. In this case the message to be deciphered is "MEET ME AT THREE!".

## User Documentation
The user will be prompted to input a message that they want to be encrypted. The doEncryption() method will then be called, that encapsulates other methods. The createkey method is called, and that generates an array (n) of random integers. The encryptMessage method is then called, that moves each letter in the message by the values in the n array. The new letters are stored in the cipher variable. The member instance variables are then printed to the screen.

The second part of the program calls the doDecryption method, that also encapsulates other methods. It calls the createkey, and encryptMessage again just to create the enryption. The decryptMessage method takes those n values, now called key values, and uses them to move back to the original messages' letters. The member instance variables are then printed to the screen. 

## Developer Documentation
This program consists of one main class, EncryptionTest. The package contains a message class that contains all the methods going to be used. The Message has a constructor that takes in a single String as a parameter. The constructor contains four arguments, that stores the String into message, and initializes all the object array variables to the size of the message. Within main, is where the user is prompted to input a String. That String is used to initialize a new object of class message. The doEncyrption method is initiated. 
Similarly the pre-determined secret message: "MEET ME AT THREE!" message is store in a object of class Message. Then the doDecryption method is called.
The doEncryption, and doDecryption methods are called once then the programs exits.

## UML Diagram
![UML](https://raw.githubusercontent.com/pabangan/Side_Projects/master/Cipher/doc/diagram.png)

## Source Code
[Source Code](https://github.com/pabangan/Side_Projects/tree/master/Cipher/src)

## JavaDoc
[Link]()