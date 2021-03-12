### There are two part of the game algorithm: before the game and while the game  is running.

## Before the game:

An important think was to place the agent in the right place before the game start.
So i created a priority queue with pokemon which sorted by the pokemon's value in order to get the agent next to the higher value pokemon:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/queupok.jpg) 
    
Then i update each pokemon location on the graph (the edge he found on)

![](https://github.com/amichaikafka/EX2-/blob/main/resources/pok_loc.png) 

 Pull the pokemons from the queue and place the agents next to them, using addAgent(dest) which place the agent at dest node.

![](https://github.com/amichaikafka/EX2-/blob/main/resources/agentplace.png)  

## While the game  is running:
First i call to the function moveagent which in charge for choosing  the available agent (agent available iff his nextNode==-1) ,call to game.move() which promote the game actually and choosing the next destination for each agent using nextNode function (i'll explain more),if there is no available agent the Thread will sleep for 20 mili second.
 
![](https://github.com/amichaikafka/EX2-/blob/main/resources/moveagent.jpg)
   
moveagent calls to the function nextNode which first of all updates the location of each pokemon:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/initpoke.jpg)
  
Then compute the closest and high value available pokemon, to check if pokemon available i use the function can_he_go() that get the pokemon and agentID
then check if there is other agent who already goes to the edge that this pokemon found on if so return false, if no one else goes or just this agent already goes there return true, the function using hashmap which i added to the arena that contain all the agent and what their edge target:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/canhego.jpg) 

After we have the way to check only available pokemon the function choose the next pokemon target according to the next calculation:
sortestpathdist(to the pokemon)/agent's speed/pokemon's value (using shortestpathdist function from DWgraph_Algo )
and the choose the pokemon who gets the lowest result form this calculation.

![](https://github.com/amichaikafka/EX2-/blob/main/resources/choosedest.jpg)  
      
Then set the pokemon target of this agent using set_curr_fruit(),which set the pokemon that this agent goes and set next edge he goes using i_am_going() function(update the hash map which i mentioned above for can_he_go()):

![](https://github.com/amichaikafka/EX2-/blob/main/resources/iamgoing.jpg) 
 
Compute the actual path for this agent ( using shortestpath function from DWgraph_Algo) then give to the agent the second node from the list as a nextnode (we dont want him to stay in the same place):

![](https://github.com/amichaikafka/EX2-/blob/main/resources/pathlist.jpg)

Repeat these steps over and over until the game is over.
 
###  Documentation of my result in every level of the game, using the algorithms which i mentioned above.
![](https://github.com/amichaikafka/EX2-/blob/main/resources/scores.jpg)  




There are two part of the game algorithm: before the game and while the game  is running.

## Before the game:

An important think was to place the agent in the right place before the game start.
So i created a priority queue with pokemon which sorted by the pokemon's value in order to get the agent next to the higher value pokemon:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/queupok.jpg) 
    
Then i update each pokemon location on the graph (the edge he found on)

![](https://github.com/amichaikafka/EX2-/blob/main/resources/pok_loc.png) 

 Pull the pokemons from the queue and place the agents next to them, using addAgent(dest) which place the agent at dest node.

![](https://github.com/amichaikafka/EX2-/blob/main/resources/agentplace.png)  

## While the game  is running:
First i call to the function moveagent which in charge for choosing  the available agent (agent available iff his nextNode==-1) ,call to game.move() which promote the game actually and choosing the next destination for each agent using nextNode function (i'll explain more),if there is no available agent the Thread will sleep for 20 mili second.
 
![](https://github.com/amichaikafka/EX2-/blob/main/resources/moveagent.jpg)
   
moveagent calls to the function nextNode which first of all updates the location of each pokemon:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/initpoke.jpg)
  
Then compute the closest and high value available pokemon, to check if pokemon available i use the function can_he_go() that get the pokemon and agentID
then check if there is other agent who already goes to the edge that this pokemon found on if so return false, if no one else goes or just this agent already goes there return true, the function using hashmap which i added to the arena that contain all the agent and what their edge target:

![](https://github.com/amichaikafka/EX2-/blob/main/resources/canhego.jpg) 

After we have the way to check only available pokemon the function choose the next pokemon target according to the next calculation:
sortestpathdist(to the pokemon)/agent's speed/pokemon's value (using shortestpathdist function from DWgraph_Algo )
and the choose the pokemon who gets the lowest result form this calculation.

![](https://github.com/amichaikafka/EX2-/blob/main/resources/choosedest.jpg)  
      
Then set the pokemon target of this agent using set_curr_fruit(),which set the pokemon that this agent goes and set next edge he goes using i_am_going() function(update the hash map which i mentioned above for can_he_go()):

![](https://github.com/amichaikafka/EX2-/blob/main/resources/iamgoing.jpg) 
 
Compute the actual path for this agent ( using shortestpath function from DWgraph_Algo) then give to the agent the second node from the list as a nextnode (we dont want him to stay in the same place):

![](https://github.com/amichaikafka/EX2-/blob/main/resources/pathlist.jpg)

Repeat these steps over and over until the game is over.
 
###  Documentation of my result in every level of the game, using the algorithms which i mentioned above.
![](https://github.com/amichaikafka/EX2-/blob/main/resources/scores.jpg)  



