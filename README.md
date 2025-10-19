
# Knight Moves

This JavaScript project implements a function `knightMoves` that calculates the shortest path a knight can take on a standard 8x8 chessboard from a starting square to a target square.

## 📌 Description
The knight moves in an L-shape: two squares in one direction and then one square perpendicular. This project uses the Breadth-First Search (BFS) algorithm to find the shortest path between two squares.

## 🚀 Usage
Call the function `knightMoves(start, end)` where `start` and `end` are arrays representing coordinates on the board.

### Example:
```javascript
knightMoves([0, 0], [1, 2]);
// Output: [[0, 0], [1, 2]]

knightMoves([0, 0], [3, 3]);
// Output: [[0, 0], [1, 2], [3, 3]] or [[0, 0], [2, 1], [3, 3]]

knightMoves([0, 0], [7, 7]);
// Output: [[0, 0], [2, 1], [4, 2], [6, 3], [7, 5], [5, 6], [7, 7]]
```

## 🧠 Algorithm
- Uses Breadth-First Search (BFS) to explore all possible paths.
- Ensures moves stay within the bounds of the board.
- Tracks visited squares to avoid cycles.

## 🛠️ How to Run
1. Copy the `knightMoves` function into a JavaScript file.
2. Run the file using Node.js or include it in a browser-based project.

### Node.js Example:
```bash
node knightMoves.js
```

## 📄 License
This project is open-source and free to use.
