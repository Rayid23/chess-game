# Chess Game

A simple Python implementation of Chess with command-line interface.

## Features

- Full chess board representation
- Piece movement validation
- Check and checkmate detection
- Move history tracking
- Two-player gameplay

## Project Structure

```
chess-game/
├── README.md
├── requirements.txt
├── main.py
├── chess/
│   ├── __init__.py
│   ├── board.py
│   ├── pieces.py
│   ├── player.py
│   └── game.py
└── tests/
    ├── __init__.py
    ├── test_board.py
    ├── test_pieces.py
    └── test_game.py
```

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

## How to Play

- Enter moves in algebraic notation (e.g., `e2e4`)
- White moves first
- Type `quit` to exit the game
- Type `board` to see the current board state

## Requirements

- Python 3.7+
