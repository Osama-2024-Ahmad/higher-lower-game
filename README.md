# 🎮 Higher Lower Game
A console-based guessing game where you predict which of two accounts has more followers. Built as part of **Day 14** of the *100 Days of Python* course by Angela Yu.

## 📖 About
This is a terminal recreation of the popular web game "The Higher Lower Game". You'll be presented with two randomly selected entities (e.g., celebrities, brands, or influencers) and must guess which one has a higher follower count. The game continues until you make an incorrect guess, tracking your score throughout.

## 🎯 How to Play
1. The game displays two options: **A** and **B**
2. Each option shows a name, description, and country
3. Type `a` or `b` (case-insensitive) to make your guess
4. ✅ Correct guess → Score increases by 1, new round begins
5. ❌ Wrong guess → Game over, final score is displayed
6. The same account won't appear twice in a single round

## 🚀 Getting Started
### Prerequisites
- Python 3.10 or higher (tested on Python 3.12.3)
- No external packages required (uses only Python's built-in `random` module)

### Installation & Run
1. Open your terminal in the project directory
2. Run the game:
   ```bash
   python3 higher_lower_game.py