## Growth Rates and Dominance relations
* n! useless for n >= 0
* 2n impractical for n > 40
* n2 usable up to n = 10k, useless for n > 1M
* n and nlogn practical 1B+
* lgn
* `1 < n log n < n < log n < n2 < n3 < 2n < n!`

## Data Structures
### Contiguous: Array, matrix, heap, hash table
### Linked: lists, trees, graph
### Containers
Retrieval independent of content
* Stacks
* Queues

### Dictionaries

Retrieve data by content (search by key)

|Operation|Unsorted Array|Sorted Array|Singly unsorted|Double unsorted|Singly sorted|Doubly sorted|
|---|---|---|---|---|---|---|
|Search|O(n)|O(logn)|O(n)|O(n)|O(n)|O(n)|
|Insert|O(1)|O(n)|O(1)|O(1)|O(n)|O(n)|
|Delete|O(1)<sup>1</sup>|O(n)|O(n)<sup>2</sup>|O(1)|O(n)<sup>2</sup>|(1)|
|Succ|O(n)|O(n)|O(n)|O(n)|O(1)|O(1)|
|Pred|O(n)|O(n)|O(n)|O(n)|O(n)<sup>2</sup>|O(1)|
|Min|O(n)|O(1)|O(n)|O(n)|O(1)|O(1)|
|Max|O(n)|O(1)|O(n)|O(n)|O(1)<sup>3</sup>|O(1)|


<sup>1</sup> Swap A[x] with A[n] for constant time

<sup>2</sup> Must spend linear time finding predecessor

<sup>3</sup> Maintain separate pointer to tail of list (update on every insert/delete), with constant time on doubly linked lists. for singly linked, add an extra linear sweep to update the pointer on delete.

### Binary tree
* left, right, parent, item
* Search is O(height); h = logn for a balanced tree; h = for worst case insertion order
* Search
* Insert
* Delete
  * 0 children: clear pointer to node
  * 1 child: point grandparent to grandchild
  * 2 children: relabel with key to next successor (min of right subtree), remove the successor node (with at most one child)
* Max/Min
* Pred/Succ

How does binary tree handle identity?

### Priority Queue

- Type of heap
- max-priority/min-priority

* Insert
* Find Min/ Find Max
* Delete Min/ Delete Max
* Increase-key(S,x,k) (from new book only?)

|Operation|Unsorted Array|Sorted Array|Balanced tree|
|---|---|---|---|
|Insert|O(1)|O(n)|O(log n)|
|Find Min|O(1)<sup>1</sup>|O(1)<sup>1</sup>|O(1)<sup>1</sup>|
|Del Min|O(n)|O(1)<sup>2</sup>|O(log n)|

<sup>1</sup> Store a pointer to the min entry. Update on insert. On delete, do a new search (linear and logn) to find the new min

<sup>2</sup> Order descending, so delete is always last element and requires no re-arranging

### Hash tables
 
Mathematical function on key to determine (large) integer position in Array

#### Collisions

* Chaining (buckets of linked lists) - considerable memory to pointers which could be used to make table larger
* Open addressing - find desired location, if occupied, find next available open slot. Deletions complicated

|Operation|Hash table (expected)|Hash table (worst case)|
|---|---|---|
|Search|O(n/m)|O(n)|
|Insert|O(1)|O(1)|
|Delete|O(1)|O(1)|
|Succ|O(n+m)|O(n+m)|
|Pred|O(n+m)|O(n+m)|
|Min|O(n+m)|O(n+m)|
|Max|O(n+m)|O(n+m)|

Often the best option for a dictionary

## Insertion sort

- Incremental approach
- In place
- Find element, insert it in its right position in the sorted array (swap with last if smaller, until position is correct)
- worst case O(n<sup>2</sup>)
- average case O(n<sup>2</sup>)
- Faster than merge sort for small n (<20)

## Selection sort

Find smallest element and exchanging with A[1], find next and exchange with A[2]...

## Merge sort
- divide and conquer
- Divide: Divide sequence into two subsequences of n/2
- Conquer: Sort the two subsequences recursively using merge sort 
- Combine: Merge the two sorted subsequences
  - Find smallest of the two sorted, add to array, when a sequence is done, add all the remaining ones from the other one.
- O(n log n)

## Heapsort

- Sorts in place
- Heaps: length and heap-size
- Parent: &lfloor;k/2&rfloor;
- Left: 2k
- Right: 2k + 1
- Leaves: &lfloor;n/2&rfloor; + 1, &lfloor;n/2&rfloor; + 2,... n
  - Non-leaves: 1..&lfoor;n2&rfloor;
- height: &lfloor;lg n)&rfloor;
- O(n lg n)

max-heap/min-heap: values in nodes obey _heap property_

- max-heap: A[parent(k)] &ge; A[i]; heapsort
- min-heap: A[parent(k)] &le; A[i]; priority queues

height = number of edges in longest path (lg n)

- max-heapify (O(h))
  - floats value _down_ from parent to children
  - start at top
  - compare to left/right children
  - swap with whichever of them if its larger
  - max-heapify the child that got swapped
- build-max-heap
  - _heap-size_ = length(A)
  - call max-heapify on each non-leaf node, from the bottom up
- heapsort
  - build-max-heap
  - exchange A[n] with A[1]
  - decrease _heap-size_ counter
  - max-heapify root

## Quicksort

- worst case O(n<sup>2</sup>)
- expected O(n log n)
- In place
- Divide: partition into A[p..q-1] and A[q+1..r] such that all in first are less than q and all in second are more than q. Compute index of q as part of this
- Conquer: sort the two subarrays recursively with quicksort
- Combine: nothing to do here
- worst case on sorted input (O(n<sup>2</sup>))
- Randomizing input to obtain average-case performance

- _partition(A, p, r)_
  - pivot is A[r]
  - i = p-1
  - loop j from p to r-1
    - if A[j] &le; pivot, i++, swap(A[i], A[j])
  - swap(A[r], A[i+1]
  - return i+1
- _quicksort(A, p, r)
  - if p < r
    - q = partition(A, p, r)
    - quicksort(A, p, q-1)
    - quicksort(A, q+1, r)

## Counting sort

- stable
- O(n)
- Assumes integers in a small range
- second array (C) of length equal to highest value + 1 (from 0 to k) in original array
- Loop over A and increment the value of C[A[j]] to get a total number of elements equal to i at C[i]
- Increment C[i] by C[i-1] (to get number of elements less than or equal to i at C[i]
- Loop from the end down to 1, and copy into B at the position indicated by the value of --C[A[j]]

## Radix sort

- uses counting sort (or some other stable sorting) to sort each of the digits
- O(n)
- Sort by least significant digit, then second, then third, etc.
- Might make fewer passes than quicksort over the n keys, but each pass may be longer
- Which one is preferable depends on implementations, underlying machine (quicksort uses hardware caches more effectively) and the input data.
- Not in place, so if primary memory is scarce, an in place algo may be preferable

## Bucket sort

- Assumes input is uniformly distributed over [0,1]
- Divide interval into n equal sized buckets
- Distribute elements into corresponding bucket
- Sort bucket (with insertion sort, given that small number is expected)
- Join items from the buckets
- Requires additional n-sized array of linked lists
- O(n)