## Requirements
**_Python_ ^2.7, ~3**

## Install and Import
**Install the library using pip in Bash:**
```
pip3 install git+https://github.com/DanielMiao1/PyChess
```
**Import the library in Python:**
```py
import chess
```
## Basic Features
**See the Features wiki section for a list of features**

### Creating a new game
```py
>>> game = chess.Game()
```
To load a custom FEN, use the fen argument:
```py
>>> game = chess.Game(fen="fen text")
```
Or, use the `loadFEN` function to load a FEN after the game is initialized:
```py
>>> game.loadFEN("fen text")
```
### Printing the board
To generate a string board, use the `visualized()` function:
```py
>>> print(game.visualized())
---------------------------------
| ♜ | ♞ | ♝ | ♛ | ♚ | ♝ | ♞ | ♜ |
---------------------------------
| ♟ | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
| ♙ | ♙ | ♙ | ♙ | ♙ | ♙ | ♙ | ♙ |
---------------------------------
| ♖ | ♘ | ♗ | ♕ | ♔ | ♗ | ♘ | ♖ |
---------------------------------
```
