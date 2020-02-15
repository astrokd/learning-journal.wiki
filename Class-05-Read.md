### Resources
- [Read: Linked Lists](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html)

# Linked Lists
Are **Nodes** linked with a pointer to the next Node, the last node pointer is null (aka Tail).  The first node in the list is called the **Head**

- [Read: What’s a Linked List, Anyway pt1](https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d)

- [Read: What’s a Linked List, Anyway pt2](https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996)


**From class** - Link list in JS
```javascript
class Node {
  constructor(valve, next) {
    this.value = value;
    this.next = next;
  }
}

class LinkedList {
  constructor(head) {
    this.head = head;
  }

  append(node) {
    let current = this.head;
    while(current.next !== null) {
      current = current.next;
    }
      current.next = node;
  }
}

const a = new Node(a, new Node(b,null));

```
