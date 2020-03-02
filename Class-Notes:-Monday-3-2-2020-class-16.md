9:02 . Binary Search Tree
sorted left to right

every left child < parent
every right child > parent

Every node in tree that starts with a nodes left child is < that node

9:07 code challenge
write algorithm to tell if a tree is a binary search tree

function isBST(treeNodeRoot) {
  compareArr = []

 function traverseTree (node)
   if node === null return null
   
   if node.left
     traverseTree(node.left)

   compareArr.push(node.value)

   if node.right
     traverseTree(node.right)
   return true
  }
  traverseTree(treeNodeRoot)
  while compareArr[i} < comapareArr[i+1]
return 

}

10:40 code challenge class 16 fizz buzz tree

10:43 Event driven programming

10:50 Node has its own event system
