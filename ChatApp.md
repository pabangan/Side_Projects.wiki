# ChatApp

## Problem Statement
The goal of this project is to implement a multi-userchatplatforminJava.  The platformshouldprovide an engaging user-experience.  You may want to differentiate your platform from other teams (remember,this is a competition) by providing an interactive chat experience(Think Slack/IRC).This problem statement is purposefully open ended. The primary focus of your efforts is to make a platform that is compelling for your classmates to utilize.  You should impress the judges of this competitive coding competition by demonstrating use of a wide range of software design features in your application.
#### Minimum Specifications
1. A server component that facilitates communication between clients.
2. The server must host at least two channels.
3. Clients must connect to the server and see a “live” chat (updates as people send messages in real time).
4. Multiple simultaneous clients must be supported.
5. Clients must have unique identifiers (creating an account not necessarily mandatory).
6. Chat state must be saved (i.e., if I quit the chat and reboot, I should still see all messages. Same applies for channels—if I leave a channel and rejoin, I should see all messages).

## How to Run
This program is run by first creating a server by running ServerTest class. This will display the server window and any previous messages sent if any. Then the user can create clients by running the ClientTest class. The clients will connect to the server and will also display any previous messages communicated through the chat room. When messages are sent, a chatbot named Annoying Chad will respond with random responses that are generally annoying. The user can also clear the chat history by clicking the clear button in the server window and the file that stores the chat will be cleared and the server window will be cleared. 

## User Documentation
In order to use the chat app, the user must first start up the Server using the ServerTest class. When run, a window that is named Server will pop up and it will display an empty window unless there was a conversation previously. The user then can run the ClientTest class as many times as they choose and for every instance created it will display a JOptionPane that allows you to enter your username. Once a username has been entered another window with the user’s username will display. The icon will also be a random image selected from several options. The user can then send messages to the server through their window and if other users have been created those messages will display on their window in typical texting format (messages received on left, messages sent on right). Then if the user exits the programs, it will save those messages so when reopened, they will display the chat history. 

## Developer Documentation
This program works by initially creating a server that will indefinitely wait for clients to connect to it. A client can connect, send messages and the server will still wait for more possible client connections. Once a client has connected to the server, they can now send messages, and if another client is open they will receive those messages. This is possible through the clients sendData and displayMessage methods that allow the client to send messages and display messages. Messages are saved by the program by writing all messages sent to the server into a text file. At runtime the server will check to see if there is anything in the text file and if there is it will display it to the server and the clients when they are created. To get the clear button to work properly, we developed a ClearButtonListener that waits for the button to be pressed and then clears the information from the server and file. We got the chatbot to work by creating the method botInputProcess that replies to messages with a random reply. If the message sent by a client is “Hi”, “Hello”, “hi”, or “hello” it will always reply by saying “Whats up boss?”. We implemented the username functionality by creating the setUsername method. This will display a JOptionPane that asks the user to enter a username and will allow them to submit or cancel. Sound effects were added with the playSound method that takes in the path to a sound file and plays the sound file when called. 

## Additional Features
1. Clear Button: click clear button on server window to clear server window and delete chat history
2. Username/JOptionPane: JOptionPane displays whenever a new client is created to allow them to enter a username that will display in the chat window when messages are sent and it will also name the window whatever was entered for the username.
3. Icons: Icons added to client/server windows
4. ChatBot: Annoying Chad will respond to every message that is sent in the clients and will display in both the server and the clients.
5. Messages display in typical texting format (messages sent display on right side of window, messages received display on left side of window).
6. GUI for Server/Client: Server and Clients will display in JFrames and have GUI functionality
7. Sound plays when message is received and when user leaves chat room 

## UML Diagram
![UML](https://class-git.engineering.uiowa.edu/swd2017/team16_swd/raw/master/chatApp/doc/diagram.png)

## Source Code
[Source Code](https://class-git.engineering.uiowa.edu/swd2017/team16_swd/tree/master/chatApp/src)

## JavaDoc
[Link](http://localhost:8000/chatApp/doc)