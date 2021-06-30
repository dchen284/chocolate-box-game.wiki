# Idea 1: TileConnect
![TileConnect](https://i.imgur.com/uE5BgDO.png)

### Description
TileConnect is a single-player game, with the goal to score the most Points.  In each game, a 5x5 board is generated, with 2(?) tiles randomly placed initially.  Tiles have a color (red, green, blue) and a number (1, 2, 3, 4).

The player chooses one of the three playable tiles to add to the board.  After placing a tile, a new playable tile is made.  (Or possibly all random tiles for a game are generated at the start.) Rules of placement:
* The new tile must touch an existing tile.
* All tiles orthogonal to the new tile must either be the same number or the same color.

In each game, there will also be 3(?) randomized scoring goals.  For example:
* 5 Points for each blue tile that is 2 spaces away from a green tile.
* 5 Points if there are four or more blue tiles touching each another.

The player can start a new game when no more tiles can be added to the board.

### Questions/Concerns/Comments
* I like that this project allows me to work with a data structure (graph for the game state).
* This project has no CRUD in the base game; how will the scoresheet look like?
* Is this proper scope for the capstone?
* Other possible things to add:
- Save a record of each game played, with a record of each move
- Allow other users to comment on moves made
- Dragging a playable tile into the desired board position (I have not done this before)

<edit on Jun 29:>
MVPs:
1) Game Display and Game Logic
2) Recording Moves in a Game Session (Create, Read, Delete)
3) Favorites Marker for Players (Create, Read, Delete)
4) Comments (Create, Read, Update, Delete)
5) (Bonus) Draggable Tiles
6) (Bonus) Light Mode/Dark Mode Toggle
</edit>