
# Dynamic Pathfinding Agent – Comprehensive Formal Report

## 1. Implementation Logic

The project implements a grid-based dynamic pathfinding simulation using Python and the Pygame library. The environment consists of a 25×25 grid where an autonomous agent moves from a defined start node to a goal node while avoiding static and dynamically appearing obstacles.

### A* Search Algorithm

The A* search algorithm evaluates nodes using the function:

**f(n) = g(n) + h(n)**

where:

***g(n)** represents the actual cost from the start node to the current node.

***h(n)** represents the heuristic estimate from the current node to the goal.

This approach allows the algorithm to efficiently balance exploration and optimal path selection. A* guarantees the shortest path when an admissible heuristic is used.

### Greedy Best-First Search (GBFS)

Greedy Best-First Search selects nodes based only on heuristic evaluation:

**f(n) = h(n)**

The algorithm always expands the node that appears closest to the goal according to the heuristic. Although this makes GBFS faster in many cases, it does not guarantee an optimal solution.

### Heuristic Functions

Two heuristic functions were implemented in the system:

***Manhattan Distance**

  Suitable for grid environments where movement is restricted to four directions (up, down, left, right).

***Euclidean Distance**

  Calculates straight-line distance between nodes and provides a more natural spatial estimate.

### Dynamic Obstacles

A dynamic environment was introduced where obstacles can randomly appear while the agent is moving. When a newly generated obstacle blocks the agent’s planned path, the system automatically recalculates a new path using the selected algorithm. This demonstrates adaptive pathfinding in changing environments.

---

## 2. Advantages and Disadvantages

### A* Algorithm

**Advantages**

* Guarantees the optimal path when a valid heuristic is used.
* Efficient balance between exploration and accuracy.
* Performs reliably in complex and dense environments.
* Reduces unnecessary exploration compared to uninformed search methods.

**Disadvantages**

* Requires higher memory usage.
* Computationally heavier than greedy approaches.
* Performance may slow slightly in very large grids.

### Greedy Best-First Search (GBFS)

**Advantages**

* Fast decision-making process.
* Often explores fewer nodes in simple environments.
* Easy to implement and computationally lightweight.

**Disadvantages**

* Does not guarantee the shortest path.
* Can be misled by heuristic estimates.
* Performance decreases significantly in environments with many obstacles.
* May explore incorrect directions before reaching the goal.

---

## 3. Test Cases (Visual Proof)

The following experimental scenarios must be demonstrated using screenshots captured from the graphical user interface (GUI) output of the program.

### A* Best Case Scenario

In the best case scenario, obstacle density is low and the goal node lies almost directly along the path from the start node. The algorithm quickly identifies the optimal route with minimal node expansion and reduced computation time.

### A* Worst Case Scenario

In this scenario, a high number of obstacles block direct routes to the goal. The algorithm must explore multiple alternative paths before finding a valid solution, resulting in increased node expansion and execution time.

### GBFS Best Case Scenario

The best case for GBFS occurs when the goal lies directly in the heuristic direction with minimal obstacles. The algorithm rapidly moves toward the goal with very limited exploration.

### GBFS Worst Case Scenario

In the worst case scenario, obstacles mislead the heuristic direction. The algorithm explores inefficient paths or large portions of the grid before reaching the goal, often producing a non-optimal path.
