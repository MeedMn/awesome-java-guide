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

### 1. Linear Search

**Time**: O(n) | **Space**: O(1) | **Sorted**: No

**When to Use**: Small unsorted lists, linked lists, when random access unavailable

```java
public class LinearSearch {
    public static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) return i;
        }
        return -1;
    }
}
```

---

### 2. Binary Search

**Time**: O(log n) | **Space**: O(1) | **Sorted**: Yes ✓

**When to Use**: Sorted arrays, databases, finding insertion points

```java
public class BinarySearch {
    public static int binarySearch(int[] sortedArr, int target) {
        int left = 0, right = sortedArr.length - 1;
        while (left <= right) {
            int mid = (left + right) / 2;
            if (sortedArr[mid] == target) return mid;
            else if (sortedArr[mid] < target) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
    }
}
```

---

### 3. Jump Search

**Time**: O(√n) | **Space**: O(1) | **Sorted**: Yes ✓

**When to Use**: Iterator-only access, hardware optimization

```java
public class JumpSearch {
    public static int jumpSearch(int[] sortedArr, int target) {
        int n = sortedArr.length;
        int step = (int) Math.sqrt(n);
        int prev = 0;
        
        while (sortedArr[Math.min(step, n) - 1] < target) {
            prev = step;
            step += (int) Math.sqrt(n);
            if (prev >= n) return -1;
        }
        
        while (sortedArr[prev] < target) {
            prev++;
            if (prev == Math.min(step, n)) return -1;
        }
        
        return sortedArr[prev] == target ? prev : -1;
    }
}
```

---

## Graph/Tree Search Algorithms

### 1. Depth-First Search (DFS)

**Time**: O(V + E) | **Space**: O(V) | **Best For**: Cycles, topological sort, backtracking

```java
public class DFS {
    public static void dfsRecursive(Map<Integer, List<Integer>> graph, Integer node, Set<Integer> visited) {
        visited.add(node);
        System.out.print(node + " ");
        
        for (Integer neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                dfsRecursive(graph, neighbor, visited);
            }
        }
    }
}
```

### 1.1 Maze Solver (DFS Application)

```java
public class MazeSolver {
    static class Position {
        int x, y;
        Position(int x, int y) { this.x = x; this.y = y; }
        // ... equals and hashCode implementation
    }
    
    public static boolean solveMazeDfs(Position pos, int[][] maze, Position end, Set<Position> visited, List<Position> path) {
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
        
        int[][] directions = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
        for (int[] dir : directions) {
            if (solveMazeDfs(new Position(pos.x + dir[0], pos.y + dir[1]), maze, end, visited, path)) {
                return true;
            }
        }
        
        path.remove(path.size() - 1);
        return false;
    }
}
```

---

### 2. Breadth-First Search (BFS)

**Time**: O(V + E) | **Space**: O(V) | **Best For**: Shortest path (unweighted), level-order

```java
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
}
```

### 2.1 Shortest Path (BFS Application)

```java
public static List<String> shortestPathBfs(Map<String, List<String>> graph, String start, String end) {
    if (start.equals(end)) return Arrays.asList(start);
    
    Set<String> visited = new HashSet<>();
    Queue<Pair<String, List<String>>> queue = new LinkedList<>();
    
    List<String> startPath = new ArrayList<>();
    startPath.add(start);
    queue.add(new Pair<>(start, startPath));
    visited.add(start);
    
    while (!queue.isEmpty()) {
        var current = queue.poll();
        
        for (String neighbor : graph.getOrDefault(current.getKey(), new ArrayList<>())) {
            if (neighbor.equals(end)) {
                List<String> resultPath = new ArrayList<>(current.getValue());
                resultPath.add(neighbor);
                return resultPath;
            }
            
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                List<String> newPath = new ArrayList<>(current.getValue());
                newPath.add(neighbor);
                queue.add(new Pair<>(neighbor, newPath));
            }
        }
    }
    
    return null;
}
```

---

### 3. Dijkstra's Algorithm

**Time**: O((V + E) log V) | **Space**: O(V) | **Best For**: Weighted graphs, GPS/Maps

```java
public class Dijkstra {
    static class Edge {
        String node;
        int weight;
        Edge(String node, int weight) { this.node = node; this.weight = weight; }
    }
    
    static class Node implements Comparable<Node> {
        String name;
        int distance;
        Node(String name, int distance) { this.name = name; this.distance = distance; }
        @Override
        public int compareTo(Node other) { return this.distance - other.distance; }
    }
    
    public static Map<String, Integer> dijkstra(Map<String, List<Edge>> graph, String start) {
        Map<String, Integer> distances = new HashMap<>();
        Set<String> visited = new HashSet<>();
        PriorityQueue<Node> pq = new PriorityQueue<>();
        
        for (String node : graph.keySet()) {
            distances.put(node, Integer.MAX_VALUE);
        }
        distances.put(start, 0);
        pq.add(new Node(start, 0));
        
        while (!pq.isEmpty()) {
            Node current = pq.poll();
            if (visited.contains(current.name)) continue;
            visited.add(current.name);
            
            for (Edge edge : graph.getOrDefault(current.name, new ArrayList<>())) {
                int newDistance = current.distance + edge.weight;
                if (newDistance < distances.get(edge.node)) {
                    distances.put(edge.node, newDistance);
                    pq.add(new Node(edge.node, newDistance));
                }
            }
        }
        
        return distances;
    }
}
```

---

## Advanced Techniques

### 1. A* Search Algorithm

**Formula**: f(n) = g(n) + h(n)
- **g(n)** = actual cost from start to node
- **h(n)** = heuristic estimate to goal

**Best For**: Game pathfinding, robotics, puzzle solving

```java
public class AStarSearch {
    static class Node implements Comparable<Node> {
        int x, y, g, h, f;
        Node parent;
        
        Node(int x, int y, int g, int h) {
            this.x = x; this.y = y; this.g = g; this.h = h;
            this.f = g + h;
        }
        
        @Override
        public int compareTo(Node other) { return this.f - other.f; }
    }
    
    static int heuristic(int x1, int y1, int x2, int y2) {
        return Math.abs(x1 - x2) + Math.abs(y1 - y2); // Manhattan distance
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
            
            int[][] directions = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
            for (int[] dir : directions) {
                int nx = current.x + dir[0], ny = current.y + dir[1];
                if (nx >= 0 && nx < grid.length && ny >= 0 && ny < grid[0].length &&
                    grid[nx][ny] == 0 && !closedSet.contains(nx + "," + ny)) {
                    
                    int g = current.g + 1;
                    int h = heuristic(nx, ny, goal[0], goal[1]);
                    Node neighbor = new Node(nx, ny, g, h);
                    neighbor.parent = current;
                    openSet.add(neighbor);
                }
            }
        }
        
        return null;
    }
}
```

---

## Complexity Comparison

| Algorithm | Time | Space | Sorted | Best Use Case |
|-----------|------|-------|--------|---|
| Linear | O(n) | O(1) | No | Small lists, linked lists |
| Binary | O(log n) | O(1) | Yes ✓ | Large sorted arrays |
| Jump | O(√n) | O(1) | Yes ✓ | Iterator-only access |
| DFS | O(V+E) | O(V) | N/A | Cycles, topological sort |
| BFS | O(V+E) | O(V) | N/A | Shortest path (unweighted) |
| Dijkstra | O((V+E)logV) | O(V) | N/A | Weighted graphs, GPS |
| A* | O(b^d) | O(b^d) | N/A | Game pathfinding |

---

## Real-World Use Cases

### Social Network Friend Search
**Problem**: Find friends within 2 degrees  
**Solution**: BFS - explores level by level

### Game Pathfinding  
**Problem**: Move NPC avoiding obstacles  
**Solution**: A* - optimal path with heuristics

### Database Queries
**Problem**: Find ID in 1M records  
**Solution**: Binary Search - ~20 comparisons vs 500K

### Maze Solving
**Problem**: Find exit from maze  
**Solution**: DFS - memory efficient

### GPS Navigation
**Problem**: Shortest route with traffic  
**Solution**: Dijkstra - handles weights

### Autocomplete
**Problem**: Find words with prefix "app"  
**Solution**: Trie + DFS - O(m + n)

### Dependency Check
**Problem**: Detect circular dependencies  
**Solution**: DFS with coloring - back edge detection

### Web Crawler
**Problem**: Index all pages  
**Solution**: BFS - breadth-first exploration

---

## Algorithm Selection Guide

```
START: What are you searching?

├─ Sequence (Array/List)?
│  ├─ Unsorted → Linear Search
│  ├─ Sorted & Random Access → Binary Search
│  └─ Sorted & Sequential → Jump Search
│
├─ Graph/Network?
│  ├─ Shortest Path?
│  │  ├─ Unweighted → BFS
│  │  └─ Weighted → Dijkstra
│  ├─ Need Cycles? → DFS with coloring
│  ├─ Topological Sort? → DFS
│  └─ All Paths? → DFS with Backtracking
│
└─ Grid with Goal?
   ├─ No Heuristic → BFS
   └─ Can Estimate Distance → A*
```

---

## Key Takeaways

✅ **Choose wisely**: Algorithm selection directly impacts performance  
✅ **Data matters**: Sorted vs unsorted, dense vs sparse  
✅ **Trade-offs**: Time vs space, optimality vs speed  
✅ **Verify complexity**: Always check Big O before implementing  
✅ **Test edge cases**: Empty input, single element, cycles  

The best algorithm solves your problem efficiently within your constraints.

