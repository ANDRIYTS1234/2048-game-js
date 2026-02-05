# 🧩 2048 Game Project

A modern, logic-driven implementation of the classic **2048** puzzle game. This project demonstrates advanced JavaScript techniques, including Object-Oriented Programming (OOP) and complex matrix manipulation.

[**🚀 View Live Demo**](https://ANDRIYTS1234.github.io/2048-game-js/)

---

## 🎮 About the Game
The goal of the game is to slide numbered tiles on a 4x4 grid. When two tiles with the same number touch, they **merge into one** with a value equal to their sum. The ultimate challenge is to reach the **2048** tile!

### Key Features:
* **Dynamic Scoring:** Real-time score calculation as you merge tiles.
* **Win/Loss States:** The game detects when you've reached 2048 or when the board is full with no possible moves left.
* **Smooth Animations:** Clean UI transitions for a better user experience.

---

## 🛠️ Technical Implementation

### Core Logic (`Game.class.js`)
The game is built using a custom **ES6 Class** that manages the entire game state:
* **Matrix Manipulation:** Efficiently handles tile shifts (Up, Down, Left, Right) by transforming the grid array.
* **Slide & Merge Algorithm:** A custom-developed logic that filters empty cells, merges identical neighbors, and spawns new tiles (2 or 4) randomly.
* **State Tracking:** Monitors whether the game is in `idle`, `playing`, `win`, or `lose` mode.

### Frontend & UI
* **DOM Manipulation:** The UI is synchronized with the internal JavaScript state using a `changeBoard` function.
* **BEM Methodology:** Styles are organized using the BEM naming convention for better maintainability.
* **Gulp Workflow:** Automated SCSS compilation and local server management.

---

## 🚀 Getting Started

### Installation
1.  **Clone the repository:**
    ```bash
    git clone
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Run the project locally:**
    ```bash
    npm run start
    ```
