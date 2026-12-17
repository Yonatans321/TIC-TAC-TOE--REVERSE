# Reverse Tic-Tac-Toe (C#, WinForms)

A desktop game of misère Tic-Tac-Toe, where the rules are turned around: the player who completes a full row, column or diagonal **loses**.
Built in C# with Windows Forms as part of a C# course.

## Features

- **Board from 4×4 up to 10×10**, chosen on the settings screen before the game starts.
- **Two players or player vs. computer.** The computer opponent picks a random free cell.
- **Live score** on the game window, with the name of the player whose turn it is in bold.
- **Several rounds in a row:** after each win or tie the game asks whether to play another round and keeps the score.

## Design

The game logic and the window are kept apart:

- `ReverseTicTacToeLogic` holds the rules, turns, scores and the computer's moves. It knows nothing about the UI.
- When a cell changes, the logic raises a `CellChanged` event. `GameForm` subscribes to it and updates the matching button, so the UI only reacts to the logic and never changes the board itself.
- `Board` stores the cells, and `GameSettingsForm` collects the board size and player names before the game starts.

This split means the same logic could be reused with a different UI, and the board size is just a parameter.

## How to run

1. Open the `.sln` file in Visual Studio on Windows.
2. Build and run (needs .NET Framework 4.7.2).
3. Pick the board size, type the player names, untick the second player to play against the computer, and press Start.

## Tech

C#, .NET Framework 4.7.2, Windows Forms, events and delegates.
