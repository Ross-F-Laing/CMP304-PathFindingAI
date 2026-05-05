A pathfinding genetic AI.

This Project was made in Unity and used as a prototype for a maze pathfinding AI.

The system uses a genetic algorithm to learn and evolve the way it pathfinds. The implications for this
are for a unique pathfinding system that could be trained to then be deployed on different types of units
in a game. Obviously not to be ran in real time but to create a different AI that will still be randomized
without human input.

The agents are simply able to detect if a wall is within a tile on a given direction (north, east, south west)
they then use this to pathfind. The directions the AI chooses to travel given this information is random and
left to the control of the genetic algorithm.

The program tracks the area explored by using nodes placed around the maze. This is used to determine the
"most successful" agents. part of the pathfinding is then carried to the next generation.

There are random mutations able to occur in each generation. Upon testing one result after 1690 generations
spiked to a substantially larger amount of nodes collected (~10%), this then became the new baseline going forward
and was a result of a random mutation in that generation.

The project successfully created a genetic pathfinding AI, however it can still be improved. In the future
I would like to add more capabilities to the agents and provide other incentives in their pathfinding which
could lead to better variance generation to generation.