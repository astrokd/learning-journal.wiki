## Stacks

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