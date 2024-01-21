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


# Advanced Integer Programming Formulation for Tic-Tac-Toe

## Variables
- `x_ij`: Binary variable, 1 if player X marks cell (i, j), 0 otherwise.
- `o_ij`: Binary variable, 1 if player O marks cell (i, j), 0 otherwise.
- `t_k`: Turn variable, 1 if the k-th turn is being played, 0 otherwise.

## Objective Function
- **Minimize Number of Moves to Win**: For one player (e.g., X), while preventing the other player (O) from winning in fewer moves.
- **Maximize Board Control**: Assign utility values to cells and maximize the total utility for a player.

## Constraints
### 1. Unique Mark per Cell
- `x_ij + o_ij ≤ 1` for all i, j. Ensures no cell is marked by both players.

### 2. Turn Constraints
- Ensure only one cell is marked per turn and turns alternate between players.

### 3. Winning Conditions
- Define for all winning conditions (rows, columns, diagonals) for both players.
- E.g., X wins in first row: `x_11 + x_12 + x_13 = 3` and `t_k = 1` for some k.

### 4. Game Progression
- Prevent marking already marked cells.
- End game when winning or board is full.

### 5. Symmetry Breaking
- Add constraints to reduce symmetrical solutions.

## Advanced Strategies
- **Look-ahead Strategies**: Model potential future moves and opponent responses.
- **Risk Assessment**: Assign risk values to board states for defensive play.

## Modeling Dynamic Gameplay
- Demonstrates the complexity of modeling dynamic gameplay in a static framework.
- Might incorporate game theory for a more dynamic approach.

## Conclusion for Graduate Level Understanding
- This formulation incorporates strategic depth and game dynamics.
- It's an academic exercise that offers insights into decision-making and strategy modeling.

# Time-Indexed Integer Programming Formulation for Tic-Tac-Toe

## Variables with Time Index
- `x_ijt`: Binary variable, 1 if player X marks cell (i, j) at time t, 0 otherwise.
- `o_ijt`: Binary variable, 1 if player O marks cell (i, j) at time t, 0 otherwise.
  - Time index t ranges from 1 to 9.

## Objective Function
- **Maximize the Probability of Winning**: Choose a move at time t to maximize winning chances in subsequent turns.

## Constraints
### 1. Cell State at Time t
- Ensure a cell is marked only once up to time t: `∑_(k=1)^(t') (x_ijk + o_ijk) ≤ 1` for all i, j, t'.

### 2. Marking Consistency
- Once a cell is marked, it remains marked in all subsequent times.

### 3. Turn Order
- Model the sequence of X and O turns.

### 4. Winning Conditions by Time t
- Define winning conditions for each player up to time t.

### 5. Board Evolution
- Model how the board state at time t depends on previous states.

## Advanced Strategies
- **Predictive Modeling**: Evaluate potential future board states based on moves at time t.

## Example Constraint for Consistency
- If `x_ij1 = 1`, then `x_ijt = 1` for all t > 1.

## Note
- This is a complex formulation requiring deep optimization and game theory knowledge.
- It allows dynamic decision-making based on both current and future game states.

# Time-Indexed Integer Programming Example for Tic-Tac-Toe

## Scenario
- Turn: 5th (t = 5)
- Board at t-1 (4th turn):

1 X - O
2 O X -
3 - - -

- 'X' and 'O' indicate player's marks.
- '-' indicates an unmarked cell.

## Goal
- Player X seeks an optimal move at t = 5 to maximize winning chances.

## Model Representation

### Variables (at t = 5)
- `x_ij5`: If cell (i, j) will be marked by X on turn 5.
- `o_ij4`: Status of O's marks up to turn 4.

### Current State (up to t-1 = 4)
- Known board values: `x_11 = x_22 = o_13 = o_21 = 1`, others 0.

### Objective Function (at t = 5)
- Maximize X's chances of winning.

### Constraints
1. **Cell State (up to t = 5)**: 
 - Ensure each cell is marked only once.
2. **Marking Consistency**: 
 - Marks made in earlier turns remain.
3. **Winning Conditions**:
 - Identify potential winning lines for X.

## Decision Making (at t = 5)
- Analyze the board for the best move:
1. **Offensive Strategy**: Mark a cell to set up a win.
2. **Defensive Strategy**: Block O from winning.

## Optimization Solution
- The model evaluates outcomes for marking each available cell.
- Yields optimal cell for X to mark at t = 5.

### Example Solution
- Model suggests marking cell (3,3).
- Blocks O's win and sets up potential win for X.

## Conclusion for Graduate Students
- Demonstrates dynamic decision-making using integer programming.
- Balances current state and strategic future implications.
- Can be expanded with more sophisticated strategies and predictive elements.

# Grid-Based Optimization Model for Autonomous Vehicle Navigation

## Grid Setup
1. **Grid Representation**: Use an \( N \times M \) grid, each cell representing a potential position.
2. **Start and Destination**: Define specific cells for starting point and destination.
3. **Obstacles and Traffic**: Some cells are static obstacles (e.g., buildings) or dynamic obstacles (e.g., other vehicles).

## Reinforcement Learning Model
1. **Agent**: The autonomous vehicle.
2. **State Space (S)**: Represents the vehicle's position and grid conditions.
3. **Action Space (A)**: Includes moving up, down, left, right, or staying still.
4. **Reward Function (R)**: 
   - Positive for moving closer to the destination.
   - Negative for collisions or moving away from the destination.
   - Large positive for reaching the destination.
   - Adjustments for fuel efficiency, speed, etc.

## Learning and Optimization
1. **Policy (π)**: Strategy for choosing actions based on the current state.
2. **Learning Goal**: Maximize cumulative reward, signifying efficient and safe routes.
3. **Training**: Use journey episodes for training the policy under various conditions.

## Advanced Features (Optional)
1. **Dynamic Environment**: Include changing traffic and weather conditions.
2. **Multi-Agent Learning**: For scenarios with multiple autonomous vehicles.
3. **Real-time Adaptation**: Online learning for adapting to unforeseen situations.

## Implementation Considerations
- **Simulation Environment**: Train and test in a simulated environment before real-world application.
- **Safety Constraints**: Prioritize safety in the learning process.
- **Scalability**: Ensure the model is scalable to more complex scenarios.

## Example Scenario
- The AV starts at the bottom left of a 10x10 grid, aiming for the top right corner.
- It encounters static obstacles (parked cars) and dynamic obstacles (moving vehicles).
- The AV learns over time the most efficient paths and obstacle avoidance strategies.

This model provides a foundational understanding of applying RL to autonomous driving, highlighting the structure and challenges of real-world navigation for autonomous vehicles.


# Homework Questions on Autonomous Vehicle Grid-Based Optimization Model

## Question 1: Constraint Understanding
List and explain the significance of each of the following constraints in the context of autonomous vehicle navigation on a grid:
1. **Vehicle Movement**
2. **Obstacle Avoidance**
3. **Boundary Conditions**
4. **Single Position**
5. **Destination Reach**
6. **Obstacle Movement**

## Question 2: Practical Application
Given a 5x5 grid with the following setup:
- Start Position: (1,1)
- Destination: (5,5)
- Obstacle: Initially at (3,3) and moves one cell to the right each turn
- Maximum Turns: 10

**Task**: Demonstrate how the "Vehicle Movement" and "Obstacle Avoidance" constraints will guide the autonomous vehicle's decisions for the first three turns. Use diagrams, tables, or written explanations.

## Question 3: Boundary Conditions
Explain how the "Boundary Conditions" constraint impacts the vehicle's path planning. Provide an example scenario where this constraint plays a critical role.

## Question 4: Single Position Constraint
Discuss the importance of the "Single Position" constraint in ensuring realistic and safe navigation. What might happen if this constraint were not properly enforced?

## Question 5: Destination Reach and Obstacle Movement
Describe a scenario where reaching the destination becomes challenging due to the "Obstacle Movement" constraint. How should the autonomous vehicle adapt its strategy in such a scenario?

## Question 6: Real-World Application
Consider real-world factors like changing traffic conditions, pedestrian crossings, and varying speeds. Discuss how these factors could be incorporated into the existing model and what additional constraints might be needed.

### Instructions
- Provide clear and concise answers to each question.
- For Question 2, you may use diagrams, tables, or written explanations to illustrate the vehicle's movement and decision-making process.
- Ensure that your answers reflect an understanding of how each constraint influences the autonomous vehicle's navigation strategy.

