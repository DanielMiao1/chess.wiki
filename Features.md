### `chess.Game( )`
```
chess.Game(
  raise_errors: bool = True,
  fen: str = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1",
  evaluate_openings: bool = False
)
```
The main Game class
```py
import chess
game = chess.Game()
print(game)
```
Output:
```
Chess Game with FEN rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w - - 0 1
```
#### `chess.Game.visualized()`
```
chess.Game.visualized(
  print_result: bool = False,
  use_unicode: bool = True,
  empty_squares: str = " ",
  separators: bool = True
) -> str
```
Returns a string representation of the board
```py
import chess
game = chess.Game()
print(game.visualized())
```
Output:
```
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
```py
import chess
game = chess.Game()
print(game.visualized(False))  # Return letters instead of symbols
```
Output:
```
-----------------------------------------
| BR | BN | BB | BQ | BK | BB | BN | BR |
-----------------------------------------
| BP | BP | BP | BP | BP | BP | BP | BP |
-----------------------------------------
|    |    |    |    |    |    |    |    |
-----------------------------------------
|    |    |    |    |    |    |    |    |
-----------------------------------------
|    |    |    |    |    |    |    |    |
-----------------------------------------
|    |    |    |    |    |    |    |    |
-----------------------------------------
| WP | WP | WP | WP | WP | WP | WP | WP |
-----------------------------------------
| WR | WN | WB | WQ | WK | WB | WN | WR |
-----------------------------------------
```
```py
import chess
game = chess.Game()
print(game.visualized(empty_squares=":"))  # Use a ':' for empty squares
```
Output:
```
---------------------------------
| ♜ | ♞ | ♝ | ♛ | ♚ | ♝ | ♞ | ♜ |
---------------------------------
| ♟ | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ |
---------------------------------
| : | : | : | : | : | : | : | : |
---------------------------------
| : | : | : | : | : | : | : | : |
---------------------------------
| : | : | : | : | : | : | : | : |
---------------------------------
| : | : | : | : | : | : | : | : |
---------------------------------
| ♙ | ♙ | ♙ | ♙ | ♙ | ♙ | ♙ | ♙ |
---------------------------------
| ♖ | ♘ | ♗ | ♕ | ♔ | ♗ | ♘ | ♖ |
---------------------------------
```
```py
import chess
game = chess.Game()
print(game.visualized(separators=False))  # Do not print separators
```
Output:
```
♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜
♟ ♟ ♟ ♟ ♟ ♟ ♟ ♟
               
               
               
               
♙ ♙ ♙ ♙ ♙ ♙ ♙ ♙
♖ ♘ ♗ ♕ ♔ ♗ ♘ ♖
```

#### `chess.Game.move()`
```
chess.Game.move(
  move: str,
  evaluate_checks: bool = True,
  evaluate_opening: bool = True,
  evaluate_move_checks: bool = True
) -> enums.Move | False
```
Makes a move
```py
import chess
game = chess.Game()
game.move("e4")  # Make a move
print(game.visualized())  # Print the board
# Make some more moves
game.move("e5")
game.move("Nf3")
game.move("Nc6")
game.move("Bb5")
print(game.visualized())  # Print the board
```
Output:
```
---------------------------------
| ♜ | ♞ | ♝ | ♛ | ♚ | ♝ | ♞ | ♜ |
---------------------------------
| ♟ | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   |   |   | ♙ |   |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
| ♙ | ♙ | ♙ | ♙ |   | ♙ | ♙ | ♙ |
---------------------------------
| ♖ | ♘ | ♗ | ♕ | ♔ | ♗ | ♘ | ♖ |
---------------------------------
---------------------------------
| ♜ |   | ♝ | ♛ | ♚ | ♝ | ♞ | ♜ |
---------------------------------
| ♟ | ♟ | ♟ | ♟ |   | ♟ | ♟ | ♟ |
---------------------------------
|   |   | ♞ |   |   |   |   |   |
---------------------------------
|   | ♗ |   |   | ♟ |   |   |   |
---------------------------------
|   |   |   |   | ♙ |   |   |   |
---------------------------------
|   |   |   |   |   | ♘ |   |   |
---------------------------------
| ♙ | ♙ | ♙ | ♙ |   | ♙ | ♙ | ♙ |
---------------------------------
| ♖ | ♘ | ♗ | ♕ | ♔ |   |   | ♖ |
---------------------------------
```
#### `chess.Game.legal_moves()`
```
chess.Game.legal_moves(
  show_data: bool = False,
  color: enums.Color = enums.Color.current,
  evaluate_checks: bool = True,
  piece_type: Iterable | enums.Piece = ["pawn", "knight", "bishop", "rook", "queen", "king"]
) -> list`
Returns all legal moves as a `str` if the `show_data` parameter is `False`, otherwise returns `enums.Move` objects with more details
```py
import chess
game = chess.Game()
print(game.legal_moves())  # Print the legal moves (without details)
print(game.legal_moves(show_data=True))  # Print the enums.Move objects
```
Output:
```
['a3', 'a4', 'b3', 'b4', 'c3', 'c4', 'd3', 'd4', 'e3', 'e4', 'f3', 'f4', 'g3', 'g4', 'h3', 'h4', 'Na3', 'Nc3', 'Nf3', 'Nh3']
[a3, a4, b3, b4, c3, c4, d3, d4, e3, e4, f3, f4, g3, g4, h3, h4, Na3, Nc3, Nf3, Nh3]
```
#### `chess.Game.pieceAt()`
```
chess.Game.pieceAt(
  coordinate: str
) -> None | Piece
```
Returns the piece at `coordinate` if one is found, otherwise returns None
```py
import chess
game = chess.Game()
print(game.pieceAt("e2"))  # Prints the piece at e2
```
Output:
```
White pawn at e2 from <chess.Game object at 0x10171c400>
```
#### `chess.Game.attackers()`
```
chess.Game.attackers(
  coordinate: str,
  color: enums.Color
) -> list
```
Gets the attackers (Piece() objects) of `coordinate` and of color `color`
```py
import chess
game = chess.Game()
print(game.attackers("e3", "white"))
```
Output:
```
[<chess.Piece object at 0x1097d1b80>, <chess.Piece object at 0x1097d1c40>]
```
#### `chess.Game.takeback()`
```
chess.Game.takeback() -> None
```
Takes back one move
```py
import chess
game = chess.Game()
# Make some moves (The King's Gambit Accepted: Bishop's Gambit)
game.move("e4")
game.move("e5")
game.move("f4")
game.move("exf4")
game.move("Bc4")
print(game.visualized())  # Print the board
game.takeback()  # Take back Bc4
print(game.visualized())  # Print the new board
```
Output:
```
---------------------------------
| ♜ | ♞ | ♝ | ♛ | ♚ | ♝ | ♞ | ♜ |
---------------------------------
| ♟ | ♟ | ♟ | ♟ |   | ♟ | ♟ | ♟ |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   | ♗ |   | ♙ | ♟ |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
| ♙ | ♙ | ♙ | ♙ |   |   | ♙ | ♙ |
---------------------------------
| ♖ | ♘ | ♗ | ♕ | ♔ |   | ♘ | ♖ |
---------------------------------
---------------------------------
| ♜ | ♞ | ♝ | ♛ | ♚ | ♝ | ♞ | ♜ |
---------------------------------
| ♟ | ♟ | ♟ | ♟ |   | ♟ | ♟ | ♟ |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
|   |   |   |   | ♙ | ♟ |   |   |
---------------------------------
|   |   |   |   |   |   |   |   |
---------------------------------
| ♙ | ♙ | ♙ | ♙ |   |   | ♙ | ♙ |
---------------------------------
| ♖ | ♘ | ♗ | ♕ | ♔ | ♗ | ♘ | ♖ |
---------------------------------
```
#### `chess.Game.materialDifference()`
```
chess.Game.materialDifference() -> int
```
Returns the material difference. Positive values indicate white has more material, while negative values indicate black has more.
```py
import chess
game = chess.Game()
print(game.materialDifference())  # Print the initial material difference
# Make some moves (The Queen's Gambit Accepted)
game.move("d4")
game.move("d5")
game.move("c4")
game.move("dxc4")  # Capture the white pawn
print(game.materialDifference())  # Print the new material difference
```
Output:
```
0
-1
```
#### `chess.Game.pieceType()`
```
chess.Game.pieceType(
  piece: enums.Piece,
  color: enums.Color = enums.Color.any
) -> list
```
Returns all pieces with type `piece` and color `color`
#### `chess.Game.gamePhase()`
```
chess.Game.gamePhase() -> enums.Phase
```
Returns the current game phase
#### `chess.Game.evaluate()`
```
chess.Game.evaluate() -> float
```
Evaluates the current position
#### `chess.Game.FEN()`
```
chess.Game.FEN() -> str
```
The FEN of the game
```py
import chess
game = chess.Game()
print(game.FEN())  # Print the starting FEN
# Make some moves
game.move("e4")
game.move("c5")
game.move("Nf3")
game.move("g6")
game.move("d4")
game.move("Bg7")
print(game.FEN())  # Print the new FEN
```
Output:
```
rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w - - 0 1
rnbqk1nr/pp1pppbp/6p1/2p5/3PP3/5N2/PPP2PPP/RNBQKB1R w - - 1 4
```
#### `chess.Game.loadFEN()`
```
chess.Game.loadFEN(
  fen: str,
  evaluate_opening: bool = True
) -> bool
```
Rewrites the board with the specified FEN.
```py
import chess
game = chess.Game()
game.loadFEN("r1bqkbnr/ppp2ppp/2n5/4P3/2Pp4/5NP1/PP2PP1P/RNBQKB1R b - - 0 5")  # Load a FEN (The Queen's Gambit Declined: Albin Countergambit, Fianchetto Variation)
print(game.visualized())  # Print the board
```
Output:
```
---------------------------------
| ♜ |   | ♝ | ♛ | ♚ | ♝ | ♞ | ♜ |
---------------------------------
| ♟ | ♟ | ♟ |   |   | ♟ | ♟ | ♟ |
---------------------------------
|   |   | ♞ |   |   |   |   |   |
---------------------------------
|   |   |   |   | ♙ |   |   |   |
---------------------------------
|   |   | ♙ | ♟ |   |   |   |   |
---------------------------------
|   |   |   |   |   | ♘ | ♙ |   |
---------------------------------
| ♙ | ♙ |   |   | ♙ | ♙ |   | ♙ |
---------------------------------
| ♖ | ♘ | ♗ | ♕ | ♔ | ♗ |   | ♖ |
---------------------------------
```
#### `chess.Game.pieces: list`
Raw list of piece objects
```py
import chess
game = chess.Game()
print(game.pieces)
```
Output:
```
[<chess.Piece object at 0x1097c3f70>, <chess.Piece object at 0x1097c3fd0>, <chess.Piece object at 0x1097cc070>, <chess.Piece object at 0x1097cc0d0>, <chess.Piece object at 0x1097cc130>, <chess.Piece object at 0x1097cc190>, <chess.Piece object at 0x1097cc1f0>, <chess.Piece object at 0x1097cc250>, <chess.Piece object at 0x1097cc2b0>, <chess.Piece object at 0x1097cc310>, <chess.Piece object at 0x1097cc370>, <chess.Piece object at 0x1097cc3d0>, <chess.Piece object at 0x1097cc430>, <chess.Piece object at 0x1097cc490>, <chess.Piece object at 0x1097cc4f0>, <chess.Piece object at 0x1097cc550>, <chess.Piece object at 0x1097cc5b0>, <chess.Piece object at 0x1097cc610>, <chess.Piece object at 0x1097cc670>, <chess.Piece object at 0x1097cc6d0>, <chess.Piece object at 0x1097cc730>, <chess.Piece object at 0x1097cc790>, <chess.Piece object at 0x1097cc7f0>, <chess.Piece object at 0x1097cc850>, <chess.Piece object at 0x1097cc8b0>, <chess.Piece object at 0x1097cc910>, <chess.Piece object at 0x1097cc970>, <chess.Piece object at 0x1097cc9d0>, <chess.Piece object at 0x1097cca30>, <chess.Piece object at 0x1097cca90>, <chess.Piece object at 0x1097ccaf0>, <chess.Piece object at 0x1097ccb50>]
```
#### `chess.Game.starting_fen: str`
Value of the FEN parameter when initializing the game, does not change after using loadFEN()
#### `chess.Game.turn: str`
A string representing the turn: "white" or "black"
```py
import chess
game = chess.Game()
print(game.turn)
```
Output:
```
white
```
#### `chess.Game.captured_piece: bool`
If a piece has been captured or not
#### `chess.Game.move_list: str`
A string representing the moves
```py
import chess
game = chess.Game()
# Make some moves
game.move("e4")
game.move("d5")
game.move("exd5")
game.move("Qxd5")
game.move("Nc3")
game.move("Qa5")
print(game.move_list) # Print the move list
```
Output:
```
1. e4 d5 2. exd5 Qxd5 3. Nc3 Qa5
```
#### `chess.Game.raw_move_list: str`
A list of enums.Move objects
#### `chess.Game.opening: str`
A string representing the opening and opening ECO code, updates when a move is made
```py
import chess
game = chess.Game()
# Make some moves
game.move("d4")
game.move("d5")
game.move("c4")
game.move("e6")
game.move("Nc3")
game.move("c6")
game.move("e3")
game.move("f5")
game.move("g4")
print(game.opening)
```
Output:
```
D31 Semi-Slav Defense: Anti-Noteboom, Stonewall Variation, Portisch Gambit
```
#### `chess.Game.in_check: False | enums.Color`
An enums.Color representing the side in check, or False if neither side is in check. The value updates on every move
### `chess.Piece( )`
```
chess.Piece(
  position: str,
  piece_type: enums.Piece, 
  color: enums.Color,
  board: Game
)
```
Piece class
#### `chess.Piece.moves()`
```
chess.Piece.moves(
  show_data: str = False,
  evaluate_checks: bool = True
) -> list
```
Returns the moves of the piece as a `str` if `show_data` is `False`, otherwise returns `enums.Move` objects
```py
import chess
game = chess.Game()
print(game.pieceAt("e2").moves())  # Print the moves of the e2 pawn
```
Output:
```
['e3', 'e4']
```
#### `chess.Piece.position: str`
The position of the piece
```py
import chess
game = chess.Game()
print(game.pieceAt("a2").position)  # Print the position of the a2 pawn
```
Output:
```
a2
```
#### `chess.Piece.piece_type: str`
The type of the piece (e.g. "pawn", "knight"...)
#### `chess.Piece.color: str`
The color of the piece: "white" or "black"
#### `chess.Piece.board: Game`
The board that the piece belongs to
### `enums`
Type enumerations
#### `enums.Color.white: str`
#### `enums.Color.black: str`
#### `enums.Color.current: str`
#### `enums.Color.any: str`
Color enumeration
#### `(static) enums.Color.all()`
```
enums.Color.all() -> list
```
All colors not including current/any
#### `(static) enums.Color.invert()`
```
enums.Color.invert(
  color: enums.Color.white | enums.Color.black
) -> enums.Color.black | enums.Color.white
```
Inverts the given color
```py
from chess import enums
print(enums.Color.invert(enums.Color.white))
```
Output:
```
black
```
#### `enums.Piece.pawn: str`
#### `enums.Piece.knight: str`
#### `enums.Piece.bishop: str`
#### `enums.Piece.rook: str`
#### `enums.Piece.queen: str`
#### `enums.Piece.king: str`
Piece enumerations
#### `(static) enums.Piece.all()`
```
enums.Piece.all() -> list
```
All pieces
#### `(static) enums.Piece.evaluate_piece_position()`
```
enums.Piece.evaluate_piece_position(
  piece: enums.Piece,
  position: str,
  color: enums.Color,
  game_phase: enums.Phase
) -> float
```
#### `enums.Piece.piece_values: dict`
A dictionary mapping pieces to their values
#### `enums.Piece.piece_square_tables: dict`
2d Lists containing values for piece centipawn bonuses for each square, split in middlegame/opening and ending
#### `enums.Piece.unicode_dictionary: dict`
A dictionary containing pieces and their unicode equivalents
#### `(static) enums.Piece.unicode()`
```
enums.Piece.unicode(
  piece: enums.Piece,
  color: enums.Color = enums.Color.white
) -> str | False
```
Returns the unicode equivalent of a piece
```py
from chess import enums
print(enums.Piece.unicode(enums.Piece.pawn, enums.Color.black))  # Print a unicode black pawn
```
Output:
```
♟
```
#### `(static) enums.Piece.value()`
```
enums.Piece.value(
  piece: enums.Piece
) -> int | float
```
Returns the piece value
```py
from chess import enums
print(enums.Piece.value(enums.Piece.knight))  # Return the value of a knight
```
Output:
```
3
```
#### `enums.Phase.opening: str`
#### `enums.Phase.middlegame: str`
#### `enums.Phase.endgame: str`
Game phase enumerations
#### `(static) enums.Phase.all()`
```
enums.Phase.all() -> list
```
All game phases
#### `enums.Move( )`
```
enums.Move(
  name: str,
  old_position: str,
  new_position: str,
  piece: Piece,
  is_capture: bool = False,
  check: False,
  castle: None,
  castle_rook: None,
  double_pawn_move: False,
  en_passant: False,
  en_passant_position: None
)
```
Move enumeration
Variables:
```
enums.Move.name: str
  The move name
enums.Move.old_position: str
  The previous position of the piece
enums.Move.new_position: str
  The new position of the piece
enums.Move.piece: Piece
  The moved piece
enums.Move.is_capture: bool
  If the move is a capture
enums.Move.captured_piece: None | Piece
  None if self.is_capture is False, otherwise the piece at the new position prior to moving
enums.Move.check: bool
  If the move is a check
enums.Move.castle: enums.Castle | None
  The side of castling or None
enums.Move.castle_rook: Piece | None
  The rook of the castle
enums.Move.double_pawn_move: bool
  If the move was a double pawn push
enums.Move.en_passant: bool
  If the move was an en passant capture
enums.Move.en_passant_position: None | str
  The en passant position if the move was a double pawn move, otherwise None
```
### `errors`
Exceptions
#### `errors.MoveNotPossible( )`
```
errors.MoveNotPossible (
  move: Any
) extends Exception
```
Move not possible error
#### `errors.InvalidMove( )`
```
errors.InvalidMove (
  move: Any
) extends Exception
```
Invalid move error
#### `errors.InvalidCoordinate( )`
```
errors.InvalidCoordinate (
  coordinate: Any
) extends Exception
```
Invalid coordinate error
#### `errors.InvalidColor( )`
```
errors.InvalidColor (
  color: any
) extends Exception
```
Invalid color error
#### `errors.InvalidPiece( )`
```
errors.InvalidPiece (
  piece: any
) extends Exception
```
Invalid piece error
#### `errors.InvalidFEN( )`
```
errors.InvalidFEN (
  fen: str
) extends Exception
```
Invalid FEN error
#### `errors.UndefinedColor( )`
```
errors.UndefinedColor (
  color: Any
) extends Exception
```
Undefined color error
#### `errors.UndefinedPiece( )`
```
errors.UndefinedPiece (
  piece: Any
) extends Exception
```
Undefined piece error
#### `errors.UndefinedGamePhase( )`
```
errors.UndefinedGamePhase (
  phase: Any
) extends Exception
```
Undefined game phase error
### `functions`
Functions
#### `functions.getMovesFromString()`
```
functions.getMovesFromString(
  string: str
) -> list
```
Gets the moves from a move list
#### `functions.combineNumbers()`
```
functions.combineNumbers(
  string: str
) -> str
```
Combines consecutive numbers into a larger number within a string, used for Game.FEN
#### `functions.splitNumbers()`
```
functions.splitNumbers(
  string: str
) -> str
```
Splits numbers in a string into 1s, used for Game.loadFEN
```py
import chess
split = chess.functions.splitNumbers("rnbqkbnr/pppp1ppp/8/4p3/4P3/2N5/PPPP1PPP/R1BQKBNR")  # Split the FEN for the Vienna Game
print(split) # Print the split FEN
print(chess.functions.combineNumbers(split))  # Re-combine the FEN
```
Output:
```
rnbqkbnr/pppp1ppp/11111111/1111p111/1111P111/11N11111/PPPP1PPP/R1BQKBNR
rnbqkbnr/pppp1ppp/8/4p3/4P3/2N5/PPPP1PPP/R1BQKBNR
```
#### `functions.indexToCoordinate()`
```
functions.indexToCoordinate(
  index: list
) -> str
```
Return a coordinate from a raw index
```py
from chess import functions
print(functions.indexToCoordinate([4, 4]))  # Return the coordinate for [4, 4]
```
Output:
```
e4
```
#### `functions.coordinateToIndex()`
```
functions.coordinateToIndex(
  coordinate: str
) -> list
```
Return a raw index from a coordinate
```py
from chess import functions
print(functions.coordinateToIndex("e4"))  # Return the index for e4
```
Output:
```
[4, 4]
```
#### `functions.coordinateValid()`
```
functions.coordinateValid(
  coordinate: str
) -> bool
```
Return if the coordinate is valid
#### `functions.toSAN()`
```
functions.toSAN(
  move: str
) -> str
```
Converts a move to short algebraic notation
#### `functions.FENvalid()`
```
functions.FENvalid(
  fen: str
) -> bool
```
If a FEN string is valid
### `openings`
Openings
#### `openings.openings: list`
List of openings with names, FENs, position-only FENs, ECO codes, and moves