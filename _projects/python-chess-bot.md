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

`chessengine.py` represents the board as an 8-by-8 grid of piece objects. The piece classes in `pieces.py` generate movement candidates according to each piece's geometry: sliding pieces step along straight or diagonal directions, knights use fixed jumps, and pawns and kings have their own movement logic. The piece objects also hold their colour, location, value, and piece-square values used by the evaluator.

The board layer builds on those candidates to check whose turn it is and whether a move leaves that player's king in check. To test king safety, it applies a candidate move to a copied board and checks attacks on the king. It also detects terminal positions such as checkmate and stalemate.

## How the computer chooses a move

For the AI turn, the engine generates legal moves and searches ahead with minimax: one side chooses the move with the highest evaluation while the opponent is modelled as choosing the lowest. Alpha-beta bounds stop exploring branches that cannot change the choice, and capture-based move ordering tries promising branches earlier so pruning can be more effective.

At the search horizon, the evaluator totals material values and piece-square bonuses, with opposite signs for the two sides. Terminal outcomes receive large win/loss values, while a draw is scored neutrally. This is a heuristic search, not a guarantee of optimal chess.

## Game interface

`chessgame.py` owns the Pygame window and event loop. It draws the board and piece sprites, lets the player select a side and time control, shows candidate destination squares, updates the clocks, and displays the end state. The AI search runs on a worker thread so the interface can continue to update while a move is being calculated.

[View the repository on GitHub](https://github.com/ARandomGuyTH/python-chess-bot).
