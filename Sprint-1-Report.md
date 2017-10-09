# Sprint 1 Report
Prepared by Andrew Burns, JT Kawaski, Mindaugas Milius, Maximilian Senge

***
## Introduction
   Our group, was tasked to develop “Guess a Song” game. In this report, we describe the intended progress, progress reflection, and problems encountered in Sprint 1 and the project progress for Sprint 2

## Intended Progress
   The three main issues we wanted to address and complete by the end the of this sprint were a functional UI design, a functional database, and a basic implementation of the game. These three issues made up the epics for this sprint. 
### Android Application
While multiplayer functionality is intended for a future sprint, we wanted to start working on the game flow. To accomplish this, we decided to make a singleplayer version of the game. 
### Database
   During this sprint, we wanted to implement a database so we could get this part of the back-end settled before the project got too complex. The database is intended to hold a table that lists all the available songs in a player’s music library wit the information formatted in a way the app can easily use. 
### UI Design
   For this first sprint, we wanted to take our UI designs and implement them in the app. While we are likely to make more cosmetic changes in the future, we wanted to have a functional UI for this sprint.
## Progress Reflection
   While progress has been slower than what was originally expected, we are still moving along nicely. The database has been implemented as intended, the UIs are functional, and the Single-player mode is playable. Game creation progress is moved forward. User can set game settings. After that user can select songs from the list by checking them. Also Questions are generated for selected songs and user can edit “fake answers”. Last step - Players joining room are not implemented, because  multiplayer functionality was intended to be in sprint 2.
### Android Application
   While the Single-player mode lacks the complexity or depth of the multiplayer, it was a good exercise in ensuring that all our moving parts fit well together. It is playable, but it relies on the player to feed in content to the database first. 
![](https://i.imgur.com/vH3e8lq.png)
### Database
   The database has been implemented at a basic level. It can store a list of songs, but it is lacking on it’s level of interaction. We have a set of test data that feeds into the database, but there is no good way currently for the user to add their own data to it.On the other hand, in this table, you can import other songs with Artist and Title description in order to make bad answers more diverse. By now there is about 1000 fake songs which are imported from text file.
![](https://i.imgur.com/cg9WWRB.png)
### UI Design
   While currently basic, we had not intended for the initial UI design to be pretty. It does exactly what we need currently and functions as intended. 
## Problems Encountered
   We did not make as much headway on issues this sprint as we had originally intended. While we didn’t run into any major technical issues, we did have some problems with group communication and motivation. A lot of the group were focusing their efforts on other classes, and it did hurt the progress this sprint. This hasn’t set us back too far and we should still be on track for Sprint #2. We just need to work a little hard this next sprint to stay the course.
## Projected Progress
### Android Application
   Adding multiplayer functionality is our next big task, as well as the main game flow. Which means that the host can play songs and can control the game, while the clients can join the game and click on the different answers on the screen.
### UI Design
   UI design is fairly good for Sprint 2, because we will concentrate now mostly on Multiplayer functionality and main GUI elements are available from Single-player version.The UI will be improved in Sprint 3. 
## Update of burndown chart
Below is a screen capture of our burndown chart.
![](https://i.imgur.com/6AjcWSN.png)
### Changes To the Burndown Chart
Below is the documentation for the changes made to the burndown chart for Sprint 2.

**Issues Moved to Sprint 2 from Sprint 1**
* Synchronize Storage with Database #29

**Issues Created for Sprint 2**
* Host-Player communication with Player (message container,listener, publisher, json data model)
* Host can create game (Multiplayer)
   * Host-Player can wait other players to join game (M)
   * Host-Player can start the game (M)
* Host-Player in-game control
   * Host-Player can pause songs (M)
   * Host-Player can start next question (M)
   * Songs can be played (import song to Android emulator and play it)
* Player game flow control
   * Player can join in to the game with game ID and game PIN (M)
   * Player can guess (M)
* Score basic functionality

**IceBox Issues Created for Sprint 2**
* Validate Settings input
* Bad answer generation filter by correct answer artist gender
* Timer

## Conclusion
   Overall, we are on track. Despite some setbacks, some hard work got us where we needed to be. Sprint #2 will likely be the most challenging phase of our project since it will require a lot of testing to ensure smooth and reliable multiplayer gameplay. We are all looking forward to the challenge. 
