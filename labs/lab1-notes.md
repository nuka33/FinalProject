# Lab 1 Notes

## Lab Focus
This lab focused on initial AI code generation and prompt engineering through a Python `tkinter` Tic-Tac-Toe game. The main idea was using vibe coding to move from a natural language prompt to a working application.

## What I Did
I generated a basic two-player Tic-Tac-Toe game, refined it with scoring and UI improvements, and then extended the idea into a network multiplayer version using sockets and a server/client structure.

## AI Tool Used
ChatGPT

## Main Prompts Used
- Create a complete Python `tkinter` two-player Tic-Tac-Toe game with a 3x3 grid, turn handling, win/draw detection, result display, and reset button.
- Add a scoring system for Player X wins, Player O wins, and draws across multiple rounds.
- Improve the UI with larger fonts, padding, colors, and cleaner layout.
- Explain and generate a socket-based multiplayer Tic-Tac-Toe architecture with server and client code.

## Code or Output Evidence
- Basic local Tic-Tac-Toe game worked with reset, win detection, and draw detection.
- Refined version included score tracking and a Play Again button.
- Network version used a server to synchronize two clients.
- [Placeholder: Add screenshots of the basic, refined, and network Tic-Tac-Toe versions.]

## Challenges
The network version had a `[WinError 10054]` connection problem because the server stopped after accepting two clients. Another issue was that the socket listener thread updated `tkinter` components directly, which is unsafe because `tkinter` is not thread-safe.

## What I Learned
I learned that clear prompts can generate working software quickly, but complex features still require debugging and technical understanding. This lab showed the difference between simple vibe coding and more careful AI-assisted development.
