# Elementary Sort


- Selection Sort
  - [codefellows Seletion sort BLOG](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-26/solutions/BLOG)
  - Big O Complexity
    - Time O(n^2)
    - Space O(1)
### Insertion Sort
  - [wikipedia Insertion_sort](https://en.wikipedia.org/wiki/Insertion_sort)
  - Big O Complexity
    - Time worst O(n^2) : best O(n)
    - Space O(1)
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

### Merge Sort
  - [wikipedia Merge_sort](https://en.wikipedia.org/wiki/Merge_sort)
  - Big O Complexity
    - Time O(n log(n))
    - Space O(n)
  - **Psuedo Code**
```
ALGORITHM Mergesort(arr)
    DECLARE n <-- arr.length
           
    if n > 1
      DECLARE mid <-- n/2
      DECLARE left <-- arr[0...mid]
      DECLARE right <-- arr[mid...n]
      // sort the left side
      Mergesort(left)
      // sort the right side
      Mergesort(right)
      // merge the sorted left and right sides together
      Merge(left, right, arr)

ALGORITHM Merge(left, right, arr)
    DECLARE i <-- 0
    DECLARE j <-- 0
    DECLARE k <-- 0

    while i < left.length && j < right.length
        if left[i] <= right[j]
            arr[k] <-- left[i]
            i <-- i + 1
        else
            arr[k] <-- right[j]
            j <-- j + 1
            
        k <-- k + 1

    if i = left.length
       set remaining entries in arr to remaining values in right
    else
       set remaining entries in arr to remaining values in left
```

### Quick Sort
  - [wikipedia Quicksort](https://en.wikipedia.org/wiki/Quicksort)
  - Big O Complexity
    - Time worst O(n^2) : best O(n log(n))
    - Space O(n)
  - **Psuedo Code**
```
ALGORITHM QuickSort(arr, left, right)
    if left < right
        // Partition the array by setting the position of the pivot value 
        DEFINE position <-- Partition(arr, left, right)
        // Sort the left
        QuickSort(arr, left, position - 1)
        // Sort the right
        QuickSort(arr, position + 1, right)

ALGORITHM Partition(arr, left, right)
    // set a pivot value as a point of reference
    DEFINE pivot <-- arr[right]
    // create a variable to track the largest index of numbers lower than the defined pivot
    DEFINE low <-- left - 1
    for i <- left to right do
        if arr[i] <= pivot
            low++
            Swap(arr, i, low)

     // place the value of the pivot location in the middle.
     // all numbers smaller than the pivot are on the left, larger on the right. 
     Swap(arr, right, low + 1)
    // return the pivot index point
     return low + 1

ALGORITHM Swap(arr, i, low)
    DEFINE temp;
    temp <-- arr[i]
    arr[i] <-- arr[low]
    arr[low] <-- temp
```
