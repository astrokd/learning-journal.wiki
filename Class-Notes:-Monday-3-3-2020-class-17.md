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