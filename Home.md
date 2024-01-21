Welcome to the AI_traffic_flow wiki!

Reading: Li, S. E. (2023). Reinforcement learning for sequential decision and optimal control. Springer.
Chapter 1: 
Fig. XX
# Teaching Space-Time State Modeling Using Tic-Tac-Toe

## 1. Introduction to Tic-Tac-Toe:
### Game Rules
- Two-player game on a 3x3 grid.
- Players mark a cell with X or O.
- First to align three symbols vertically, horizontally, or diagonally wins.

### Objective
- Win or prevent the opponent from winning.

## 2. Space Modeling:
### Grid as Space
- The 3x3 grid is the 'space' of the game.
- Each cell is a discrete spatial unit.

### Possible States
- Each cell: empty, X, or O.

### Grid Representation
- Represent the grid in a model (e.g., 2D array).

## 3. Time Modeling:
### Turns as Time Steps
- Each turn is a discrete time step.

### Sequential Nature
- State of the game evolves over time.

### Recording Turns
- Record sequence of moves (list or log).

## 4. State Transition:
### State Changes
- Each move changes the grid's state.

### Decision Making
- Players decide moves based on the grid's state.

### Winning States
- Identify winning states of the game.

## 5. Visualization:
### Draw the Grid
- Visually represent the game's progress.

### Simulate Games
- Step through games, showing grid changes.

## 6. Advanced Concepts (Optional):
### Predictive Modeling
- Predict moves or outcomes based on states.

### Game Tree
- Introduce the game tree concept.

### Complexity and Optimization
- Discuss computational complexity and strategies.

## 7. Practical Activity:
### Hands-on Exercise
- Play the game and map state changes.
- Optionally, program a Tic-Tac-Toe game.

## 8. Conclusion:
### Real-World Applications
- Apply concepts to complex systems in real-world scenarios.

---
# Integer Programming Formulation for Tic-Tac-Toe

## Variables
Define binary integer variables for each cell of the Tic-Tac-Toe grid:
- `x_ij` = 1 if cell (i, j) is marked by player X, 0 otherwise.
- `o_ij` = 1 if cell (i, j) is marked by player O, 0 otherwise.
  - Where i and j range from 1 to 3.

## Objective Function
- Maximize the number of rows, columns, or diagonals with three Xs or Os.

## Constraints
### 1. Cell State Constraint
Ensure each cell is marked only once:
- `x_ij + o_ij ≤ 1` for all i, j in {1, 2, 3}

### 2. One Mark Per Turn Constraint
(Optional) Ensure only one mark is made per turn.

### 3. Winning Condition Constraints
Define conditions for a win:
- For a row win for player X:
  - `x_11 + x_12 + x_13 = 3` or similarly for other rows, columns, and diagonals.

### 4. Number of Turns Constraint
(Optional) Limit the number of turns in the game.

## Note
- This is a basic theoretical formulation and can be complex in practice.
- Tic-Tac-Toe is typically solved with simpler algorithmic approaches.

