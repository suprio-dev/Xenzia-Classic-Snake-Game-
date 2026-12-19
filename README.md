# 🐍 Snake Game in C

A classic **Snake Game** built using the C programming language. Control the snake, collect food, increase your score, and avoid colliding with yourself!

This project demonstrates fundamental C programming concepts through a simple, interactive console-based game.

## 🎮 Preview

```text
Score : 20

############################################################
##                                                        ##
##                                                        ##
##                         []                             ##
##                                                        ##
##                 oooOO                                  ##
##                                                        ##
##                                                        ##
############################################################

+----------------------------------+
|          CONTROLS                |
|                                  |
|     W A S D  =  MOVE             |
|       Q      =  QUIT             |
+----------------------------------+
```

## ✨ Features

- **Classic Snake Gameplay** – Control the snake and collect food.
- **Dynamic Scoring** – Earn 10 points for every food item collected.
- **Snake Growth** – The snake grows longer after eating food.
- **Random Food Generation** – Food spawns at random valid positions.
- **Wrap-Around Movement** – The snake can move across screen boundaries.
- **Collision Detection** – The game ends when the snake collides with its own body.
- **Real-Time Controls** – Control movement using keyboard inputs.
- **Game Over Screen** – Displays your final score when the game ends.

## 🕹️ Controls

| Key | Action |
|:---:|---|
| `W` | Move Up |
| `A` | Move Left |
| `S` | Move Down |
| `D` | Move Right |
| `Q` | Quit Game |

## 🛠️ Technologies Used

- **C** – Core programming language.
- **Standard C Libraries** – `stdio.h`, `stdlib.h`, `time.h`
- **Windows API** – `windows.h` for game delays.
- **Console Input Handling** – `conio.h` for real-time keyboard input.

## 🚀 Getting Started

### Prerequisites

- Windows Operating System
- GCC Compiler (MinGW recommended)
- A terminal or command-line interface

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/suprio-dev/Xenzia-Classic-Snake-Game-.git
```

**2. Navigate to the project directory**

```bash
cd Xenzia-Classic-Snake-Game-
```

**3. Compile the source code**

```bash
gcc xenzia.c -o snake
```

**4. Run the game**

In PowerShell or Command Prompt:

```bash
.\snake.exe
```

In Git Bash:

```bash
./snake
```

## ⚙️ Game Configuration

The game uses predefined constants that control its environment:

| Constant | Value | Description |
|---|---:|---|
| `WIDTH` | 30 | Game board width |
| `HEIGHT` | 15 | Game board height |
| `MAX_SNAKE` | 100 | Maximum snake length |

## 🧠 Concepts Practiced

This project helped explore and practice:

- Arrays and variables
- Functions and modular programming
- Enumerations (`enum`)
- Conditional statements and loops
- Random number generation
- Keyboard input handling
- Collision detection
- Game loops and state management
- Basic use of Windows system libraries

## 📁 Project Structure

```text
Xenzia-Classic-Snake-Game-/
│
├── xenzia.c
└── README.md
```

## 🔮 Future Improvements

- [ ] Add difficulty levels.
- [ ] Implement high-score tracking.
- [ ] Add pause and resume functionality.
- [ ] Introduce different game modes.
- [ ] Improve console graphics and game interface.

## 👨‍💻 Author

**Suprio Adhikary**

- GitHub: [@suprio-dev](https://github.com/suprio-dev)
- LinkedIn: [Suprio Adhikary](https://www.linkedin.com/in/suprio-adhikary-7a0a263b/)

---

⭐ If you like this project, consider giving it a star!