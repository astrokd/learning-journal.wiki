# Linked Lists

[https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html)

### Resources
- [Read: Linked Lists](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html)

# Linked Lists
Linked Lists are a type of Data Structure made up of **Nodes** that have a pointer to the next Node in the list, the last node pointer is null (aka Tail).  The first node in the list is called the **Head**

Two types of Linked Lists are **Singly** and **Doubly**, Singly only points to the next node in the list and Doubly points to the next and previous.

![SinglyLinkedList](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/images/LinkedList1.PNG)

When Traversing a link list we use a **while loop** and rely on next to lead to the next Node or end the loop.

**Includes**

Pseudo code for a method that checks if a value is included in a linked list.
```
ALGORTIHM Includes (value)
		// INPUT <-- integer value
		// OUTPUT <-- boolean
			
			Current <-- Head

			WHILE Current is not NULL
				IF Current.Value is equal to value
					return TRUE

				Current <-- Current.Next

			return FALSE
```
Big O of Time for above is O(n) because it might travers the whole list.
Big O of Space for above is O(1) because there is no additional space used.



**Adding**
Pseudo code for a method that add to a linked list
```
ALGORITHM Add(newNode)
		// INPUT <-- Node to add 
		// OUTPUT<-- No output

			Current <-- Head
			newNode.Next <-- Head
			Head <-- newNode
			Current <-- Head
```
Big O here is O(1)

- [Read: What’s a Linked List, Anyway pt1](https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d)

> Abstraction isn’t magic, it’s just the simplicity of hiding away things that you don’t need to see or deal with all of the time. 

### Linked List Advantages
Linked list don't need contiguous memory allocation
Linked Lists are **dynamic data structures**


- [Read: What’s a Linked List, Anyway pt2](https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996)

![https://miro.medium.com/max/3028/1*FC0XX0-9Vx7yCS0dTS2Zrw.jpeg](https://miro.medium.com/max/3028/1*FC0XX0-9Vx7yCS0dTS2Zrw.jpeg)

- **O(n<sup>2</sup>)** ----> exponentially sloping line : space and time grows exponentially.
- **O(n)** ----> sloping straight line : linear :: as the size of the input grows the space and time grows linearly.
- **O(1)** ----> flat line : constant time :: it always takes the same amount of time to run this algorithm.

To grow a linked you need to rearrange pointers.  To add a new value to a link list we need to find the head, make node with new value and pointer to first (head) node in list. 

### Linked list Cons
Efficient to add and remove most elements but slow to search for single element.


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
