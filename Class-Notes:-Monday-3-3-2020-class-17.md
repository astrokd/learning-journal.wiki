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

10:06 
10:10 it is possible to call code somewhere else without knowing what the methods
buffer is just a sequence of bytes
trim removes white space
10:17 linefeed

10:25 promisify async aeaits a function

10:29 try catch in async await function

10:40 testing for files

10:48 live test with node app.js

make app to server then a client
client will connect tp the sever
