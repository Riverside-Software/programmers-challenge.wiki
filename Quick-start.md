> For people who never read docs, but are still stuck at some point...

## Quick start

Download [template ABL program](https://raw.githubusercontent.com/Riverside-Software/programmers-challenge/master/othello.p), open it in your favorite ABL code editor, then search for `TODO`

Implementation of the `CalculateMove` procedure will require you to read the board, and probably to store it in your own data structure. This method will give you the first row of the board.
```
poBoardState:GetJsonArray("Rows"):GetCharacter(1)
```
Result could be `***0100*`. Stars are empty tiles, 0 are white and 1 are black (or the opposite, who cares).

Make sure that your `CalculateMove` procedure always return a valid move. Invalid moves disqualify the player.

## Testing

Start the [[AdminClient]], log in, and create a new game and open it.

Then start two OpenEdge procedures running the othello.p procedure. Something like:
```
prowin -b -p othello.p -param Player1 -clientlog Player1.log
prowin -b -p othello.p -param Player2 -clientlog Player2.log
```

Move the players from the left panel to the right panel:
[[move.png]]

Select the 8x8 map, then click on Start Game.
The game will then start when you click on Resume Game.