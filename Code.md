# Functions to be implemented
## start_game()
### Description
The start_game() function takes a reference to an istream object as an argument and is called in the main. The purpose of this function is to create players and set them up in the maze. This function is declared in MazeGame.h as a member function of the class MazeGame and is defined in MazeGame.cpp. 
### Implementation

## update_loop()
### Description
The update_loop() function takes a reference to an istream object as an argument and is initially called in the function start_game() and called again recursively. The purpose of this function is to allow for gameplay; that is, this function will take input from the user to move a player, provide conditions for whether the player can move to the given position, and provide conditions for a player to win and the program to terminate. This function will also print the maze onto the shell and save the maze onto the output file. This function is declared in MazeGame.h as a member function of the MazeGame class and is defined in MazeGame.cpp.
### Implementation

## can_move_to_tile()
### Description
This function takes a Position class object as an argument and returns True of False to whether that player is able to move to that position. It is called in the function update_loop. It is declared as a member function of the class Maze and defined in Maze.cpp. This function utilizes the try_walk() boolean member function of the Tile class to determine its return. 
### Implementation

# Overloaded Operator 
## istream operator >> 
### Description
The >> operator is overloaded so that it can be used for the Tile class. This overloading is done in Tile.cpp and called in Maze.cpp. It is used in order to create Tile objects from the input text file.
### Implementation