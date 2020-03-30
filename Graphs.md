# Graphs
[codefellows.github.io graphs](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/graphs.html)

![Graph-example](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/UndirectedGraph.PNG)

**A graph is a non-linear data structure**

- Terminology
  - Vertex - also called a node, is a data object that can zero or more adjacent vertices.
  - Edge - an edge is a connection between two nodes.
  - Neighbor - the neighbors of a node are its adjacent nodes connected via an edge.
  - Degree - the number of edges connected t a vertex.

## Directed vs Undirected

- Undirected Graphs
  - graphs where each edge is bi-directional

- Directed Graphs (Digraph)
  - where every edge is directed

## Complete vs Connected vs Disconnected

- Complete Graphs
  - All Nodes are connected to all other nodes
- Connected Graphs
  - Where all nodes have at least one edge
- Disconnected
  - Where some nodes do not have edges

## Acyclic vs Cyclic

- Acyclic Graph
  - A directed graph that when traversed you can not end up back at the node you started on.
- Cyclic Graphs
  - The cyclic graph is a graph that has cycles, you can end up where you started.

## Graph Representation

- Adjacency Matrix
  - represented by a 2-dimensional array
    - Where each row and column represent a vertex/node of the data structure.
    - A **sparse** graph is when there are few connections
    - A **dense** graph is when there are many connections

![Adjacency-Matrix-example](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/AdjMatrix.PNG)

- Adjacency List
  - Most common representation, 
  - a collection of linked lists or array that lists all other connected vertexes.

![Adjacency-List-example](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/AdjList.PNG)

## Weighted Graphs
> A weighted graph is a graph with numbers assigned to its edges. These numbers are called weights.

## Traversals

- Breadth First

```
ALGORITHM BreadthFirst(vertex)
    DECLARE nodes <-- new List()
    DECLARE breadth <-- new Queue()
    breadth.Enqueue(vertex)

    while (breadth is not empty)
        DECLARE front <-- breadth.Dequeue()
        nodes.Add(front)

        for each child in front.Children
            if(child is not visited)
                child.Visited <-- true
                breadth.Enqueue(child)   

    return nodes;
```

- Depth First

The algorithm for a depth first traversal is as follows:

 - Push the root node into the stack
 - Start a while loop while the stack is not empty
 - Peek at the top node in the stack
 - If the top node has unvisited children, mark the top node as visited, and then Push any unvisited children back into the stack.
 - If the top node does not have any unvisited children, Pop that node off the stack
repeat until the stack is empty.

## Real World Uses of Graphs

- GPS and Mapping
- Driving Directions
- Social Networks
- Airline Traffic
- Netflix uses graphs for suggestions of products
