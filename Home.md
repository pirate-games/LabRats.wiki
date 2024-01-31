# Lab Rats Information Hub

## Introduction
Lab Rats is a game that was part of the Smart Education Lab project. Lab Rats is a multiplayer VR escape room where players must solve chemistry-based puzzles in order to find the key to escape. It's a game designed to make high school students enthusiastic about chemistry. 

The full core of the design can be found on this page:

* [Game Concept and Design](https://github.com/pirate-games/LabRats/wiki/Game-Concept-and-Design)

## Potential Additions/Improvements for the next team

if you are the next team continuing this project, here are some suggestions when continuing this project:

* Implement a periodic table highlighter for the periodic table in the Tool Room

* Have CheckGrabbedObject also detect objects grabbed by the ray interactor

* A new Escape room level featuring two or three major puzzles

* A way to disconnect from the scene and reconnect afterwards

* A way to restart the scene

* When adding new rooms, perhaps another menu screen with a selection of levels. 

* Visual interactions/polish

## Known Bugs & Problems

* When Players press both buttons in the join room, the game takes a long time to load due to the intro start audio file

* Key mold sometimes glitches through the stool when put in the socket next to the oven. 

* Errors mentioning NetworkObject with NetworkObject children is only supported in scene. We assume there's a prefab that is causing this error.

* Keep in mind of lightmaps and other large files when pushing. The storage limit can be filled up fairly quick which can block anyone from pushing or pulling.

* The multiplayer in our game can quickly break when working with school wifi. Our solution was to use a hotspot with one of the systems. We assume it's due to HvA's network security that the multiplayer breaks in the game. The joining player gets spawned but is not updated for the host. Solutions or potential things to look into is diving deeper into Netcode's framework, trying a VPN, or trying out other multiplayer solutions such as photon or mirror. 

* Bottles and other intractable objects have latency in the client side.

* During the steam puzzle, when a client-side tries to pick up the steel block at the end of the puzzle, a small bug happens where the client gets launched a little upwards, and can potentially fall into the vat where they can't get out.

* The moment a player pulls a piece of coal out of the heating segment, it cools down instantanously. 


## Getting Started
When adding new puzzles or features into the game, there are a few things you will have to understand before you can begin.

Most important is the multiplayer implementation. In order to implement multiplayer into the game, there are steps that you need to take in order to sync objects, values and gameplay for both the host and the client. Check out this page for the steps required in order for objects to function in multiplayer:

* [Multiplayer](https://github.com/pirate-games/LabRats/wiki/Multiplayer)

There are several systems present in the project. In the Systems page of this wiki, you can find three systems explained that are present in the game. If you would like to add a new puzzle that requires elements and their properties, I suggest checking out the 'Element Systems' part of the Systems page and the 'Trigger Detectors' page. Furthermore, we have our own audio system that works similarly to FMOD (but that uses Unity's built-in capabilities). Whenever you want to add audio in the game, I suggest looking into the 'Audio System' Segment of the Systems page.

* [Systems](https://github.com/pirate-games/LabRats/wiki/Systems)

***

## Conventions

While you are free to change the conventions to your convenience, we have a document written here that you may use for reference when organizing the git and code structure.

* [Git Rules](https://github.com/pirate-games/LabRats/wiki/Git-rules)

