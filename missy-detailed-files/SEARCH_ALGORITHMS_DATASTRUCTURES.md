# Search Algorithms and Data Structures - Complete Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Fundamental Data Structures](#fundamental-data-structures)
3. [Basic Search Algorithms](#basic-search-algorithms)
4. [Graph/Tree Search Algorithms](#graphtree-search-algorithms)
5. [Advanced Search Techniques](#advanced-search-techniques)
6. [Complexity Analysis](#complexity-analysis)
7. [Practical Use Cases](#practical-use-cases)

---

## Introduction

Search algorithms are fundamental to computer science and are used to locate specific elements within a data structure. The choice of algorithm depends on the data structure, the size of the data, whether the data is sorted, and the performance requirements.

### Key Considerations:
- **Data Organization**: Sorted vs. Unsorted
- **Data Structure Type**: Array, Linked List, Tree, Graph
- **Performance Requirements**: Time vs. Space
- **Problem Constraints**: Dynamic vs. Static data

---

## Fundamental Data Structures

### 1. Array/List
- **Description**: Contiguous memory locations storing elements
- **Access Time**: O(1) - Direct index access
- **Search Complexity**: O(n) for unsorted, O(log n) for sorted (binary search)

### 2. Linked List
- **Description**: Nodes connected via pointers/references
- **Access Time**: O(n) - Sequential traversal required
- **Search Complexity**: O(n) - Must traverse from head

### 3. Binary Search Tree (BST)
- **Description**: Tree where left child < parent < right child
- **Search Complexity**: O(log n) average, O(n) worst case (unbalanced)
- **Property**: Enables efficient searching without full traversal

### 4. Graph
- **Description**: Nodes (vertices) connected by edges
- **Types**: Directed, Undirected, Weighted, Unweighted
- **Search**: Requires graph traversal algorithms (DFS, BFS)

### 5. Hash Table
- **Description**: Key-value pairs with hash function mapping
- **Search Complexity**: O(1) average, O(n) worst case
- **Trade-off**: Memory vs. Speed

---

## Basic Search Algorithms

### 1. Linear Search (Sequential Search)

**Description**: Iterate through each element sequentially until target is found or list ends.

**Algorithm**:
```
function linearSearch(array, target):
    for i = 0 to length(array) - 1:
        if array[i] == target:
            return i
    return -1
```

**Pseudocode with Details**:
```
LINEAR_SEARCH(A, x)
1. for i ← 1 to length[A]
2.     if A[i] = x
3.         return i
4. return NIL
```

**Complexity**:
- **Time**: O(n) - Must check each element
- **Space**: O(1) - Constant extra space

**Use Cases**:
- Searching in small, unsorted lists
- When data isn't indexed
- First element found scenario (no optimization possible)
- Linked lists (random access not available)

**Code Example**:
```java
public class LinearSearch {
    public static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                return i;
            }
        }
        return -1;
    }
    
    public static void main(String[] args) {
        int[] numbers = {5, 2, 8, 1, 9, 3};
        int result = linearSearch(numbers, 8);  // Returns 2
        System.out.println("Index: " + result);
    }
}
```

**Advantages**:
- Works on unsorted data
- Simple to implement
- No extra space required

**Disadvantages**:
- Inefficient for large datasets
- Doesn't take advantage of data ordering

---

### 2. Binary Search

**Description**: Efficiently search sorted arrays by repeatedly dividing the search space in half.

**Algorithm**:
```
function binarySearch(sortedArray, target):
    left = 0
    right = length(sortedArray) - 1
    
    while left <= right:
        mid = (left + right) / 2
        if sortedArray[mid] == target:
            return mid
        else if sortedArray[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1
```

**Pseudocode with Details**:
```
BINARY_SEARCH(A, x, p, r)
1. if p > r
2.     return NIL
3. q ← ⌊(p + r)/2⌋
4. if A[q] = x
5.     return q
6. elseif A[q] > x
7.     return BINARY_SEARCH(A, x, p, q-1)
8. else return BINARY_SEARCH(A, x, q+1, r)
```

**Complexity**:
- **Time**: O(log n) - Divides search space by 2 each iteration
- **Space**: O(1) iterative, O(log n) recursive (call stack)

**Use Cases**:
- Searching in sorted arrays (most efficient)
- Dictionaries and sorted databases
- Finding insertion points in sorted lists
- Solving optimization problems with binary search property

**Code Example**:
```java
public class BinarySearch {
    public static int binarySearch(int[] sortedArr, int target) {
        int left = 0, right = sortedArr.length - 1;
        
        while (left <= right) {
            int mid = (left + right) / 2;
            if (sortedArr[mid] == target) {
                return mid;
            } else if (sortedArr[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return -1;
    }
    
    public static void main(String[] args) {
        int[] sortedNumbers = {1, 3, 5, 7, 9, 11, 13, 15};
        int result = binarySearch(sortedNumbers, 7);  // Returns 3
        System.out.println("Index: " + result);
    }
}
```

**Advantages**:
- Very fast for large sorted datasets
- Logarithmic time complexity
- Widely applicable

**Disadvantages**:
- Requires sorted data
- Can't work with linked lists (needs random access)
- Not suitable for insertion/deletion heavy operations

---

### 3. Jump Search

**Description**: Jump through sorted array in fixed steps, then linear search in the interval.

**Algorithm**:
```
function jumpSearch(sortedArray, target):
    n = length(sortedArray)
    step = sqrt(n)
    prev = 0
    
    while sortedArray[min(step, n) - 1] < target:
        prev = step
        step += sqrt(n)
        if prev >= n:
            return -1
    
    while sortedArray[prev] < target:
        prev++
        if prev == min(step, n):
            return -1
    
    if sortedArray[prev] == target:
        return prev
    
    return -1
```

**Complexity**:
- **Time**: O(√n) - Better than linear, slower than binary
- **Space**: O(1)

**Use Cases**:
- When binary search isn't possible (iterator only access)
- When jump size can be optimized for hardware
- Trading off simplicity for better than linear search

**Code Example**:
```java
public class JumpSearch {
    public static int jumpSearch(int[] sortedArr, int target) {
        int n = sortedArr.length;
        int step = (int) Math.sqrt(n);
        int prev = 0;
        
        while (sortedArr[Math.min(step, n) - 1] < target) {
            prev = step;
            step += (int) Math.sqrt(n);
            if (prev >= n) {
                return -1;
            }
        }
        
        while (sortedArr[prev] < target) {
            prev++;
            if (prev == Math.min(step, n)) {
                return -1;
            }
        }
        
        return sortedArr[prev] == target ? prev : -1;
    }
    
    public static void main(String[] args) {
        int[] sortedNums = {0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233};
        int result = jumpSearch(sortedNums, 55);  // Returns 10
        System.out.println("Index: " + result);
    }
}
```

---

## Graph/Tree Search Algorithms

### 1. Depth-First Search (DFS)

**Description**: Explores as far as possible along each branch before backtracking. Goes deep into the tree/graph before exploring siblings.

**Key Characteristics**:
- Uses Stack (or recursion - implicit stack)
- Explores one path completely before another
- Memory efficient for wide graphs
- Good for topological sorting, detecting cycles

**Algorithm (Recursive)**:
```
function DFS(node, visited):
    mark node as visited
    for each neighbor of node:
        if neighbor is not visited:
            DFS(neighbor, visited)
```

**Algorithm (Iterative with Stack)**:
```
function DFS_Iterative(startNode):
    stack = empty Stack
    visited = empty Set
    stack.push(startNode)
    
    while stack is not empty:
        node = stack.pop()
        if node not in visited:
            mark node as visited
            for each neighbor of node:
                if neighbor not in visited:
                    stack.push(neighbor)
```

**Complexity**:
- **Time**: O(V + E) - Visit each vertex and edge once
- **Space**: O(V) - Recursion stack or explicit stack

**Use Cases**:
- **Maze Solving**: Find path from entrance to exit
- **Topological Sorting**: Order tasks with dependencies
- **Cycle Detection**: Detect cycles in directed graphs
- **Connected Components**: Find all reachable nodes
- **Strongly Connected Components**: Kosaraju's algorithm
- **Backtracking Problems**: N-Queens, Sudoku solver

**Code Example - Basic DFS**:
```java
import java.util.*;

public class DFS {
    public static void dfsRecursive(Map<Integer, List<Integer>> graph, Integer node, Set<Integer> visited) {
        visited.add(node);
        System.out.print(node + " ");
        
        for (Integer neighbor : graph.get(node)) {
            if (!visited.contains(neighbor)) {
                dfsRecursive(graph, neighbor, visited);
            }
        }
    }
    
    public static void main(String[] args) {
        // Graph: {0: [1, 2], 1: [2], 2: [0, 3], 3: [3]}
        Map<Integer, List<Integer>> graph = new HashMap<>();
        graph.put(0, Arrays.asList(1, 2));
        graph.put(1, Arrays.asList(2));
        graph.put(2, Arrays.asList(0, 3));
        graph.put(3, Arrays.asList(3));
        
        System.out.print("DFS: ");
        dfsRecursive(graph, 0, new HashSet<>());  // Output: 0 1 2 3
    }
}
```

**Code Example - Maze Solving**:
```java
import java.util.*;

public class MazeSolver {
    static class Position {
        int x, y;
        Position(int x, int y) {
            this.x = x;
            this.y = y;
        }
        @Override
        public boolean equals(Object obj) {
            if (!(obj instanceof Position)) return false;
            Position p = (Position) obj;
            return this.x == p.x && this.y == p.y;
        }
        @Override
        public int hashCode() {
            return Objects.hash(x, y);
        }
    }
    
    static Set<Position> visited = new HashSet<>();
    static List<Position> path = new ArrayList<>();
    static int[][] maze;
    static Position end;
    
    public static boolean solveMazeDfs(Position pos) {
        if (pos.equals(end)) {
            path.add(pos);
            return true;
        }
        
        if (visited.contains(pos) || pos.x < 0 || pos.x >= maze.length || 
            pos.y < 0 || pos.y >= maze[0].length || maze[pos.x][pos.y] == 1) {
            return false;
        }
        
        visited.add(pos);
        path.add(pos);
        
        // Try all 4 directions: up, down, left, right
        int[][] directions = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
        for (int[] dir : directions) {
            if (solveMazeDfs(new Position(pos.x + dir[0], pos.y + dir[1]))) {
                return true;
            }
        }
        
        path.remove(path.size() - 1);
        return false;
    }
    
    public static void main(String[] args) {
        // Maze: 0 = open, 1 = wall
        maze = new int[][] {
            {0, 1, 0, 0},
            {0, 1, 0, 1},
            {0, 0, 0, 0},
            {1, 1, 1, 0}
        };
        
        end = new Position(3, 3);
        solveMazeDfs(new Position(0, 0));
        System.out.println("Path: " + path);
    }
}
```

**Advantages**:
- Memory efficient for deep graphs
- Simple to implement recursively
- Finds path quickly in trees
- Good for topological sorting

**Disadvantages**:
- Can get stuck in deep branches (stack overflow risk)
- Doesn't find shortest path
- May use more memory than BFS for wide graphs

---

### 2. Breadth-First Search (BFS)

**Description**: Explores all nodes at the current depth level before moving to the next level. Explores neighbors before going deeper.

**Key Characteristics**:
- Uses Queue (FIFO)
- Explores all neighbors before going deeper
- Finds shortest path in unweighted graphs
- Higher memory usage for wide graphs

**Algorithm**:
```
function BFS(startNode):
    queue = empty Queue
    visited = empty Set
    queue.enqueue(startNode)
    visited.add(startNode)
    
    while queue is not empty:
        node = queue.dequeue()
        process node
        for each neighbor of node:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.enqueue(neighbor)
```

**Complexity**:
- **Time**: O(V + E) - Visit each vertex and edge once
- **Space**: O(V) - Queue can hold up to width of graph

**Use Cases**:
- **Shortest Path**: Find shortest path in unweighted graphs
- **Level Order Traversal**: Visit tree level by level
- **Social Networks**: Find friends at distance k
- **Web Crawler**: Explore pages breadth-first
- **Garbage Collection**: Mark-and-sweep phase
- **Game Solving**: Puzzle solving with minimum moves

**Code Example - Basic BFS**:
```java
import java.util.*;

public class BFS {
    public static List<Integer> bfs(Map<Integer, List<Integer>> graph, int start) {
        Set<Integer> visited = new HashSet<>();
        Queue<Integer> queue = new LinkedList<>();
        List<Integer> result = new ArrayList<>();
        
        queue.add(start);
        visited.add(start);
        
        while (!queue.isEmpty()) {
            int node = queue.poll();
            result.add(node);
            
            for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
                if (!visited.contains(neighbor)) {
                    visited.add(neighbor);
                    queue.add(neighbor);
                }
            }
        }
        
        return result;
    }
    
    public static void main(String[] args) {
        Map<Integer, List<Integer>> graph = new HashMap<>();
        graph.put(0, Arrays.asList(1, 2));
        graph.put(1, Arrays.asList(0, 3));
        graph.put(2, Arrays.asList(0, 4));
        graph.put(3, Arrays.asList(1));
        graph.put(4, Arrays.asList(2));
        
        System.out.println("BFS: " + bfs(graph, 0));  // Output: [0, 1, 2, 3, 4]
    }
}
```

**Code Example - Shortest Path**:
```java
import java.util.*;

public class ShortestPath {
    static class PathNode {
        String node;
        List<String> path;
        
        PathNode(String node, List<String> path) {
            this.node = node;
            this.path = new ArrayList<>(path);
        }
    }
    
    public static List<String> shortestPathBfs(Map<String, List<String>> graph, String start, String end) {
        if (start.equals(end)) {
            return Arrays.asList(start);
        }
        
        Set<String> visited = new HashSet<>();
        Queue<PathNode> queue = new LinkedList<>();
        
        List<String> startPath = new ArrayList<>();
        startPath.add(start);
        queue.add(new PathNode(start, startPath));
        visited.add(start);
        
        while (!queue.isEmpty()) {
            PathNode current = queue.poll();
            
            for (String neighbor : graph.getOrDefault(current.node, new ArrayList<>())) {
                if (neighbor.equals(end)) {
                    List<String> resultPath = new ArrayList<>(current.path);
                    resultPath.add(neighbor);
                    return resultPath;
                }
                
                if (!visited.contains(neighbor)) {
                    visited.add(neighbor);
                    List<String> newPath = new ArrayList<>(current.path);
                    newPath.add(neighbor);
                    queue.add(new PathNode(neighbor, newPath));
                }
            }
        }
        
        return null;  // No path found
    }
    
    public static void main(String[] args) {
        Map<String, List<String>> graph = new HashMap<>();
        graph.put("A", Arrays.asList("B", "C"));
        graph.put("B", Arrays.asList("A", "D", "E"));
        graph.put("C", Arrays.asList("A", "F"));
        graph.put("D", Arrays.asList("B"));
        graph.put("E", Arrays.asList("B", "F"));
        graph.put("F", Arrays.asList("C", "E"));
        
        List<String> path = shortestPathBfs(graph, "A", "F");
        System.out.println("Shortest path A to F: " + path);  // Output: [A, C, F]
    }
}
```

**Code Example - Level Order Tree Traversal**:
```java
import java.util.*;

public class LevelOrderTraversal {
    static class TreeNode {
        int val;
        TreeNode left, right;
        
        TreeNode(int val) {
            this.val = val;
        }
    }
    
    public static List<List<Integer>> levelOrderTraversal(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        
        if (root == null) {
            return result;
        }
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.add(root);
        
        while (!queue.isEmpty()) {
            int levelSize = queue.size();
            List<Integer> currentLevel = new ArrayList<>();
            
            for (int i = 0; i < levelSize; i++) {
                TreeNode node = queue.poll();
                currentLevel.add(node.val);
                
                if (node.left != null) {
                    queue.add(node.left);
                }
                if (node.right != null) {
                    queue.add(node.right);
                }
            }
            
            result.add(currentLevel);
        }
        
        return result;
    }
    
    public static void main(String[] args) {
        // Example tree:
        //      1
        //     / \
        //    2   3
        //   / \
        //  4   5
        
        TreeNode root = new TreeNode(1);
        root.left = new TreeNode(2);
        root.right = new TreeNode(3);
        root.left.left = new TreeNode(4);
        root.left.right = new TreeNode(5);
        
        System.out.println("Level order: " + levelOrderTraversal(root));
        // Output: [[1], [2, 3], [4, 5]]
    }
}
```

**Advantages**:
- Finds shortest path in unweighted graphs
- Suitable for level-based exploration
- Good for social network queries
- More reliable than DFS for certain problems

**Disadvantages**:
- Uses more memory than DFS (especially for wide graphs)
- Slower for deep narrow graphs
- Unnecessary for simple pathfinding in trees

---

### 3. Dijkstra's Algorithm (Best-First Search with Weights)

**Description**: Finds shortest path in weighted graphs with non-negative weights. Uses a priority queue to always explore the closest unvisited node.

**Algorithm**:
```
function Dijkstra(graph, start):
    distances = {node: infinity for each node}
    distances[start] = 0
    previous = {node: null for each node}
    unvisited = all nodes
    
    while unvisited is not empty:
        current = unvisited node with min distance
        
        if distances[current] == infinity:
            break
        
        for each neighbor of current:
            if neighbor in unvisited:
                newDistance = distances[current] + weight(current, neighbor)
                if newDistance < distances[neighbor]:
                    distances[neighbor] = newDistance
                    previous[neighbor] = current
        
        remove current from unvisited
    
    return distances, previous
```

**Complexity**:
- **Time**: O((V + E) log V) with min-heap
- **Space**: O(V)

**Use Cases**:
- **GPS Navigation**: Find shortest route
- **Network Routing**: OSPF protocol
- **Game Pathfinding**: NPC movement in games
- **Social Networks**: Degrees of separation

**Code Example**:
```java
import java.util.*;

public class Dijkstra {
    static class Edge {
        String node;
        int weight;
        Edge(String node, int weight) {
            this.node = node;
            this.weight = weight;
        }
    }
    
    static class Node implements Comparable<Node> {
        String name;
        int distance;
        
        Node(String name, int distance) {
            this.name = name;
            this.distance = distance;
        }
        
        @Override
        public int compareTo(Node other) {
            return this.distance - other.distance;
        }
    }
    
    public static Map<String, Integer> dijkstra(Map<String, List<Edge>> graph, String start) {
        Map<String, Integer> distances = new HashMap<>();
        Map<String, String> previous = new HashMap<>();
        Set<String> visited = new HashSet<>();
        PriorityQueue<Node> pq = new PriorityQueue<>();
        
        for (String node : graph.keySet()) {
            distances.put(node, Integer.MAX_VALUE);
            previous.put(node, null);
        }
        distances.put(start, 0);
        pq.add(new Node(start, 0));
        
        while (!pq.isEmpty()) {
            Node current = pq.poll();
            String currentNode = current.name;
            
            if (visited.contains(currentNode)) {
                continue;
            }
            visited.add(currentNode);
            
            if (current.distance > distances.get(currentNode)) {
                continue;
            }
            
            for (Edge edge : graph.getOrDefault(currentNode, new ArrayList<>())) {
                int distance = current.distance + edge.weight;
                
                if (distance < distances.get(edge.node)) {
                    distances.put(edge.node, distance);
                    previous.put(edge.node, currentNode);
                    pq.add(new Node(edge.node, distance));
                }
            }
        }
        
        return distances;
    }
    
    public static void main(String[] args) {
        // Weighted graph: {node: [(neighbor, weight), ...]}
        Map<String, List<Edge>> graph = new HashMap<>();
        graph.put("A", Arrays.asList(new Edge("B", 4), new Edge("C", 2)));
        graph.put("B", Arrays.asList(new Edge("C", 1), new Edge("D", 5)));
        graph.put("C", Arrays.asList(new Edge("D", 8), new Edge("E", 10)));
        graph.put("D", Arrays.asList(new Edge("E", 2)));
        graph.put("E", new ArrayList<>());
        
        Map<String, Integer> distances = dijkstra(graph, "A");
        System.out.println("Distances from A: " + distances);
        // Output: {A: 0, B: 4, C: 2, D: 7, E: 9}
    }
}
```

---

## Advanced Search Techniques

### 1. A* Search Algorithm

**Description**: Best-first search using heuristics. Combines actual cost from start with estimated cost to goal.

**Formula**: f(n) = g(n) + h(n)
- g(n) = actual cost from start to node n
- h(n) = heuristic estimated cost from n to goal

**Use Cases**:
- **Game Pathfinding**: A* is industry standard
- **Robotics**: Robot navigation with obstacles
- **Puzzle Solving**: 8-puzzle, N-puzzle

**Code Example - Grid Pathfinding**:
```java
import java.util.*;

public class AStarSearch {
    static class Node implements Comparable<Node> {
        int x, y, g, h, f;
        Node parent;
        
        Node(int x, int y, int g, int h) {
            this.x = x;
            this.y = y;
            this.g = g;
            this.h = h;
            this.f = g + h;
            this.parent = null;
        }
        
        @Override
        public int compareTo(Node other) {
            return this.f - other.f;
        }
    }
    
    static int heuristic(int x1, int y1, int x2, int y2) {
        // Manhattan distance heuristic
        return Math.abs(x1 - x2) + Math.abs(y1 - y2);
    }
    
    public static List<int[]> aStar(int[][] grid, int[] start, int[] goal) {
        Node startNode = new Node(start[0], start[1], 0, heuristic(start[0], start[1], goal[0], goal[1]));
        PriorityQueue<Node> openSet = new PriorityQueue<>();
        Set<String> closedSet = new HashSet<>();
        
        openSet.add(startNode);
        
        while (!openSet.isEmpty()) {
            Node current = openSet.poll();
            closedSet.add(current.x + "," + current.y);
            
            if (current.x == goal[0] && current.y == goal[1]) {
                List<int[]> path = new ArrayList<>();
                while (current != null) {
                    path.add(new int[]{current.x, current.y});
                    current = current.parent;
                }
                Collections.reverse(path);
                return path;
            }
            
            // Check 4 neighbors (up, down, left, right)
            int[][] directions = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
            for (int[] dir : directions) {
                int nx = current.x + dir[0];
                int ny = current.y + dir[1];
                
                if (nx < 0 || nx >= grid.length || ny < 0 || ny >= grid[0].length ||
                    grid[nx][ny] == 1 || closedSet.contains(nx + "," + ny)) {
                    continue;
                }
                
                int g = current.g + 1;
                int h = heuristic(nx, ny, goal[0], goal[1]);
                Node neighbor = new Node(nx, ny, g, h);
                neighbor.parent = current;
                
                openSet.add(neighbor);
            }
        }
        
        return null;  // No path found
    }
    
    public static void main(String[] args) {
        // Grid: 0 = walkable, 1 = obstacle
        int[][] grid = {
            {0, 0, 1, 0, 0},
            {0, 1, 0, 0, 1},
            {0, 0, 0, 1, 0},
            {1, 1, 0, 0, 0},
            {0, 0, 0, 1, 0}
        };
        
        List<int[]> path = aStar(grid, new int[]{0, 0}, new int[]{4, 4});
        System.out.println("A* path:");
        if (path != null) {
            for (int[] pos : path) {
                System.out.print("(" + pos[0] + "," + pos[1] + ") ");
            }
        }
    }
}
```

---

### 2. Bidirectional Search

**Description**: Simultaneously search from start and goal nodes, meeting in the middle. Can find solutions faster than single-directional search.

**Advantages**:
- Reduces search space significantly
- Can find solution faster when goal is known

**Use Case Example - Word Ladder**:
```java
import java.util.*;

public class WordLadderBidirectional {
    
    static Set<String> getNeighbors(String word, Set<String> wordSet) {
        Set<String> neighbors = new HashSet<>();
        char[] chars = word.toCharArray();
        
        for (int i = 0; i < chars.length; i++) {
            char oldChar = chars[i];
            for (char c = 'a'; c <= 'z'; c++) {
                if (c == oldChar) continue;
                chars[i] = c;
                String newWord = new String(chars);
                if (wordSet.contains(newWord)) {
                    neighbors.add(newWord);
                }
            }
            chars[i] = oldChar;
        }
        return neighbors;
    }
    
    public static List<String> wordLadderBidirectional(String start, String end, List<String> wordList) {
        if (!wordList.contains(end)) {
            return new ArrayList<>();
        }
        
        Set<String> wordSet = new HashSet<>(wordList);
        Queue<String> forwardQueue = new LinkedList<>();
        Queue<String> backwardQueue = new LinkedList<>();
        
        forwardQueue.add(start);
        backwardQueue.add(end);
        
        Map<String, Integer> forwardVisited = new HashMap<>();
        Map<String, Integer> backwardVisited = new HashMap<>();
        
        forwardVisited.put(start, 0);
        backwardVisited.put(end, 0);
        
        while (!forwardQueue.isEmpty() && !backwardQueue.isEmpty()) {
            // Forward search
            String node = forwardQueue.poll();
            for (String neighbor : getNeighbors(node, wordSet)) {
                if (backwardVisited.containsKey(neighbor)) {
                    // Path found - construct result if needed
                    return Arrays.asList(start + "->" + neighbor + "->" + end);
                }
                if (!forwardVisited.containsKey(neighbor)) {
                    forwardVisited.put(neighbor, forwardVisited.get(node) + 1);
                    forwardQueue.add(neighbor);
                }
            }
            
            // Backward search
            node = backwardQueue.poll();
            for (String neighbor : getNeighbors(node, wordSet)) {
                if (forwardVisited.containsKey(neighbor)) {
                    // Path found - construct result if needed
                    return Arrays.asList(start + "->" + neighbor + "->" + end);
                }
                if (!backwardVisited.containsKey(neighbor)) {
                    backwardVisited.put(neighbor, backwardVisited.get(node) + 1);
                    backwardQueue.add(neighbor);
                }
            }
        }
        
        return new ArrayList<>();
    }
    
    public static void main(String[] args) {
        List<String> wordList = Arrays.asList("hot", "dot", "dog", "lot", "log", "cog");
        List<String> result = wordLadderBidirectional("hit", "cog", wordList);
        System.out.println("Word ladder path: " + result);
    }
}
```

---

## Complexity Analysis

### Search Algorithm Comparison

| Algorithm | Time (Avg) | Time (Worst) | Space | Data Structure | Sorted? |
|-----------|-----------|--------------|-------|-----------------|---------|
| Linear Search | O(n) | O(n) | O(1) | Array/List | No |
| Binary Search | O(log n) | O(log n) | O(1) | Array | Yes |
| Jump Search | O(√n) | O(√n) | O(1) | Array | Yes |
| Interpolation Search | O(log log n) | O(n) | O(1) | Array | Yes |
| DFS | O(V + E) | O(V + E) | O(V) | Graph/Tree | N/A |
| BFS | O(V + E) | O(V + E) | O(V) | Graph/Tree | N/A |
| Dijkstra | O((V+E)logV) | O((V+E)logV) | O(V) | Weighted Graph | N/A |
| A* | O(b^d) | O(b^d) | O(b^d) | Graph | N/A |
| Binary Search Tree | O(log n) | O(n) | O(1) | BST | Yes |
| Hash Table | O(1) | O(n) | O(n) | Hash Table | N/A |

---

## Practical Use Cases

### Case Study 1: Social Network Friend Search

**Problem**: Find all friends within 2 degrees of separation

**Algorithm Choice**: BFS
- Starts from user node
- Explores level by level (friends, then friends-of-friends)
- Naturally stops at distance 2

```java
import java.util.*;

public class SocialNetworkSearch {
    
    static class UserNode {
        String user;
        int distance;
        
        UserNode(String user, int distance) {
            this.user = user;
            this.distance = distance;
        }
    }
    
    public static List<String> findFriendsDistanceK(String user, Map<String, List<String>> graph, int k) {
        Set<String> visited = new HashSet<>();
        Queue<UserNode> queue = new LinkedList<>();
        List<String> result = new ArrayList<>();
        
        visited.add(user);
        queue.add(new UserNode(user, 0));
        
        while (!queue.isEmpty()) {
            UserNode current = queue.poll();
            
            if (current.distance == k) {
                result.add(current.user);
                continue;
            }
            
            for (String friend : graph.getOrDefault(current.user, new ArrayList<>())) {
                if (!visited.contains(friend)) {
                    visited.add(friend);
                    queue.add(new UserNode(friend, current.distance + 1));
                }
            }
        }
        
        return result;
    }
    
    public static void main(String[] args) {
        Map<String, List<String>> socialGraph = new HashMap<>();
        socialGraph.put("Alice", Arrays.asList("Bob", "Charlie"));
        socialGraph.put("Bob", Arrays.asList("Alice", "David", "Eve"));
        socialGraph.put("Charlie", Arrays.asList("Alice", "Frank"));
        socialGraph.put("David", Arrays.asList("Bob"));
        socialGraph.put("Eve", Arrays.asList("Bob", "Frank"));
        socialGraph.put("Frank", Arrays.asList("Charlie", "Eve"));
        
        List<String> friends = findFriendsDistanceK("Alice", socialGraph, 2);
        System.out.println("Friends within distance 2: " + friends);
    }
}
```

---

### Case Study 2: Game NPC Pathfinding

**Problem**: Move NPC from current position to target avoiding obstacles

**Algorithm Choice**: A*
- Finds optimal path quickly
- Heuristic guides search toward goal
- Best for real-time gaming

```java
// See A* example above - widely used in game engines
// Used by popular game engines like Unity and Unreal Engine
```

---

### Case Study 3: Database Index Search

**Problem**: Find record with ID 50000 in sorted index of 1 million records

**Algorithm Choice**: Binary Search
- Extremely fast: ~20 comparisons vs 500,000
- Data is indexed and sorted
- O(log n) complexity

```java
// Binary search would find this in log₂(1,000,000) ≈ 20 steps
// int recordIndex = binarySearch(database, 50000);
```

---

### Case Study 4: Maze Solving with Unknown Exit

**Problem**: Find exit from maze without knowing location

**Algorithm Choice**: DFS
- Explores deeply to find any path
- Less memory intensive than BFS
- Works well when exit is deep

```java
// See maze solving DFS example above
// solveMazeDfs(maze, startPosition);
```

---

### Case Study 5: Shortest Route Navigation

**Problem**: Find shortest route with traffic weights

**Algorithm Choice**: Dijkstra's Algorithm
- Handles weighted edges (traffic/distance)
- Guarantees shortest path
- Non-negative weights requirement

```java
// See Dijkstra example above
// Used in GPS, Google Maps, routing protocols
// dijkstra(graph, startLocation);
```

---

### Case Study 6: Autocomplete / Prefix Search

**Problem**: Find all words starting with "pre"

**Algorithm Choice**: Trie + DFS or specialized tree search
- Trie structure optimized for prefix queries
- DFS to explore all matching branches
- Very efficient: O(m + n) where m is prefix length, n is matches

```java
import java.util.*;

public class TriePrefixSearch {
    
    static class TrieNode {
        Map<Character, TrieNode> children;
        boolean isWord;
        
        TrieNode() {
            children = new HashMap<>();
            isWord = false;
        }
    }
    
    static void dfsPrefixSearch(TrieNode node, String prefix, List<String> results) {
        for (Map.Entry<Character, TrieNode> entry : node.children.entrySet()) {
            char ch = entry.getKey();
            TrieNode childNode = entry.getValue();
            
            if (childNode.isWord) {
                results.add(prefix + ch);
            }
            dfsPrefixSearch(childNode, prefix + ch, results);
        }
    }
    
    public static void main(String[] args) {
        TrieNode root = new TrieNode();
        
        // Build a simple trie with words
        String[] words = {"apple", "app", "apricot", "apply", "appreciate"};
        
        for (String word : words) {
            TrieNode current = root;
            for (char c : word.toCharArray()) {
                current.children.putIfAbsent(c, new TrieNode());
                current = current.children.get(c);
            }
            current.isWord = true;
        }
        
        // Find all words starting with "app"
        List<String> results = new ArrayList<>();
        TrieNode node = root;
        String prefix = "app";
        
        for (char c : prefix.toCharArray()) {
            if (node.children.containsKey(c)) {
                node = node.children.get(c);
            } else {
                System.out.println("No words with prefix: " + prefix);
                return;
            }
        }
        
        dfsPrefixSearch(node, prefix, results);
        System.out.println("Words starting with 'app': " + results);
    }
}
```

---

### Case Study 7: Cycle Detection in Code Dependencies

**Problem**: Detect circular dependencies in project modules

**Algorithm Choice**: DFS with color marking
- DFS can detect back edges indicating cycles
- Used in topological sorting
- Critical for build systems

```java
import java.util.*;

public class CycleDetection {
    static final int WHITE = 0, GRAY = 1, BLACK = 2;
    
    static boolean dfs(String node, Map<String, List<String>> graph, Map<String, Integer> color) {
        color.put(node, GRAY);
        
        for (String neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (color.get(neighbor) == GRAY) {
                return true;  // Back edge found - cycle!
            }
            if (color.getOrDefault(neighbor, WHITE) == WHITE && dfs(neighbor, graph, color)) {
                return true;
            }
        }
        
        color.put(node, BLACK);
        return false;
    }
    
    public static boolean hasCycle(Map<String, List<String>> graph) {
        Map<String, Integer> color = new HashMap<>();
        for (String node : graph.keySet()) {
            color.put(node, WHITE);
        }
        
        for (String node : graph.keySet()) {
            if (color.get(node) == WHITE) {
                if (dfs(node, graph, color)) {
                    return true;
                }
            }
        }
        return false;
    }
    
    public static void main(String[] args) {
        // Example: dependency graph
        Map<String, List<String>> graph = new HashMap<>();
        graph.put("A", Arrays.asList("B"));
        graph.put("B", Arrays.asList("C"));
        graph.put("C", Arrays.asList("D"));
        graph.put("D", new ArrayList<>());
        
        System.out.println("Has cycle: " + hasCycle(graph));  // Output: false
        
        // Add cycle
        graph.get("D").add("B");  // Creates cycle: B -> C -> D -> B
        System.out.println("Has cycle after adding edge: " + hasCycle(graph));  // Output: true
    }
}
```

---

### Case Study 8: Web Crawler

**Problem**: Index all pages on website starting from homepage

**Algorithm Choice**: BFS
- Explores breadth-first across domains
- Good for uniform exploration
- Can limit crawl depth easily

```java
import java.util.*;

public class WebCrawler {
    
    static Set<String> getLinks(String url) {
        // Simulate getting links from a page
        // In real application, you would parse HTML content
        Set<String> links = new HashSet<>();
        
        if (url.equals("https://example.com")) {
            links.add("https://example.com/page1");
            links.add("https://example.com/page2");
        } else if (url.equals("https://example.com/page1")) {
            links.add("https://example.com/page3");
        } else if (url.equals("https://example.com/page2")) {
            links.add("https://example.com/page4");
        }
        
        return links;
    }
    
    static boolean isSameDomain(String url1, String url2) {
        return url1.split("/")[2].equals(url2.split("/")[2]);
    }
    
    public static List<String> webCrawler(String startUrl, int maxPages) {
        Set<String> visited = new HashSet<>();
        Queue<String> queue = new LinkedList<>();
        List<String> pages = new ArrayList<>();
        
        queue.add(startUrl);
        
        while (!queue.isEmpty() && pages.size() < maxPages) {
            String url = queue.poll();
            
            if (visited.contains(url)) {
                continue;
            }
            
            visited.add(url);
            pages.add(url);
            
            // Get links from current page
            for (String link : getLinks(url)) {
                if (!visited.contains(link) && isSameDomain(link, startUrl)) {
                    queue.add(link);
                }
            }
        }
        
        return pages;
    }
    
    public static void main(String[] args) {
        List<String> crawledPages = webCrawler("https://example.com", 10);
        System.out.println("Crawled pages: " + crawledPages);
    }
}
```

---

## Algorithm Selection Decision Tree

```
Do you have a graph/tree to search?
├─ NO: Searching a sequence?
│  ├─ Unsorted? → Linear Search
│  ├─ Sorted? 
│  │  ├─ Random access? → Binary Search
│  │  └─ Sequential only? → Jump Search
│  └─ Very large with hashing? → Hash Table
│
├─ YES: What type?
│  ├─ General graph?
│  │  ├─ Finding shortest path (unweighted)? → BFS
│  │  ├─ Finding shortest path (weighted)? → Dijkstra
│  │  ├─ Need ALL nodes? → BFS or DFS
│  │  ├─ Memory constrained? → DFS
│  │  ├─ Need ALL paths? → DFS with backtracking
│  │  ├─ Cycle detection? → DFS with coloring
│  │  └─ Topological sort? → DFS
│  │
│  └─ Grid/Path with heuristics?
│     └─ → A* Search
│
└─ Searching with specific goal?
   ├─ One endpoint known well? → Bidirectional Search
   └─ Goal can guide search? → Best-First / A*
```

---

## Summary

**Choose based on:**
1. **Data Structure**: Array, List, Tree, Graph
2. **Data Properties**: Sorted, Weighted, Directed
3. **Problem Type**: Path-finding, Searching, Traversal
4. **Performance Needs**: Speed vs Memory
5. **Problem Constraints**: Size, complexity, real-time requirements

Each algorithm has evolved for specific scenarios. Master them all, but remember: **the best algorithm is the one that solves your specific problem efficiently.**

