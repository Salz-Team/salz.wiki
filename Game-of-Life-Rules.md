The long awaited rulz:

Every step the following happens:
1. valid players commands are applied to the map
2. the adjusted game of life rules are applied

**Player Commands:**

Players Commands come as list of coordinates.
Only the first three are considered.
A command is valid if the coordinates are within 1 cell of a cell the player owns
and if the closest enemy cell is at least 30 cells away.
If the coordinates land on an empty square that square is brought to life owned by said player.
If the coordinates land on a cell the player already owns then the cell is killed.


**Adjusted Game of Life Rules:**

The only additional rule to the game of life is the rule determining who owns newly created cells.
A new cell is created if it has 3 live neighbours, if one player owns a majority of the neighbours then
he owns the new cell. The only other condition is when 3 players are around the to be created cell, in
this case give it to the player with the most number of cells.