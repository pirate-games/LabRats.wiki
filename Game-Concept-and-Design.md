# Description - What is LabRats?
### Assignment
The assignment was created by the Smart education lab, and described that we had the freedom to design and create a __prototype__ of an educational game/application using Emergent technology for STEAM education. For those that don't know, STEAM means Science, technology, engineering, art, and maths. We spent a few weeks designing and brainstorming a game, while also discussing it with our client form the Smart education lab, Anders Bouwer. All together with our coach, Karel Millenaar, we decided to create Lab Rats, with VR and gamified education as our emergent technologies.

### Lab rats in a nutshell
Lab Rats is a VR multiplayer escape room based in a lab setting, where the players have to work together to solve puzzles and escape the lab. The lab is filled with puzzles and experiments, so the players are using science and chemistry to create their key to escape. The game can be played without any knowledge in science or chemistry at all, with the help of the hints provided with every puzzle. 

### Target audience
We came to the conclusion that our target audience is kids in middle school, and after talking to middle school science teachers we designed the game to get kids to be excited to do science and chemistry. Instead of teaching kids about science, because all the information that is taught to kids is included in the lessons. This game is for the kids that don't have the science or chemistry subjects yet, to make them more motivated when they do get those subjects later on in their school.

# Design
The design of the game changed a lot over time, and in some ways can still be adjusted slightly. Though the game flow and look and feel should stay the same at all times (otherwise it isn't Lab Rats anymore!). Most of our design is in our beautiful Miro board: [Miro Board](https://miro.com/app/board/uXjVNJ413wA=/)

### Inspirations
This game is inspired by other multiplayer games where you have to think together to solve puzzles, such as:
* We were here
* Portal/Portal 2
* Keep talking nobody explodes

With one of our previous game concepts we decided to also go looking for other educative science games, mainly in VR, and took inspiration from those. Even though we ended up removing a lot of those ideas with our current game concept, there is still some of it visible in our game design. These games included:
* Tablecraft
* HoloLAB Champions
* i FORGOT THE NAME OF THE GAME WITH THE FUNNY DANCING DUDES IN SPACE????

### Game flow and the puzzles
As shown in the miro board, the game takes place in a lab environment which is divided into different sections. If you look at the left "Visual layout" you can see a simple topdown view of the lab with the sections indicated. The players start in a lobby room until there are at least two people, after which the doors open to the main room. 

The whole main room, including the red and blue sections, is free for the player to roam and experiment with. In this environment the players can find two puzzles and corresponding hints hidden around the area. There is the steam puzzle and the oven puzzle, and only the steam puzzle can be solved at this point, as the oven is the very last puzzle that can only be done when the other puzzles are solved. When the players solve the steam puzzle, they receive a steel block. There is also a door which is meant to be broken down by solving a puzzle, the door to the tool room, but we haven't gotten the time to implement that yet. Breaking down the door would reward the players with a key mould that can be used in the final puzzle.

The tool room includes a safe with a code, which is the answers of three questions combined. The questions can be found in a hint and can be solved by doing three different experiments in the tool room. When the questions are answered correctly and the code is entered into the safe, the players will receive the second steel block.

Together with two steel blocks and a key mould, the players can move on to the oven puzzle, where they have to figure out what the code is to turn the oven on, place the two steel blocks into the mechanism and place the steel block in position. Doing all this in the right way will result in the steel blocks being melted and poured into the mould, which produces a nice key.

The key can then be used in the main room on the exit door, so they can escape the escape room!

### Look and feel
Our initial goal was to have a cartoony goofy vibe in the lab, with mostly just a regular lab environment with a cartoon shader on top of it. We bought an assetpack that has a bunch of lab equipment and used that to create a basic environment. Most of those assets could be used for the puzzles too, or even repurposed into something else.

For the aesthetics of this game we didn't really take inspiration from any other games, except for the cartoon shader idea that never happened. We found an asset pack and built the game with what we had.

# The puzzles
In the design we made a bunch of puzzles, some of which we changed over time or completely removed from the concept. Here are all the puzzles that we thought through well enough to be worthy of being in the game, whether they've made it into the game or not will be mentioned.

### Steam puzzle (in the game)
Most likely the first puzzle players encounter in the game. The puzzle includes a mechanism consisting of three main parts, a bunch of hints to help solve the puzzle, and a type of material activate the mechanism. 

On one part of the mechanism there is a steel block (an important piece to escape the lab) which is on a piston that the player can't reach yet. This piston must be pushed upwards so the player can grab the steel block. To do this, steam has to be created in the other part of the mechanism, by heating up the water in the tank in the middle of the puzzle. This can be done by heating up pieces of coal that can be found around the lab with the burner inside the machine, and opening the oxygen vault. The wheel that opens the vault needs to be held in position by one player and the steel block can then be picked up by the other player.

There are two hints placed around the lab and nearby this puzzle that help the players solve it:
* A hint that shows coal needs to be placed in the fire
* A hint for how the mechanism works, by creating steam and pushing the piston upwards

Previously this used to be the mercury puzzle, which worked similarly, by pouring mercury in a vat, a steel block would float upwards to be able to be picked up by the players. Because mercury is more dense than steel.

### Door lock puzzle (not in game)
The door to the tool room was initially designed to be locked, and should be opened by creating a highly reactive solution. The hint would show the left row of the periodic table and water, because those elements react explosively with water. 

The players would then have to activate the solution near the door lock to completely corrode it and open the door.

We did not implement this because the design of this puzzle felt incomplete.

### Tool room (in the game)
The tool room is created to solve only one puzzle, which is the code to the safe in the tool room. The code can be found by answering three questions, which can be done by doing the three experiments in this room.

* The first question "What element is most reactive with water?" can be answered by experimenting with the provided elements and the beakers filled with water. The answer to this question is "Lithium". And yes, there can  be multiple answers correct for this question, but lithium is the most reactive on that is provided in the lab.
* The second question "What element produces a white-blue flame?" can be answered by experimenting with the bunson burner and the provided elements. The answer is "lead".
* The third question "What element has the least resistance?" can we answered by experimenting with the lightbulb with wiring that has room for an element.

The safe with the hint is in the end of the room, so the players can look around the room, see what is all in there, find the safe and the hint, and then try to figure it out with everything in the room. In the safe is a steel block, which is needed for the final puzzle.

### Oven puzzle (in the game)
This is the final puzzle, which can only be done after the steam and tool room puzzles are solved, because they reward steel blocks that need to be melted in the oven. There are a bunch of things that need to be done for this oven to melt steel into a key:

* At the top of the oven is a big door that can be openened, the players can place whatever in there, but only the steel blocks are allowed in there and everything else gets thrown out in the selection process.
* At the right side of the oven is a keypad, this is for setting the right temperature. The right temperature can be found in the hint provided, which shows melting temperatures for different materials, some of which are encoded in atomic numbers, so the players have to figure that out with the help of the periodic table. Once the right temperature is inserted in the keypad, the oven turns on.
* When the steel is melted, it still has nowhere to go, so the players have to also find the keymould and place it next to the melting cauldron.

Once these steps are done, the melted steel is poured and a key appears. 

There are a total of 2 hints for this puzzle, one for the functionality of the oven and one for the temperature.

### The ending
Finally when all the puzzles are completed and the key has been created, the players can insert it into the exit door and escape the lab! The players still have freedom to roam the lab, but that is all for our game loop.

# Additional concepts that have not made it into the game
The first three weeks of our project were spent on concepting, so because we thought of a concept to work out in ten weeks, we had to make our scope a bit smaller after a few weeks. This results in a couple of concepts missing that we did intend to be included into the game. One of these is the door puzzle for example, which is explained above.

### G.R.L.D.
Your clumsy robot companion. He used to be the assistant to the scientist in the lab, but is now a little lost without him. Though despite everything, he knows the lab very well and when he finds the two players in his lab, he is more than happy to assist them to get out of there as quick as possible
