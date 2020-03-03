Class 16 code challenge
9:03 . How to create a new tree

create new tree while creating 

9:11 how to think recursively
a tree is a recursive date structure

Base case: null is a tree
Induction: a node is a tree
```javascript
function fizzBuzzTree( node ) {
   if(node === null) return null

   let fizzVal = fizzify( node.value )

   let newNode = new TreeNode(fizzVal)



return newNode
}
```

9:30 context switch 

9:39

fizzbuzztree helper


try not to right a function inside another function

9:42 when to be recursive and when not to be recursive

base case and induction

Dynamic programming use space to trade off time