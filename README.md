# 🐍 💧 🔫 Snake, Water, Gun Game

A classic command-line based implementation of the traditional "Snake, Water, and Gun" game (similar to Rock, Paper, Scissors) built using Python. This game utilizes the `random` module to play against the computer.

## 🎮 How the Game Works
The game rules are simple:
- **Snake** (s) beats **Water** (w) (Snake drinks water)
- **Water** (w) beats **Gun** (g) (Gun sinks or gets ruined in water)
- **Gun** (g) beats **Snake** (s) (Gun kills snake)

## ✨ Features
- Uses Python's internal `random.choice` for the computer's turn.
- Validates choices using dictionaries (`youDict` and `reverseDict`) for efficient logic tracking.
- Interactive user input on the command-line.

## 🚀 How to Run
1. Run the script using your terminal:
```bash
   python tempCodeRunnerFile.py
2. Enter your choice when prompted:
   s for Snake
   w for Water
   g for Gun
3. The computer will randomly choose its move, and the result (Win/Lose/Draw) will be displayed instantly!
Created with ❤️ by Anushka
