
### Resources
- Read [Intro to Hash Tables](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-30/resources/Hashtables.html)
  - **What are they**
    - Hashtables are a data structure that uses a key-value pair to store data, the key is encoded or hashed to a number and stored in the data structure, this way it can be found at O(1) time.
    - Hashtables are fast because of arrays index locate ability allows direct access to the value in the array's index.  Items are placed precisely based on their key.
    - To find a value in a hashtable the key is run through a hash table that returns the index number the value is at.
  - **Structure**
    - Hash codes are deterministic, the out of a hash function is only determined by their input, there is no randomness.
    - Creating a hash from a key can be done by multiply the ASCII values together, multiply by a prime number, use modulo.
    - Each bucket in an array can hold a key-value pair where the index in the array is a hash of the key.
  - **Collisions**
    - Collisions occur when more than one key hashes to the same index in the array.
    - Collisions are dealt with by placing the data at the index inside a linked list.  The entire key-value pair is stored in a node of the linked-list and when the hash resolves to a linked list in the bucket the link list can then be searched for the exact key.
  - **Bucket Size**
    - Hashtables with few buckets will be dense and have many collisions.
    - Hashtables with many buckets will be sparse and have a lot of empty space.
- Watch [what is a hash table?](https://www.youtube.com/watch?v=MfhjkfocRR0)
- Read [basics of hash tables](https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/)
- Skim [hash table wiki](https://en.wikipedia.org/wiki/Hash_table)