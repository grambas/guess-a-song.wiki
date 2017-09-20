
## Team Guess-a-Song
**Andrew Burns, JT Kawaski, Mindaugas Milius, Maximilian Senge**

## Overview
   Guess-a-Song is a multiplayer Android game. You and your friends grab your phones and get together in a room. One player is the host and the app scans the songs on their phone and builds a music library. The host selects a number of songs, and then may select specific songs or click the random button. The host chooses whether the mode will be Guess-a-Song or Guess-an-Artist, or even a mix of the two. Each round, a song is played from the host’s phone. The players are presented with multiple answers and must choose the correct one for the currently playing song. Fast and correct responses are rewarded with more points. 

## Languages
   This app will be written in Java and will be developed in the IDE Android Studio. Persistence data will be stored in SQL Database.

## Frameworks, Libraries, and APIs
* Device Communication
    - PubNub Android SDK 4.10.0 (up to 100 devices and 1M messages a month)
* Android SDK 15 (API 15 and alter run approx. 100% of the devices)
* JDK 1.8
* SQL


## Code Repository Organization
   As of this Feasibility Study, the code repository will be set up into two main folders, “Prototypes” and “App”. The “Prototypes” folder houses the individual project files for this Feasibility Study. In order to save development time, the features we wish to demonstrate have been split up into these separate Android Studio projects. As work gets started on the actual application, there will only be one Android Studio project in the “App” folder.

## Development
   Features of the app will be developed locally on our own machines. These features will belong to a Git branch named after their author. As each feature or issue is completed, they will be pushed and merged with the master branch of the Github repo.

## Data Storage
   Music Library will be stored in SQL Database. The artist and title will be extracted from the file’s metadata. The Host player can later easily edit if the file name is not correctly spelled or contents other inaccuracy.

![](https://i.imgur.com/yGJ1Wqa.png)


## Non-Trivial Requirements
### Music Library
   Questions will be generated from Host-Player device media storage. All songs will be scanned with Android built-in class [MediaStore](https://developer.android.com/reference/android/provider/MediaStore.html) and added as game questions. The music library will be accessible to the owner of the device. The owner can enable/disable songs from being used in the game and fill out or correct any mistakes during the song recognition process.

### Multiplayer
   To exchange data between players we will use globally distributed PubNub realtime data stream network (DSN). It uses Publisher/Listener message system which allows easy data exchange. Think of PubNub as a Content Delivery Network (CDN), but for the streaming web. While a CDN is designed to serve static content (i.e. ‘data at rest’), a Data Stream Network (DSN) is optimized for serving dynamic content (i.e. ‘data in motion’), in realtime.

![](https://i.imgur.com/Pu5sGqA.png)

## Wireframes (Views)

Mockup - [https://marvelapp.com/project/2268766/](https://marvelapp.com/project/2268766/)

### General
* Main Menu
* Profile
* Music Library
### Host Screen
* Step #1 - configure game settings
* Step #2 - select songs to play 
* Step #2 - edit question for song
* Step #3 - game join room
* In-game view
* Current Score table
### Player Screen
* In-game view
* game join room

## Prototypes
### Song Player
   A simple demonstration of the ability to play a song from a random start time. The user can stop the player or start the song at a random time.

![](https://i.imgur.com/rYPWXed.png)

### UI Prototype 
   Simple demonstration of how the ui, based on the wireframes, could look like. Most of the elements don’t do anything yet, except for the buttons which are used to switch to the next screen.
[Screenshots](https://www.dropbox.com/sh/tsrk8hi5flggqas/AAD5o6PVf6bTOFPmFJ-XBrfla?dl=0)

### Song Discovery
   The Song Discovery prototype is capable of accessing the audio files stored within the phone's memory. It functions in a way that it specifically pulls information from an external data source-- in this case, the SD card. This information can then be interpreted in a way that is capable of distinguishing various aspects of the metadata (the artist, the title, and the storage location address). These three characteristics of every audio file found within the SD card are stored within an ArraryList, and furthermore prompted to the user once the application is executed on the mobile device. This also functions as the Song Recognition prototype.

### Multiplayer
   Multiplayer prototype proofs that, device can connect to Pubnub. Can successfully subscribe to game room and also publish data to that channel in JSON format . Android Monitor log shows that published message was successfully delivered to all listeners.
[Link](https://drive.google.com/open?id=0BzFkZhCf3S9FWmJmdUxrTVJmSWs) 
![](https://i.imgur.com/n2fkoOX.png)

## Division of Labor
   While none of our team truly specializes in any one subject, some of us are more focused on the front end than the back end and visa-versa. We will all help out on the project as needed but Mindau and Andrew will focus on the back end while Max and JT focus on the front end. 
Every team member should be posting new issues to the Git and should also try and maintain a clean and organized repository.


## Work Policies
   Each individual will work on a single feature while developing the app on their local machine. Once that feature is complete and tested, that developer will merge their development branch with the master branch and sort out any merge conflicts. The master branch should only be comprised of feature complete builds. 

## Test Plan
   The Espresso testing framework will be considered for ui testing. The JUnit framework will be considered as well.

## Deliverables and Milestones
### Sprint 1 (Presentation week 7 Oct 9)
* Host-Player can set game settings
* Host-Player can scan media storage (Scan Music Library)
* Store songs into Database
* Host-Player is able to edit questions
* Application is able to generate questions
* Playable Single Player version
    - Host can create game
    - Host can guess
    - Host can start next question


### Sprint 2 (Presentation week 10 Oct 30)
* Host-Player can wait other players to  join game **(M)**
* Host-Player can start the game **(M)**
* Host-Player can start next question **(M)**
* Host-Player can pause songs **(M)**
* Player can join in to the game with game ID and game PIN **(M)**
* Player can guess **(M)**
* Playable multiplayer version **(M)**

**(M)** = multiplayer functionality needed

### Sprint 3 (Presentation week 12 Nov 13)
**We expect a more accurate list of features for Sprint 3 as we work on Sprints 1 and 2.**
* Main menu - user can navigate in main menu (Join Game, Profile, Music Library views)
* Persistent Stats (Save high scores, rewards?)
* Edit Profile - user can edit his Nickname (Avatar?)
* Score / Result page
* Design - build friendly and intuitive design
* UX perfection - improve current application usability

### Final presentation (week 16 Dec 11)
* Clean and documented code
* Project presentation

