# LabRats

***
## Introductory
LabRats is a game part of the Smart Education Lab project. LabRats is a multiplayer VR escape room where players must solve puzzles in order to find the keys to escape. It's a game designed to excite high school students the wonders of science and chemistry. The puzzles are based on chemical concepts has been discussed with high school chemistry teachers. 

The full core of the design can be found on this page:

* [Game Concept and Design](https://github.com/pirate-games/LabRats/wiki/Game-Concept-and-Design)

***

## Mechanics

When adding new puzzles into the game, there is a few things you will have to know before implementing new puzzles or objects into the scene. 

Most important is the multiplayer implementation. In order to implement multiplayer into the game, there are steps that you need to take in order to sync object values in both clients. => multiplayer

There are several systems present in the project. Whenever implementing puzzles that have to do directly with elements and their properties, instructions can be found on this page => look to element system & Element Trigger

Finally, we have our own audio system that works similarly to FMOD. => audio system

* [Systems](https://github.com/pirate-games/LabRats/wiki/Systems)

* [Multiplayer](https://github.com/pirate-games/LabRats/wiki/Git-rules)

***

## Conventions

While you are free to change the conventions to your convenience, we have a document written here that you may use for reference when organizing the git and code structure

* [Git Rules](https://github.com/pirate-games/LabRats/wiki/Git-rules)

