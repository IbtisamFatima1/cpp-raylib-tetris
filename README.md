# 🧩 Tetris Game (Raylib + C++)

<p align="center">
  <img src="preview.jpg" alt="Tetris Game Preview" width="800">
</p>

A classic **Tetris** implementation built using **C++** and the **Raylib** graphics library. This project recreates the timeless puzzle game with smooth gameplay, score tracking, piece previews, and collision detection.

---

## 📌 Features

- 🎮 Classic Tetris gameplay
- 🧱 All 7 Tetromino pieces
- ⬅️➡️ Move pieces left and right
- 🔄 Rotate Tetrominoes
- ⬇️ Soft drop functionality
- 💯 Real-time score tracking
- 👀 Next piece preview
- 🚧 Collision detection
- 🧹 Automatic line clearing
- ❌ Game Over detection
- 🎨 Clean and colorful UI built with Raylib

---

## 🛠️ Technologies Used

- **Language:** C++
- **Graphics Library:** Raylib
- **Build System:** Makefile

---

## 📂 Project Structure

```
Tetris-Raylib/
│
├── assets/              # Fonts, sounds, textures (if any)
├── src/                 # Source files
├── include/             # Header files
├── Makefile
├── preview.jpg
├── README.md
└── main.cpp
```

---

## 🎮 Controls

| Key | Action |
|------|--------|
| ← | Move Left |
| → | Move Right |
| ↓ | Soft Drop |
| ↑ | Rotate Piece |
| ESC | Exit Game |

---

## 🚀 Getting Started

### Prerequisites

- C++17 or later
- Raylib installed
- GCC / MinGW / MSVC

---

### Clone the Repository

```bash
git clone https://github.com/your-username/raylib-tetris.git
cd raylib-tetris
```

---

### Build

Using the provided Makefile:

```bash
make
```

Or compile manually:

```bash
g++ *.cpp -o Tetris -lraylib -lopengl32 -lgdi32 -lwinmm
```

---

### Run

```bash
./Tetris
```

On Windows:

```bash
Tetris.exe
```

---

## 🎯 Game Rules

- Complete horizontal lines to clear them.
- Every cleared line increases your score.
- The game ends when new pieces can no longer spawn.

---

## 📸 Screenshot

<p align="center">
  <img src="preview.jpg" width="800">
</p>

---

## 📚 Concepts Used

This project demonstrates several important programming concepts:

- Object-Oriented Programming (OOP)
- Classes and Objects
- Arrays and Matrices
- Collision Detection
- Game Loop
- Event Handling
- Rendering with Raylib
- Random Piece Generation
- Grid-based Movement
- File Organization in C++

---

## 🔮 Future Improvements

- Hard Drop
- Hold Piece
- Ghost Piece
- Levels and Increasing Speed
- High Score Saving
- Sound Effects
- Background Music
- Pause Menu
- Restart Button

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 👩‍💻 Author

**Ibtisam Fatima**

BS Computer Science Student | FAST NUCES Karachi

GitHub: https://github.com/IbtisamFatima1
---

⭐ If you found this project useful, consider giving it a star!
