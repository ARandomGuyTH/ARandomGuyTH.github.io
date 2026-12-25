---
layout: page
title: Python Chess Bot
description: Pygame chess game with a custom rules engine and a depth-four minimax AI using alpha-beta pruning.
importance: 3
category: Personal Project
img: assets/img/projects/python-chess-bot.png
img_alt: The Blobfish Chess Engine game menu.
github: https://github.com/ARandomGuyTH/python-chess-bot
---

Blobfish Chess Engine is a desktop chess game built with Pygame and a custom Python rules engine. A player can choose a colour and clock duration, then play against the engine's search-based opponent.

{% include figure.liquid loading="eager" path=page.img alt=page.img_alt class="img-fluid rounded z-depth-1" %}

## Board and move rules

`chessengine.py` represents the position as an 8-by-8 list of ranks, with each occupied cell holding a piece object. The initial position is expressed in a compact FEN-like string: digits encode runs of empty squares, while letters identify piece types and case identifies colour. Each piece records its colour, coordinates, movement state, and a FEN key used by the UI to select its sprite.

The piece classes in `pieces.py` share helpers for checking board bounds and whether a destination is empty or occupied by an opponent. Pawns use forward moves and diagonal captures, knights use L-shaped offsets that can jump over pieces, kings inspect adjacent squares, and bishops, rooks, and queens scan along permitted directions. Sliding scans stop at the first occupied square: the piece can capture an opposing piece there but cannot move through it. Each piece supplies its candidate destinations; the board layer applies turn and king-safety rules to determine legal moves.

For king safety, `incheck` deep-copies the board, simulates the candidate move on that copy, locates the kings, and asks whether the moving side's king is attacked. This avoids permanently changing the live position while testing alternatives. The same move-generation routines are used both for human move validation and for enumerating the AI's legal choices. When no legal moves remain, the engine checks whether the side to move is in check to distinguish checkmate from stalemate.

## How the computer chooses a move

The engine first enumerates legal moves, then orders them using a capture score based on the value of the moving and captured pieces. It evaluates each candidate by simulating the move on a copied board and searching future replies. `maximise` models White choosing the largest score; `minimise` models Black choosing the smallest. The search alternates these functions, passing the resulting board and current alpha/beta bounds down the tree.

Alpha-beta pruning tracks the best score already available to the maximizing side (`alpha`) and minimizing side (`beta`). If a branch can no longer improve the decision made higher in the tree, the remaining replies for that branch are skipped. Better move ordering can therefore reduce work, since a useful bound may be found earlier. At the search horizon, the evaluator sums each piece's material value and piece-square-table bonus, adding White's contribution and subtracting Black's. Terminal wins and losses receive large scores and stalemate receives a neutral score. The move search looks ahead a fixed number of plies; it does not include a transposition table or a general chess-engine opening/endgame database, so it is a compact educational AI rather than a tournament engine.

## Game interface

`chessgame.py` owns the Pygame window and event loop, while the engine owns the rules and position. The UI maps mouse coordinates to board squares, asks the selected piece for candidate destinations, highlights those destinations, and sends a clicked move to the board validator. The menu lets the player choose White or Black and adjust the starting clock. During play, elapsed frame time is subtracted from the side-to-move's clock; a zero clock ends the game. Checkmate, stalemate, and timeout are shown in an end screen.

When it is the computer's turn, the UI starts the search in a worker thread so event processing and drawing can continue. A flag prevents launching duplicate searches while one is already in progress. Once the search returns, the worker submits the selected move to the same board update path used for player moves. This keeps the interface and rules engine separate, although the worker and UI still share the board object and coordinate access with the `AI_making_move` state.

[View the repository on GitHub](https://github.com/ARandomGuyTH/python-chess-bot).
