[https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/stacks_and_queues.html](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/stacks_and_queues.html)

## Stacks

Is a data structure that consists of nodes that each node references the next node.

### terminology
- Push - nodes put into the stack are pushed - O(1)
- Pop - nodes removed from stack are said to be popped, - O(1) - pop on an empty stack returns null
- Top - the top of the stack
- Peek - to peek is to view the top node - O(1)

#### Stacks follow these concepts
- **FILO** First In Last Out
- **LIFO** Last In First Out

### Stack Visualization
![Stack visual](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/stack1.PNG)

## Queues

### terminology
- Enqueue - add to queue
- Dequeue - remove from queue
- Front - front of queue
- Rear - last node in queue
- Peek - to peek is to view the top or Front node 

#### Queues follow these concepts
- **FIFO** First In First Out
- **LIFO** Last In Last Out

### Queue Visualization
![Queue visual](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/images/Queue.PNG)


-------------------

Stacks
A recursive data structure

**FILO** == First in Last out

Has a top and everything else

### Methods

- peek == get top of stack with stack.storage[0]
- pop == remove from top of stack using [array shift](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- push == add to top of stack using [array unshift](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)

[Table generator](https://www.tablesgenerator.com/markdown_tables)

| Stack     | Array         | Linked List |
|-----------|---------------|-------------|
| peek()    | this.top      |             |
| pop()     | .shift()      |             |
| push(val) | .unshift(val) |             |
| isEmpty() | .length !== 0 |             |

## Queue
a non-recursive data structure

**FIFO** == First in First out

Has a Front, Back, and everything else

### Methods

- peek == get front of queue with queue.storage[0]
- enqueue == add to back using [array push](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
- dequeue == remove from front using [array shift](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)

| Queue        | Array         | Linked List |
|--------------|---------------|-------------|
| peek()       | this.front    |             |
| dequeue()    | .shift()      |             |
| enqueue(val) | .push(val)    |             |
| isEmpty()    | .length !== 0 |             |