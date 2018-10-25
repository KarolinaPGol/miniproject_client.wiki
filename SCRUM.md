You have to prove that you used SCRUM, by providing documentation on how your product backlog changed from sprint to sprint.


We started working on the client before the server. 

First we wanted to make it connect with a server (with a socket) and create an input/output stream. After that we looked into starting the game and sending/receiving information to/from the server.
The first thing was to ask the user if he/she wants to start a game of rock, paper, scissors. If yes, continue - if no, close. Afterwards we looked into sending player information (username, tool pick) to the server, wait for it to calculate the winner, receiving the information and print out who won. 
There were some complications with getting the correct user information to and from the server (who picks what) so we created an array to handle the players and tools. Then we created if-statements for picking the right winner (system.out.prints), then getting the client to connect with server for 3 different clients (and not just one and the other 2 players being the computer picking). Then we added the option for playing again and lastly we added that if a player picks another tool than rock, paper, scissors (0, 1, 2) it will say it's an invalid answer and the user will have to pick again.

Throughout the whole process some small commits with comments and small bug fixes were made.  
