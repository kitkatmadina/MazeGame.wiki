# Functions to be implemented
## start_game()
### Description
The start_game() function takes a reference to an istream object as an argument and is called in the main. The purpose of this function is to create players and set them up in the maze. This function is declared in MazeGame.h as a member function of the class MazeGame and is defined in MazeGame.cpp. 
### Implementation
`void MazeGame::start_game(istream & is)
{  // implement this function
  for (int i = 0; i < maze.get_tiles().size(); i++) { // for each row in the maze
	  for (int j = 0; j < maze.get_tiles()[i].size(); j++) { // for each tile in row
		if (maze.get_tiles()[i][j]->tile_char == 'S'){// if its a starting tile 
			Position pos = Position(i,j);
			MazePlayer* player = new MazePlayer(pos);
			this ->players.push_back(player);
		}
	}
  }
  print_maze();
  update_loop(is);
}`

## update_loop()
### Description
The update_loop() function takes a reference to an istream object as an argument and is initially called in the function start_game() and called again recursively. The purpose of this function is to allow for gameplay; that is, this function will take input from the user to move a player, provide conditions for whether the player can move to the given position, and provide conditions for a player to win and the program to terminate. This function will also print the maze onto the shell and save the maze onto the output file. This function is declared in MazeGame.h as a member function of the MazeGame class and is defined in MazeGame.cpp.
### Implementation
`void MazeGame::update_loop(istream & is)
{
  bool again = true;
  int pnum = 0; // player's number
  for(auto player : players) {
    pnum++;
	cout << "player " << pnum << " position: " << player->get_position()<<endl;
	save_out << player->get_position()<<endl;
	save_out << "Move #: " << player->move_number() <<endl;
	string s;
	cin >> s;
	if (maze.can_move_to_tile(player->take_turn(s))==true) {
		player->set_position(player->take_turn(s));
		if (maze.is_tile_end(player->get_position())==true) {
			again = false;
			cout << "Player " << pnum << " won!" << endl;
			return;
		}
	}
	else if (maze.can_move_to_tile(player->take_turn(s)) == false) {
		while (maze.can_move_to_tile(player->take_turn(s)) == false) {
			cout << "Oops! You cannot move in this direction! Please try again." << endl;
			cin >> s;
		}
		if (maze.can_move_to_tile(player->take_turn(s)) == true) {
			player->set_position(player->take_turn(s));
			if (maze.is_tile_end(player->get_position()) == true) {
				again = false;
				cout << "Player " << pnum << " won!" << endl;
				return;
			}
		}
	}
	
	print_maze();
  }
  update_loop(is);
}`

## can_move_to_tile()
### Description
This function takes a Position class object as an argument and returns True of False to whether that player is able to move to that position. It is called in the function update_loop. It is declared as a member function of the class Maze and defined in Maze.cpp. This function utilizes the try_walk() boolean member function of the Tile class to determine its return. 
### Implementation
`bool Maze::can_move_to_tile(Position pos)
{
  // implement this function
  if (pos.row >= 0 && pos.col >= 0 && pos.row < get_tiles().size() && pos.col < get_tiles()[0].size()) {
	  if (get_tiles()[pos.row][pos.col]->try_walk())
		  return true;
  }
  else {
	  return false;
  }
}`

# Overloaded Operator 
## istream operator >> 
### Description
The >> operator is overloaded so that it can be used for the Tile class. This overloading is done in Tile.cpp and called in Maze.cpp. It is used in order to create Tile objects from the input text file.
### Implementation
`istream & operator >> (istream &in,  Tile *&t)
{
  // implement this function
  switch (in.get()) {
  case 'W': t = new WallTile(); break;
  case 'S': t = new StartingTile(); break;
  case 'X': t = new EmptyTile(); break;
  case 'E': t = new EndingTile(); break;
  case ' ': break;
  }
}
`