# TicTacToe – Ruby Command Line Game

A command line TicTacToe game written in Ruby with two game modes (PvP and PvC), with a computer algorithm. 

![Gameplay screenshot](TicTacToeGameplay.png)

## Overview
This project is a TicTacToe game in the terminal. Players choose a mode, and play on a 3×3 board that updates after every move. To start, run:

    ruby game.rb

## Video Demo
[![Video demo](TicTacToeGameplay.png)](https://youtu.be/Rf5CIwNS3k8?si=dJ2HqckT2186rWxm)

## Game Modes
**Player vs Computer:** The player plays X and the computer plays O. The computer picks the position with the most possible ways to win, but will always block first if the player has two in a row. But if the computer itself has 2 in a row, and the 3rd space is free, it will take the win.

**Player vs Player:** enter a second player's name. If that name already exists, the stored player is loaded. Otherwise a new one is created. Who goes first is randomized, and the current turn is shown below the board.

**Check Stats:** enter a player's name to see their history of wins, losses, and ties. Stats update automatically at the end of each game.

## How It Works
The game runs as a series of phases, each representing a menu or a move:

| Phase Meaning |

| 1 Choose game mode |

| 2 Player move (vs computer) |

| 3 Computer move |

| 4 Enter Player 2 name |

| 5 Player 1 move (vs player) |

| 6 Player 2 move (vs player) |

| 7 Stats screen |

Before every phase, the game checks for a winner: three X's or three O's in a row ends the game, and a full board with no winner is a tie. Input is checked, so only numbers 1 to 9 are accepted, and typing “stop” at any point returns to the main menu.

## Project Structure
- game.rb - main game loop and phase handling
- player.rb - Player class that stores names and stats
- computerAlgorithm.rb - computer algorithm to choose the move
- additionalMethods.rb - board display, win checking, input validation
- tests/ - tests for the computer algorithm and helper functions

## Challenges & What I Learned
- Designing the computer's priority logic so that it can create a move that will help it win or stop player from winning.
- Validating user input so invalid entries never crash the game
- Structuring the game as phases to keep menus and moves organized
- Writing tests in Ruby to verify the algorithm's decisions


