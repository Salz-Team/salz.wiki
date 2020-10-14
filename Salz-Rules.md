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
2. Any live cell with 2 or 3 live neighbours is lives on.
3. Any live cell with more than or equal to 4 live neighbours dies.
4. Any dead cell with exactly 3 live neighbours becomes a live cell.
   This cell belongs to the player with the most cells adjacent to it.
   If the 3 adjacent cells each are owned by 2 different players, then
   the cell belongs to the player with more cells.
   If the 3 adjacent cells each belong to 3 different players, then the
   one-cell ring around that neighbourhood is checked. If the tie
   persists, then the next ring is checked. This occurs until the 5th
   ring away from the origin cell, in which case the ownership will be
   given to the oldest player.


## Notes
The distance metric used here is the [Chebyshev distance](https://en.wikipedia.org/wiki/Chebyshev_distance)