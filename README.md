# 🐍 Snake-Game-Python

A classic implementation of the Snake game built using Python's `turtle` module. This project features a clean, object-oriented design and saves the high score to keep track of your personal best!

*(Don't forget to add a GIF demo of your game here!)*

## ✨ Features

* **Modular Design**: The code is organized into separate classes for the `Snake`, `Food`, and `Scoreboard` for easy readability and maintenance.
* **Score Tracking**: Your current score is displayed and updated in real-time.
* **High Score Persistence**: The game reads and writes the highest score to `data.txt`, so you can always see the record to beat!
* **Classic Gameplay**: Smooth controls and classic "game over" conditions when colliding with a wall or the snake's own tail.

## Project Structure

├── main.py         # The main script to run the game
├── snake.py        # Contains the Snake class and manages its behavior
├── food.py         # Contains the Food class for the snake's food
├── scoreboard.py   # Manages the score display and high score logic
└── data.txt        # Stores the high score

## Requirements

* Python 3.x

Since `turtle` is a standard library, no other installations are needed.

## 🚀 How to Run the Game Locally

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/shaikjanibasha3450/Snake-Game-Python.git](https://github.com/shaikjanibasha3450/Snake-Game-Python.git)
    ```

2.  **Navigate to the project directory:**
    ```bash
    cd Snake-Game-Python
    ```

3.  **Run the main script:**
    ```bash
    python main.py
    ```

## 🎮 How to Play

* Use the **Arrow Keys** (Up, Down, Left, Right) to control the snake.
* Eat the food to grow longer and increase your score.
* The game ends if you run into the edge of the screen or into the snake itself.

Enjoy the game!
