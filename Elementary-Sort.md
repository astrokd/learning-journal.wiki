# Elementary Sort


- Selection Sort
  - [codefellows Seletion sort BLOG](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-26/solutions/BLOG)
- Insertion Sort
  - [wikipedia Insertion_sort](https://en.wikipedia.org/wiki/Insertion_sort)
  - **Psuedo Code**
```
  InsertionSort(int[] arr)
  
    FOR i = 1 to arr.length
    
      int j <-- i - 1
      int temp <-- arr[i]
      
      WHILE j >= 0 AND temp < arr[j]
        arr[j + 1] <-- arr[j]
        j <-- j - 1
        
      arr[j + 1] <-- temp
```

- Merge Sort
  - [wikipedia Merge_sort](https://en.wikipedia.org/wiki/Merge_sort)

- Quick Sort
  - [wikipedia Quicksort](https://en.wikipedia.org/wiki/Quicksort)