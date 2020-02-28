[https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html)

# Trees

### Common Terms
- Node - a individual item that makes up the data structure
- Root - The top or first Node in the tree
- Left Child - the node that is to the left of the root or node
- Right Child - the node that is positioned to the right of a root or node
- Edge - the edge in a tree is the link between a parent and child node
- Leaf - a leaf is a node with no children
- Height - is the number of edges from the root to the bottommost node

### Tree Visual
![sample tree](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree1.PNG)

## Traversals
There are 2 categories of traversals, Depth first and Breadth first.  A common way to traverse a tree is to use recursion.

### Depth First
 - Pre-order: root >> left >> right .   (root first)
 - In-order: left >> root >> right
 - Post-order: left >> right >> root

#### Pre-order Pseudocode
```go
ALGORITHM preOrder(root)
  OUTPUT <-- root.value
  if root.left is not NULL
      preOrder(root.left)
  if root.right is not NULL
      preOrder(root.right)
```

A Call Stack is used to keep track of the nodes in the tree while traversing.

### Breadth First

#### Pseudocode
```go
ALGORITHM breadthFirst(root)
// INPUT  <-- root node
// OUTPUT <-- front node of queue to console

  Queue breadth <-- new Queue()
  breadth.enqueue(root)

  while breadth.peek()
    node front = breadth.dequeue()
    OUTPUT <-- front.value

    if front.left is not NULL
      breadth.enqueue(front.left)

    if front.right is not NULL
      breadth.enqueue(front.right)
```

## Binary Trees
A Binary Search Tree (BST) is a tree that has a structure attached to it, large values are placed to the right of the node and smaller to the left.

### Big O
The Big O time complexity of a BST operation is O(h), h == height.
The Big O space complexity of a BST operation is O(1), no space is allocated during the search.
