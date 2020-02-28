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
There are 2 categories of traversals, Depth first and Breadth first

### Depth First
 - Pre-order: root >> left >> right .   (root first)
 - In-order: left >> root >> right
 - Post-order: left >> right >> root

A common way to traverse a tree is to use recursion.

#### Pre-order
```go
ALGORITHM preOrder(root)
  OUTPUT <-- root.value
  if root.left is not NULL
      preOrder(root.left)
  if root.right is not NULL
      preOrder(root.right)
```
