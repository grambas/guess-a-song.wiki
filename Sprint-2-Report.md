# Sprint 2 Report
Prepared by Andrew Burns, JT Kawaski, Mindaugas Milius, Maximilian Senge

***
## Introduction
   In this report, we describe the intended progress, progress reflection, and problems encountered in Sprint 2 and the project progress for Sprint 3 regarding the "Guess-a-song" Android game.


## Intended Progress
   The main issues we wanted to address and complete by the end the of this sprint, in large, revolved around complete multiplayer functionality. This multiplayer functionality includes: the host is able to create a game; ideal player game-flow (player is able to join a game via game ID and game PIN; player is able to accurately interact with UI to perform "guessing" function); ideal host game-flow (host is able to accurately begin next round at conclusion of previous round); and basic scoring functionality (the scoring system, scoring can be recorded and tracked by all participants, and the scoring UI).

## Progress Reflection

### The host is able to create a game 
The host can select if they want to play “guess an artist” or “guess a song”. They can select how many and how long songs should be played. After that, they select the songs which should be played. Questions are generated automatically, but can be edited.

### Player game-flow 
The player can join to the game room with game ID, game PIN and Nickname. The host can see actual status of player (joined / leave / timeout and authentication true or false) The player is identified by unique android device id number. The player also can see if the host have approved or rejected him. This action done automatically. The system compares the pin by the host and the pin by the player.

### Host game-flow 
The host can play selected songs as intended. If the song is playing and the host clicks on the “play”-button, the song stops playing. There is a countdown (which is set in the game-creation process) which is counting down in seconds. When the countdown is finished, the song stops playing. By pressing the “next” button, the next song of the selected songs can be played. When the host presses the “back”-button, the application asks if the room should be disbanded. After proceeding, the screen changes to screen before.

### Basic scoring functionality
The scoring functionality is in a good place. A List of Score objects are now attached to the Game object, which is shared between players. Individual scores can be incremented or decremented and we have designed rules on how much points should go up or down based on how quickly the question was answered, if it was answered first, and if it was answered correctly. The score UI screen, while basic, gets us where we need to be functionality-wise and can be made to look more pretty later.





## Problems Encountered
* Complexity of global messaging infrastructure. It was challenging to decide which architecture structure and pattern to choose. Finally the message listener and message publisher was integrated directly in activity classes as private method except Presence layer which is used on Host joining room activity with separate  ArrayAdapter and Callback classes.
* Building model ( wrapper ) for message. Message model class is able now to exchange a simple data with action and value. It needs to be revised  in order to add question sending to players and answers sending to host functionality
* Managing presence layer in PubNub (reading who is online and who is offline)
* Group member dropped out





## Projected Progress
Screen of our burn-down chart
[[https://raw.githubusercontent.com/grambas/guess-a-song/master/docs/sprint2/burn-down_report.png]]



### Changes To the Burn-down Chart
Below is the documentation for the changes made to the burn-down chart for Sprint 2.

**Issues Moved to Sprint 3 from Sprint 2**
* Host-Player in-game control#39
* Player game flow control#42
* Player can guess (M)#44


**Issues Created for Sprint 3**
* UI Interface for normal player in-game#54
* Host changes question (Multiplayer)#53
* Design/UX#55
  * Same colors/ fonts / structure for all views#56
  * UI Interface for normal player in-game#54
  * Game Creation GUI improvements#57
  * Player in game view Design#58
  * Host in game view design#59
  * Profile and main menu view design#60
* User Profile implementation#61


**IceBox Issues Created for Sprint 3**

* Single-player game mode
* Save scores/results to database#62
* Sync device songs on app open#64

**IceBox Issues moved from Sprint 2 to Sprint 3**

* Validate Settings input#32
* Bad answer generation filter by correct answer artist gender#33


## Conclusion
   In second sprint we have also tasks that are moved to next sprint, but most impact for it has the fact that one of our team member is dropped out, and all planned tasks should be divided to 3 persons instead of 4. This sprint was most complex and rich full of all, but we have good enough results. The estimation was fairly correct. We decided to have all important use cases on this sprint and leave in sprint 3 a little bit free space. This action proved to be right, because we had an unexpected troubles.

