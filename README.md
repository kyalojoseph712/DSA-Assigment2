# DATA STRUCTURES AND ALGORITHMS

## ASSIGNMENT 2: BREADTH-FIRST SEARCH (BFS) AND DEPTH-FIRST SEARCH (DFS)

### 1. BREADTH-FIRST SEARCH (BFS)

**Algorithm:**

1. Start.
2. Create a queue and mark all vertices as unvisited.
3. Select a starting vertex.
4. Mark the starting vertex as visited.
5. Insert the starting vertex into the queue.
6. Repeat while the queue is not empty:
   - Remove the first vertex from the queue.
   - Display the removed vertex.
   - Check all adjacent vertices.
   - If an adjacent vertex is unvisited, mark it as visited and insert it into the queue.
7. Continue until the queue becomes empty.
8. Stop.

### 2. DEPTH-FIRST SEARCH (DFS)

**Definition:**

Depth-First Search (DFS) is a graph traversal algorithm that explores as far as possible along one branch before backtracking. It uses a Stack or recursion.

**Algorithm:**

1. Start.
2. Select a starting vertex.
3. Mark the starting vertex as visited.
4. Display the current vertex.
5. Check all adjacent vertices.
6. If an adjacent vertex is unvisited:
   - Move to that vertex.
   - Mark it as visited.
   - Repeat the process recursively.
7. If there are no unvisited adjacent vertices, backtrack to the previous vertex.
8. Continue until all reachable vertices have been visited.
9. Stop.

### 3. DIFFERENCES BETWEEN BFS AND DFS

| BFS                                           | DFS                                    |
| --------------------------------------------- | -------------------------------------- |
| Uses a Queue.                                 | Uses a Stack or recursion.             |
| Visits neighbouring vertices first.           | Explores one branch deeply first.      |
| Moves level by level.                         | Moves depth by depth.                  |
| Can find shortest paths in unweighted graphs. | Useful for exploring graph structures. |

### 4. CONCLUSION

BFS and DFS are important graph traversal algorithms. BFS explores a graph level by level using a queue, while DFS explores deeply using recursion or a stack. Both are useful in searching and exploring graph structures.

### 5. IMPLEMENTATION

The C implementation of both algorithms is provided in the file `bfs_dfs.c` in this repository.
