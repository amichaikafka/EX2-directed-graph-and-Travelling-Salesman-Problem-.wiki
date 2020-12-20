# Welcome to the EX2- wiki!
# Catch the pokemon
The goal of the game is to illustrate the algorithms that implemented in WGraph_Algo and DWGraph_DS classes via a game, the game is very simple there is a graph on the graph there are pokemons which you have to catch. How do you do that? you have the control on the agents using the algorithms from WGraph_Algo 
class you need to give the best way for each agent to catch them all ;)
**In the wiki page i will show:**
* How to open the game.
* How to choose a game level.
* How to login in the game.
* What algorithms i used to choose the next destination for each agent and how i did that.
* Documentation of my result in every level of the game, using the algorithms which i mentioned above.   
* How to save the game.
## Open the game
There are two way to open the game, via the terminal and via a jar file (double click).
### Via terminal
First make sure you found in Ex2test folder and then type: java -jar Ex2.jar your_id(for login) leve as you can see in the screenshot:
![](https://raw.githubusercontent.com/amichaikafka/EX2-/cf4bb918c80dc03c8ccc5a4f7523601c204689ee/resources/terminal1.png)
 ### Via jar file
1. First make sure you found in Ex2test folder and then double click on Ex2.jar:
![](https://raw.githubusercontent.com/amichaikafka/EX2-/cf4bb918c80dc03c8ccc5a4f7523601c204689ee/resources/viajar.png)

2. Press start game
![](https://github.com/amichaikafka/EX2-/blob/main/resources/openjar.jpg)

3.Choose level number:
![](https://github.com/amichaikafka/EX2-/blob/main/resources/viajarlevel.jpg)

4.Insert your id: (login)
![](https://github.com/amichaikafka/EX2-/blob/main/resources/viajarid.jpg)

## The game:
In the game there are few type of icon each represent something else:

* agent:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/Poke_Ball.png) 

* pokemon:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/dragon.png)

* pokemon type -1:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/pika3.png)

* vertex:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/vertex.png)

* The game itself:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/thegame.jpg) 
## Finishing the game
After the game time is end you will get your score, to save it just press on the save button:
![](https://github.com/amichaikafka/EX2-/blob/main/resources/finshgame.jpg)  

Enter your name:
![](https://github.com/amichaikafka/EX2-/blob/main/resources/savegame.jpg)

The score will be in a text file in the Ex2test folder:
![](https://github.com/amichaikafka/EX2-/blob/main/resources/saveprofe.jpg)

# Game algorithm
There are two part of the game algorithm: before the game and while the game run.
## Before the game:
An important think was to place the agent in the right place before the game start.
So i created a priority queue with pokemon which sorted by the pokemon's value in order to get the agent next to the higher value pokemon:
      
    

