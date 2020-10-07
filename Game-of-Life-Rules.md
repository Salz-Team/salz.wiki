The long awaited rulz:

Every step the following happens:
1. valid players commands are applied to the map
2. the adjusted game of life rules are applied

### Player Commands:

Players Commands come as list of coordinates.
For each player only the first three commands are considered.
A command is valid if the coordinates are within 1 cell of a living cell the player owns
and if the closest enemy cell is at least 30 cells away.
If the coordinates land on an empty square that square is brought to life owned by said player.
If the coordinates land on a cell the player already owns then the cell is killed.


### Adjusted Game of Life Rules:

The rules are as follows:
1. Any live cell with less than 2 live neighbours dies.
2. Any live cell with 2 or 3 live neighbours is unaffected.
3. Any live cell with more than 4 live neighbours dies.
4. Any dead cell with exactly 3 live neighbours becomes a live cell.
   This cell belongs to the player with the most cells adjacent to it.
   If the 3 adjacent cells each are owned by a seperate player then
   the cell belongs to the player with the most cells in general.
   If it is a tie for who has the most cells in general then the cell
   belongs to the player with the lowest player id, that is it belongs
   to the player who joined the game first.


## Notes
The distance metric used here is the [Chebyshev distance](https://en.wikipedia.org/wiki/Chebyshev_distance)