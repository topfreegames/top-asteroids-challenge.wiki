[Ver página em portugues / View page in portuguese](Home)

* Due date was postponed to May 2nd.

* There will be an extra friendly match at April 27th with all the bots sent until then. This will you’ll see how your algorithm perform beforehand against others, giving you the chance to improve it. 

* To enroll in the friendly match all you have to do is send your bot to  challenge@tfgco.com until 12:00 pm of April 27th.

* Friendly matches will be recorded and sent only to those who participate in them.

* You don’t need to participante on the friendly match to compete in the main challenge.

* ** SCORING METHOD CHANGED! Check the “Scoring Method” section below and download the new updated player version. **

## Table of Contents
1. [Table of Contents]()
2. [About Top Asteroids]()
3. [Gameplay]()
4. [Championship]()
5. [How to compete]()
6. [Rules]()
7. [Gameplay Guide]()
8. [Technical Guide]()
9. [Python Instructions]()
10. [Java Instructions]()
11. [C++ Instructions]()
12. [Built-ins]()
13. [How to submit your bot]()
14. [Scoring Method]()
15. [Awards]()
16. [Contact]()


## About Top Asteroids

[![Video de Divulgação](http://img.youtube.com/vi/v6_QOcy6lmM/0.jpg)](https://www.youtube.com/watch?v=LRMhr9bu7jQ "Video de Divulgação")

Top Asteroids is Bots’ challenge (or AIs) hosted by pela TFG, in which the goal is to code the best AI bot to compete against others in an Asteroids-like arena.

The game is a multiplayer and competitive version of the classic Asteroids game.

The repo with the starting pack for each contestant is here: https://github.com/topfreegames/top-asteroids-challenge

The starting pack includes all exec files for Windows, OSX and Linex. In the “Bots” folder you’ll get templates to code your own bots.
Gameplay


The winner AI will be the one that gets the most accumulated points in a series of matches. Points are obtained when you destroy another ship, and you’ll lose them if you die crashing at an asteroid. Further details can be seen in the “Scoring Method” chapter.

## Championship

A championship will take placê and it’ll award the best players with iPads. Each player must send one - and only one - bot to compete against others, in a qualifying system.

Players will be splitted in groups with up to 8 competidores each, and at least 5 matches per group will take place to decide who’ll progress to the next round.

Each round, the winners of the last round will compete against each other, following the qualifying system until a winner is found.

## How to compete

* Enroll in the competition through the link: www.tfgco.com/challenge

* Watch this repo to receive news and updates

* Git clone this starting pack or download this zip file that contains the most up to date version. Pay attention as there’ll may be updates to the package.

* Read the Gameplay Instructions below. Code your bot using the interface and templates given in the starting pack. Use the game to test it.

* Submit your bot through the email challenge@tfgco.com until 02/05/2016 at 11:59pm.

* Pay close attention to the limit date and all the rules.


## Rules

* Each contestant may choose one of the three programming languages given in the starting pack (Python, Java or C++)
* Each contestant may include new source codes if he/she judges necessary
* To compete, each contestant must send all source cores needed to compile his bot along with detailed instructions on how to do it, until the due date

**The contestant will be disqualified if his bot:**
* Takes longer than 30 ticks to answer
* Causes leaks or exceeds memory limit (max 50mb)
* Uses more than 2 threads (main thread plus one)
* Hammer’s the flow of the matches due to crashes or hangs
* Read or write files
* Manipulates processes’ priorities
* Utilizes any kind of conection other than the given interface
* Teams with other bots
* Has unreadable or encrypted code
* Utilizes bad faith to get any kind of advantage

## Gameplay Guide

The ship control is made through thrusters. The Main Thruster is the most powerfull one, and it send the ship forward or backwards. The Side Thrusters are used to rotate the ship or to send it sideways when activated in a single direction.

The ship’s cannon shoots only forward. It has 3 charging levels, each one more powerful than the latter - although the more powerful it is, the longer it takes to charge it.

## Global constants

The ship’s movement should be considered inertial, frictionless and with perfectly elastic collisions. The gameplay global constants are in the table below:


Attribute | Value |
----------|-------|
Update Interval | 0.05 s |
Ship Mass | 1 kg |
Main Thruster Force | 30kg*m/s2 |
Side Thrusters Force (each) | 15 kg*m/s2 |
Side Thruster Offset | 2 m |
Laser charge time per Slot | 0.5 s |
Laser Speed Charge 1 | 25 m/s |
Laser Speed Charge 2 | 50 m/s |
Laser Speed Charge 3 | 75 m/s |
Laser Lifetime | 3 s |
Meteor Speed After Split | 8 m/s |
Meteor Masses | 9 kg, 3 kg, 1 kg |
Meteor Radius | 4 m, 2 m, 1 m |

## Technical Guide  

In the starting package you’ll find the interfaces for the bots in three differente programming languages: Python, Java and C++. The contestant may choose that one that best sutis her.

The following entities have similar representations in the 3 programming languages interfaces:

**GameState**
Contains the matche’s current state.

Attribute | Type | Description |
----------|------|-------------|
GameState.timestep | float | Fixed interval between cycles / ticks of the game (in seconds) 
GameState.tick | int | Current game cycle. May jump more than an unity between “gets” if the bot takes too long to respond 
GameState.arenaRadius | float | Arena’s radius 
GameState.ships | mapa/dict uid:Ship | Dictionary with all active and present ships in the game 
GameState.rocks | mapa/dict uid:Rock | Dictionary with all active and present rocks in the game 
GameState.lasers | mapa/dict uid:Laser | Dictionary with all active and present lasers in the game 

[Method] GameState.log(String msg)	
Send a debug/log message to be shown within the game 

**GameObject**
Contains attributes common to all physical bodies of the game

Attribute | Type | Description |
----------|------|-------------|
GameObject.uid	| int	| Body's unique identifier
GameObject.posx	| float	| Body’s position - x coordinate
GameObject.posy	| float	| Body’s position - y coordinate
GameObject.velx	| float	 | Body’s speed (per second) - x coordinate 
GameObject.vely	 | float |	Body’s speed (per second) - y coordinate 
GameObject.radius | float |	Body’s radius 

**Ship : GameObject Inherited attributes from GameObject and the below:**

Attribute | Type | Description |
----------|------|-------------|
Ship.ang |	float |	Direction which the ship’s front is facing 
Ship.velang |	float |	Ship’s angular speed (per second) 
Ship.charge |	float |	Laser’s loaded strenght
Ship.score |	int |	Kill score 

**Rock : GameObject only attributes inherited from GameObject**

**Laser : GameObject attributes inherited from GameObject and the below:**

Attribute | Type | Description |
----------|------|-------------|
Laser.lifetime |	float |	Time remaining for a laser shot to fade (in seconds) 
Laser.owner |	int |	Uid from the ship that shot the laser 

**Action : Specifies the actions that should be executed by the bot in the next tick**

Attribute | Type | Description |
----------|------|-------------|
Action.thrust	| float |	[-1, 1]	Main thrust - send the ship forward or backwards 
Action.sideThrustFront |	float |	[-1, 1]	Front side thrust - sends the front of the ship to the left or to the right. 
Action.sideThrustBack |	float |	[-1, 1]	Back side thrust - sends the back of the ship to the left or to the right. 
Action.shoot |	int |	[0, 3]	Commands the ship’s laser gun. 0 = load, N = shoots with N strenght. 

## Python Instructions

Use the source coude located at "Bots/python/stupid_bot.py” as a template to implement your bot.

It’s allowed to change the source code “bot_interface.py” if you think it’s necessary.

Overall the BotBase class must be estendeu and the methode Process(GameState) implemented. Information referring to the ship are found in the object itself. The method should return an Action.

To install the bot, execute the game and through the menu “Install New Bot”, configure the “python” command with the following argument: "-u ./path/to/script.py"

ATTENTION: The interface uses the pipes std:in, std:out and std:err pires to establish the communication. Hence, any calls that use them may cause errors (puts, System.out, etc).

Use the GameState.log(message) to show log messages inside the game. All generated logs can be seen in the “Logs” folder.

## Java Instructions

Use the project (from the Eclipse IDE) located at "Bots/java/JavaBot” as a template to implement your bot.

It’s permitem to change the "bot_interface” package if you think it’s necessary.

Overall the BotBase class must be estendeu and the methode Process(GameState) implemented. Information referring to the ship are found in the object itself. The method should return an Action.Para compilar, gere um "Jar Executável" com sua classe bot.

To install the bot, execute the game and through the menu “Install New Bot”, configure the “java” command with the following argument: “-jar ./path/to/jar.jar"

ATTENTION: The interface uses the pipes std:in, std:out and std:err pires to establish the communication. Hence, any calls that use them may cause errors (puts, System.out, etc).

Use the GameState.log(message) to show log messages inside the game. All generated logs can be seen in the “Logs” folder.

## C++ Instructions
The sources to use in the compilation are found at "Bots/cpp/StupidBot/StupidBot”. Use your favourite IDE to mount the project.

It’s permitem to change the sources “bot_interface.x” and “BotBase.x” if you think it’s necessary.

Overall the BotBase class must be extended and the method “Process()” implemented. Informations regarding the ship are found in the *myShip attribute.

To configure the action, use the “thrust”, “sideThrustFront”, “sideThrustBack” and “shoot” attributes.

Don’t forget to make the needed changes in the main.cpp to load your class prior to compilation.

To install the bot, execute the game, and through the “Install New Bot”, menu configure the parameter with the command “./path/to/executable"

ATTENTION: The interface uses the pipes std:in, std:out and std:err pires to establish the communication. Hence, any calls that use them may cause errors (puts, System.out, etc).

Use GameState->log(message) to show log messages within the match. All generated logs can be seen in the “Logs” folder.
Built-ins


In addition to the interfaces and templates to program your bot, we also have 3 built-in AIs so you can test your algorithms.

Easy: aims at the closer adversary and shoots.
Average: same as easy, but also diverts from threats.
“Human bot”: allows the human spectator to control it with AWSD+Space.

## How to submit your bot

Submit your bot to the challenge by sending it to the email  challenge@tfgco.com attaching all source codes necessary to run and/or compile it, sending along the compilation instructions until May 2nd.

We’ll only accept one bot per contestant, so test your bot to exhaustion before sending it to us. We’ll only consider your last sent email.

## Scoring method

**Rounds scoring**

A round consists of a series of matches (at least 5) with a fixed and defined group of bots. Each match lasts until there’s only one bot alive, or time runs out.

The ranks are established by the end of the series of matches, and it follows the scores counting. Points are accumulated through matches following the rules below:
+1 point : destroying a ship with a shot you fired.
+1 point : per enemy ship destroyed by an asteroid
-1 Ponto : being shot down by an enemy
-N Pontos : being destroyed by an asteroid, where N is the number of ships that are still alive.

**Challenge scoring**

Contestants  will be devided into groups which will for a bracket system tournament. Each round of matches, the better half in each bracket will join to form the following round.

At each bracket/group, at least 5 matches will take place to rank the better half of the group to go on.

## Awards

We’ll award the best bots with one iPad each. The exact number will be defined once the matches start.

Also, we want to meet all of you who enter the Challenge! The main goal is actually to find out who’s out there and want to make awesome games. We’re always after talented people that want to make the best games of the world, and TFG is the best place for you to do this!