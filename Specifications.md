# Context
This project is part of the algorithm course at [HE-Arc](https://he-arc.ch). We were asked to develop a small project applying an algorithm seen in course.

# Features
I choosed to create a small pathfinder for the game Elite Dangerous. The main goal is to be able to find the best path between two systems. Is considered best path the one with fewest jumps between star systems.

* Algorithm used: A-Star
* Data structure used: Queue and MinHeap

# Limitations
* Given the size of the galaxy in Elite Dangerous, the scope of the project will limitate to the human bubble (systems with population > 0)
* Given the unavailability of public bodies data due to it's size, we can't handle fuel management.

Given those two limitations, it's pretty obvious that the goal is not to be used in-game as the game is just a contextual scenario for this project.