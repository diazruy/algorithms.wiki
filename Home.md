## Growth Rates and Dominance relations
* n! useless for n >= 20
* 2<sup>n</sup> impractical for n > 40
* n<sup>2</sup> usable up to n = 10k, useless for n > 1M
* n and nlogn practical 1B+
* lgn works for any value of n
* 1 < n log(n) < n < log(n) < n<sup>2</sup> < n<sup>3</sup> < 2<sup>n</sup> < n!

## Data Structures
bac
- Contiguous: Array, matrix, heap, hash table
- Linked: lists, trees, graph
- Containers
  - Retrieval independent of content
    * Stacks
    * Queues
form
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
- Possible data structures:
  - Unsorted arrays or linked lists. Bad for dictionaries larger than 50 or 100 items
  - Sorted linked lists or arrays. Not worth effort unless eliminating duplicates (for binary search). Only appropriate with few insertions/deletions
  - Hash table - for moderate to large number of keys 100-10M).
    - Num buckets should be about the size of the number of items expected to be put in table
    - With open addressing, 30% more
    - selecting num buckets to be a prime number minimizes the dangers of a bad hash function
  - Binary search trees
    - random search - insert node at leaf where it can be found, no rebalancing
    - balanced tree - use rotation to restructure
  - B-trees - for data sets that don't fit into main memory (more than 1M items)

### Binary tree
* left, right, parent, item
* Search is O(height); h = logn for a balanced tree; h = n for worst case insertion order
  * A randomly built tree gives a height of logn
* Search
* Insert
* Delete
  * 0 children: clear pointer to node
  * 1 child: point grandparent to grandchild
  * 2 children: relabel with key to next successor (min of right subtree), remove the successor node (with at most one child)
* Max/Min
* Pred/Succ

- How does binary tree handle identity?
- Can be used for dictionaries and priority queue
- Binary search tree property: if node y is in left subtree of x, key[y] &le; key[x]; if node y is in right subtree of x, key[x] &le; key[y]
- Inorder tree walk - print out keys in sorted order

  ```
  inorder = (node)->
    if node != nil
      inorder(node.left)
      print node.key
      inorder(node.right)
  ```
- Search

  ```
  searchRecursive = (node, k) ->
    return node if node.nil? || node.key == k
    if k < node.key
      search(node.left, k)
    else
      search(node.right, k)
  # More efficient on most computers (why?)
  searchIterative = (node, k) ->
    while node?.key != k
      if k < node.key
        node = node.left
      else
        node = node.right
  ```
  ```
  treeSuccessor = (x) -> # O(h)
    if x.right?
      treeMinimum(x.right)
    else
      y = x.parent
      while y? && y.right == x
        x = y
        y = y.parent
      return y

  treeInsert = (tree, z)->  # O(h)
    y = nil
    x = tree.root
    while x?
      y = x
      if z.key < x.key
        x = x.left
      else
        x = x.right
    z.parent = y
    if y == nil
      tree.root = y
    else if z.key < y.key
      y.left = z
    else
      y.right = z

  treeInsertRecursive = (tree, key, parent) ->
    if tree == null
      node =
        key: key
        left: null
        right: null
        parent: parent
      tree = node
      return
    if x < tree.key
      treeInsertRecursive(x.left, key, x) # how to pass left as a "pointer"?
    else
      treeInsertRecursive(x.right, key, x)

  treeDelete = (tree, z) -> # O(h)
    if z.left == nil || z.right == nil # Zero or One child
      y = z
    else # Two children
      y = treeSuccessor(z)
    if y.left?
      x = y.left
    else
      x = y.right
    if x? # No children
      x.parent = y.parent

    if y.parent == nil
      tree.root = x
    else if y == y.parent.left
      y.parent.left = x
    else
      y.parent.right = x

    if y != z
      z.key = y.key
      # copy sattelite data into z

    return y
  ```

#### Red-Black trees

* balanced, guarantees O(lg n) operations
* extra bit of storage per node (colour: red/black)
* Properties:
  - every node is either red or black
  - root is black
  - every leaf (nil) is black
  - if a node is red, both children are black
  - for each node, all paths from node to descendant leaves have same number of black nodes
* Pointer structure adjusted through rotations which preserve the properties.
  - Left rotate assumes right child is not nil
  - Right rotate assumes left child is not nil
  - Rotation pivots around the link from x to y, making y the new root of the subtree and x the left child of y and ys left child becomes x's right child
  ```
    x
   / \
  A   y
     / \
     B  C
  Left Rotate(T, x) # O(1)
     y
    / \
   x   C
  / \
  A B
  ```
* After inserting (just like regular insert) setting the new node as red, run an auxiliary RB-Insert-Fixup to recolour nodes and perform rotations
  * Case 1: z's uncle is red - recolour parent and uncle black and grandparent red. Repeat with grandparent as z
  * Case 2: z's uncle y is black and z is a right child - left rotation on z's parent, ans z becomes z's new left (the former parent) to transform to case 3
  * Case 3: z's uncle y is black and z is a left child - (colour changes?) rotate right
* After deleting, run auxiliar rb-delete-fixup if y is black (the spliced node)

### Heaps

- An array that can be viewed as a nearly complete binary tree
- Tree is filled on all levels except possibly the lowest, which is filled from the left
- A heap is represented by an array and two attributes: length and heap-size. (heap-size <= length)
- Root of the tree is the first element in the array
- Indices of parent and children are computed by:
  - `parent = (i)-> Math.floor((i+1)/2) - 1`
  - `leftChild = (i) -> 2*(i+1) - 1`
  - `rightChild = (i) -> 2*(i+1) // leftChild(i) + 1`
- Two types of heaps: max-heap and min-heap
  - max-heap - A[parent(i)] >= A[i]; largest element stored at root
  - min-heap - A[parent(i)] <= A[i]; smallest element stored at root
- The height of the heap of lg n.
- Elements A[(&lfloor;n/2&rfloor;+1)..n] are all leaves of the tree
- Operations on heap are O(h) = O(lgn)
  - maxHeapify/minHeapify - maintain heap-property (O(lgn)). Worst case is when the last row is exactly half full
  - buildMaxHeap/buildMinHeap - produce a heap from an unsorted input (O(n))
  - heapsort - sort in place. (O(nlgn))
  - insert/extractMax/increaseKey/max - allow heap to be used as priority queue (O(lgn))
- maxHeapify(A, i) - float value down to right place

```coffeescript
maxHeapify = (A,i) ->
  l = left(i)
  r = right(i)
  largest = if l <= heapSize && A[l] > A[i] then l else i
  if r <= heapSize && A[r] > A[largest]
    largest = r
  if largest != i
    swap(A[i], A[largest])
    maxHeapify(A, largest)
```
- buildMaxHeap(A) - Goes through each leave in the tree, which is a 1 element heap. Go through each remaining node (bottom-up) and call maxHeapify on each

```coffeescript
buildMaxHeap = (A) ->
  heapSize = A.length
  for i in [Math.floor(A.length/2)..1]
    maxHeapify(A, i-1)
```
- heapsort(a) - since max element is in root, we know its final position (A[n]) and can be swapped. Decreasing heap-size by 1 makes the remaining elements easily turned into a max-heap after calling maxHeapify on the new root

```coffeescript
heapsort = (A) ->
  buildMaxHeap(A)
  for i in [A.length..2]
    swap(A[1], A[i])
    heapSize--
    maxHeapify(A, 1)
```
### Priority Queue

- Type of heap
- max-priority/min-priority
- Allow retrieval in terms of which has highest priority (opposed to insertion time like stack or queue)
- If application will perform no insertions after initial query, no need for an explicit priority queue, just sort by priority and proceed top to bottom. If mixing insertions, deletions and queries, a priority queue is needed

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

Available data structures:
- Sorted array or list - efficient to identify max/min and delete it. Maintaining order is slow. Only suitable with few insertions
- Binary heaps - support insertion and extract min efficiently. Right choice when upper bound of number of items is known. Weakness mitigated by dynamic arrays
- Binary search tree - smallest element is always leftmost leaf, largest is rightmost. Most appropriate when you need other dictionary operations, or unbounded key range and don't know max priority queue size in advance

### Hash tables

Mathematical function on key to determine (large) integer position in Array
Under reasonable assumptions, search is O(1) (but can be O(n) under some circumstances)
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

### Direct Address table

- One array position for every possible key.
Element with key k is stored in slot k
- Lots of wasted space if few keys are used
- If universe of keys is large, might be impractical or impossible
- O(1) in worst case

### Hash table

- O(1) in _average_ case
- Element k is stored in h(k) (hash function)
- Hash function reduces the range of array indices that need to be handled (the size m of the possible outcomes of the hash function)

### Hash functions

- Division method
  - E.g. h(k) = k mod m
  - A prime not too close to an exact power of 2 is often a good choice for m
- Multiplication method
  - h(k) = &lfloor;m (k A mod 1)&rfloor;  (with 0 < A < 1; kA mod 1 is the fractional part of kA
  - _m_ is usually a power of
- Universal hashing
  - Choose a random hashing function from a carefully designed class of functions at the beginning of execution
  - Guarantees no single input will always evoke worst-case
- Perfect hashing
  - Elements hashing to slot j are re-hashed into a Secondary hash table. Each slot has different constants for the hash function

## Insertion sort

- Incremental approach
- In place
- Find element, insert it in its right position in the sorted array (swap with last if smaller, until position is correct)
- worst case O(n<sup>2</sup>)
- average case O(n<sup>2</sup>)
- Faster than merge sort for small n (<20)

### Graphs

Data Structures:
- Adjacency matrices
  - Impractical for graphs with more than 1k vertices (1M entries)
  - Make sense only for small or very dense (complete) graphs
  - Better suited for all-pairs shortest path algorith
  - Better suited for algorithms that repeatedly ask is (i,j) in G. Most graph algos can be designed to eliminate the queries

- Adjacency lists
  - Best for most purposes
  - Can better handle satellite data
  - Structure
    - edge (x,y) represented by edgenode with vertex (y), weight and next (edgenode)
    - graph: array of edgenodes, array of outdegree of each vertex, num vertices, num edges, isDirected (directed graphs include an edge only from x to y, but not from y to x
Converting between the two only costs linear time

#### Traversal

- Mark each vertex during exploration as: undiscovered -> discovered -> processed
- Ignore edges that go to discovered/processed nodes
- Graph could have separate connected components

##### Breadth-first Search

```coffeescript
BFS = (G, start) ->
  for u in G.vertices (except start)
    u.state = 'undiscovered'
    u.parent = nil
  start.state = 'discovered'
  s.parent = nil
  queue = new Q()
  queue.enqueue(s)
  until queue.isEmpty
    u = queue.dequeue
    processVertexEarly(u.vertex)
    for edgenode in u.edges
      v = edgenode.vertex
      if v.state == 'processed' || g.isDirected
        processEdge(u, v)
      if v.state == 'undiscovered'
        v.state = 'discovered'
        v.parent = u
        queue.enqueue(v)
     u.state = 'processed'
     processVertexLate(u)
```
- Useful to find interesting paths
- Unique path from root to node x is the shortest path **on onweighted graphs**. Can reconstruct path following ancestor chain up from x.parent (can be done with a stack or recursively
- Find number of connected components
- Two-coloring bipartite graphs

#### Depth-First search
- Uses a stack instead of a queue
- Keeping track of traversal time (tick every time we enter or exit a vertex) allows certain features
- DFS has recursive implementation which eliminates need for stack
```coffeescript
time = 0
finished = false
DFS = (graph, u) ->
  return if(finished) # allow for search termination
  u.state = 'discovered'
  processVertexEarly(u)
  u.entry = time
  time++
  for edgenode in u.edges
    v = edgenode.vertex
    if v.isUndiscovered()
      v.parent = u
      processEdge(u, v) # treeEdge
      DFS(graph, v)
    else if !v.isProcessed() || g.isDirected
      processEdge(v, y) # backEdge
      return if finished
    processVertexLate(v)
    u.state = 'processed'
    u.exit = time
    time++

processEdge = (x, y) ->
  if y.parent == x
    # Tree edge
  if y.isDiscovered() && !y.isProcessed()
    # Back edge
  # On directed graphs
  if y.isProcessed()
    if y.entry > x.entry
      # Forward edge
    else
      # Cross edge

  if isBackEdge && x.parent != y && y.entry < x.reachableAncestor # reachableAncestor initialized to itself
    x.reachableAncestor = y
```

- Time intervals allow
  - identification of ancestry (time interval of y must be properly nested within ancestor x)
  - number of descendants - (exit - entry)/2
  - useful in topological sorting and biconnected/strongly-connected components
- Partitions edges of undirected graph into:
  - tree edges: discover new vertices, encoded in parent relation
  - back edges: those whose other endpoint is an ancestor of the vertex being expanded (point back into the tree)
- Applications
  - Finding cycles - back edges indicate cycles in an undirected graph. If no back edges exist, there are no cycles (set `finished = true` in processEdge to finish early)
  - Articulation vertices (cut-nodes) - removal of which disconnects a connected component. Graphs without an articulation vertex are called biconnected
    - If root has more than one child, it's an articulation vertex (root cut-node)
    - if `x.reachableAncestor == x`, deleting the edge (x.parent, x) disconnects the graph, so v.parent must be articulation vertex (bridge cut-node). x is also an articulation vertex unless it's a leaf (leaves are never articulation vertices).
    - if `x.reachableAncestor == x.parent`, deleting x.parent must sever x, and therefore is a parent cut-node
    - Calculate and update `reachableAncestor` in `processVertexLate`
    ```coffeescript
    processVertexLate = (v) ->
      timeV = v.reachableAncestor.entry
      timeParent = v.parent.reachableAncestor.entry
      if timeV < timeParent
        v.parent.reachableAncestor = v.reachableAncestor
    ```
  - Find Bridge edges - edge (x,y) is a bridge if a) it's a tree edge and b) there are no back edges from y or below to x or above

##### DFS on Directed graphs
- Topological sorting - on Directed Acyclic Graphs (DAG) orders vertices on a line such that all directed edges go left to right.
Not possible if graph contains a directed cycle. Each DAG has at least one topological sort.
  - Applications
    - Allows an ordering to process each vertex before any of its successors.
    - Seeking for shortest (or longest path) from x to y, no vertex appearing after y in topological order can be part of the path
  - A directed graph is a DAG only if no back edges are found.
  - Labeling vertices in the reverse order that they are marked as processed find a topological sort for a DAG
  ```coffeescript
  processVertexLate = (v) ->
    stack.push(v)

  topologicalSort = (graph) ->
    stack = Stack.new
    for vertex in g.vertices
      if !vertex.isDiscovered()
        DFS(g, vertex)
    printStack(stack)
  ```
- Strongly Connected Components - when there is a directed path between any two vertices
  - Do a BFS or DFS from an arbitrary vertex. Unless every vertex is reachable from v, it can't be strongly connected
  - Repeat same search reversing all edges
  - Graph is strongly connected if all vertices are reachable from v and v is reachable from all vertices
  - Non-strongly connected graphs can be broken down into strongly connected components.
    - Find directed cycles with DFS (any back edge plus down path is a cycle, all vertices of which form a strongly connected component.
    Reduce to single vertex and repeat. Terminate when no directed cycle remains and each vertex represents a strongly connected component

##### Shortest path on weighted graphs

###### Dijkstra's Alorthm

- Proceeds in a number of rounds finding the shortest path from s to some new vertex x, where the new vertex is that which minimizes the total
distance so far (dist(s, v<sub>i</sub>)plus the distance to the new vertex (w(v<sub>i</sub>, x))
- Once we find the shortest path to x, we check all outgoing edges of x to see whether there's a better path from s so some unknown vertex through x
- Only works correctly on graphs with non-negative edges

```coffeescript
# Pseudocode
dijkstra = (G, s, t) ->
  known = [s]
  dist = Infinity for i in [0..n]
  for each edge (s,v)
    dist[v] = w(s, v)
  last = s
  while s!= t
    vnext = unknown vertex minimizing dist[v]
    for each edge (vnext, x)
      dist[x] = min(dist[x], dist[vnext] + w(vnext, x))
    last = vnext
    known.push(vnext)

dijkstra = (G, start) -> # Finds shortest path to ALL vertices
  inTree = [], distance = [], parent =[]
  for i in [0..g.numVertices]
    inTree.push(false)
    distance.push(Math.Infinity)
    parent.push(-1)

  distance[s] = 0
  v = start
  while inTree[v] == false
    inTree[v] = true
    p = g.edges[v]
    while p != nil
      w = p.y
      weight = p.weight
      if distance[w] > distance[v] + weight
        distance[w] = distance[v] + weight
        parent[w] = v
      p = p.next

    v = 1
    dist = Math.Infinity
    for i in [0..g.numVertices]
      if inTree[i] == false && (dist > distance[i])
        dist = distance[i]
        v = i
```

###### A\* Alorthm

- When choosing next node x, take into account the estimated cost to the goal using heuristics. A common one is linear distance
- Choose node that minimzes dist(s,v) + weight(v,x) + estimatedCostToGoal(x)
- Dijsktra is a special case of this where the estimated cost is always 0.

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

## Data Structures

### Pointers and Objects

- Multiple arrays (one for key, one for next one for prev)
  - Variable pointing to Head of list
  - Variable pointing to head of _free_
- Single array, with known length (3 elements per object for next, key, prev). Can be used for heterogeneous, but its more complex (store length?)

### Trees

#### Binary tree

- Three fields: parent, left, right
- Pointer to root of tree

#### Rooted tree with unbounded branches

- Fixed number of arrays not viable, lots of wasted space on a sparse tree
- parent, left-child, right sibling
- pointer to root of tree

## Dynamic Programming

- Applicable to optimization problems where there is an _optimal substructure_ and _overlapping subproblems_.
- Steps

  1. Formulate answer as recurrence relation or recursive algorithm
  1. Show that the number of parameters values taken by the recurrence is bounded by a small polynomial
  1. Specify an order of evaluation for the recurrence so that the partial results you need are always available when you need them

### Optimal substructure

- if an optimal solution to the problem contains within it optimal solutions to subproblems. This could also mean that a Greedy strategy applies.
- must ensure that the range of subproblems considered includes those used in an optimal solution
- Pattern:
  1. you show that a solution consists of making a choice. Making choice leaves one or more subproblems to solve
  1. you suppose that for a given problem you are given the choice that leads to an optimal solution
  1. given this choice, determine which subproblems ensue and how to characterize the resulting space of subproblems
  1. show that the solutions to the subproblems used within the optima solution must themselves be optimal by using a cut-and-paste technique
- uses optimal substructure in a bottom-up fashion (as opposed to greedy which is top-down)
- subproblems must be independent (the solution to one subproblem does not affect the solution to another subproblem). They do not share resources

### Overlapping subproblems

- the space of subproblems must be "small" so that a recursive algorithm solves the same subproblems over and over rather than generating new subproblems
- they're the same subproblem that occurs as a subproblem of different problems
- a problem where divide and conquer is more suitable is that where each a new problem arises at each step of the recursion
- we often store which choice we made in each subproblem so that we don't need to reconstruct this information from the costs that we stored.

### Memoization

- memoize the natural, but inefficient, recursive algorithm
- maintain a table with subproblem solutions but the control structure for filling the table is more like the recursive algorithm
- each entry in table has initial special value to indicate it has not been filled yet
- first time a subproblem is encountered, its solution is stored in the table
- each subsequent time, the value from the table is looked up and returned
- presupposes that the set of subproblem parameters is known and that the relation between table positions and subproblems is established. Alternatively, memoize by hashing the subproblem parameters as keys
- if all subproblems must be solved at least once, bottom-up DP algorith usually outperforms a top-down memoized by a constant factor.
- if some subproblems in the space need not be solved, the memoized solution only solves the ones that are definitely required.

## Combinatorial Search

### Backtracking
```coffeescript
# Pseudocode
backtrack-DFS =  (A, k) ->
  if A = (a1, a2, a3, ... ak) is a solution then report it
  else
    k++
    compute Sk
    until Sk.empty?
      ak = an element in Sk
      Sk = Sk - ak
      backtrack-DFS(A, k) # DFS uses less space (proportional to height)

backtrack = (a, k, input) ->
  if isSolution(a, k, input)
    processSolution(a, k, input) 
  else
    k++
    candidates = constructCandidates(a, k, input)
    for candidate in candidates
      a[k] = candidate
      makeMove(a, k, input)
      backtrack(a, k, input)
      unmakeMove(a, k, input)
      return if finished
```

#### All subsets

- 2<sup>n</sup> solutions
```coffeescript
isSolution = (a, k, n) ->
  k == n

constructCandidates = (a, k, input) ->
  [true, false] # With and without the element in the subset

processSolution = (a, k, input) ->
  for i in [0..k]
    print i if a[i] == true

generateSubsets = (n) ->
  solutions = []
  backtrack(solutions, 0, n)
```

#### All Permutations

- n! solutions
```coffeescript
constructCandidates = (a, k, input) ->
  inPerm = for in in [0..NMAX]
    inPerm[i] = false
  for in in [0..k]
    inPerm[a[i]] = true

  candidates = for i in [0..n] when inPerm[i] == false # return all items not yet in the permutation

# processSolution and isSolution same as subsets
generatePermutations = (n) ->
  solutions = []
  backtrack(solution, 0, n )

```

#### All paths in a graph

- Paths from s to t - no explicit formula for solution count, given that depends on the graph
- Starting point is always s (S<sub>1</sub> = {s})
- Second candidate are such that (s,v) is an edge in the graph
- S<sub>k + 1</sub> consists of the vertices adjacent to a<sub>k</sub> that haven't been used in the partial solution A
```coffeescript
constructCandidates = (a, k, n) ->
  inSol = for in in [0..NMAX]
    inSol[i] = false
  for in in [0..k]
    inSol[a[i]] = true

  candidates = []

  if k == 1
    candidates.push(1)
  else
    last = a[k -1]
    edge = g.edges[last)]
    while edge != null
      if !inSol(edge.vertex)
        candidates.push(edge.vertex)
      edge = edge.next
  candidates

isSolution = (a, k, t) ->
  return a[k] == t

processSolution = (a, k) ->
  solutionCount++
```

### Search pruning

- Enumerating all n! permutations of n vertices of the graph and selecting the best one yield the correct algorithm for optimal solution to TSP
  - For each permutation see if edges exist, and if so, add weights together
  - Wasteful to calculate all permutations first (if edge (v1, v2) is not in graph, no need to calculate the (n-2)! permutations starting with (v1, v2))
  - Better to prune the search after v1, v2 and continue to v1, v3. Restricting the search greatly reduces complexity
- Pruning consists of cutting off the search as soon as we know the partial solution cannot be extended to a full solution
  - In TSP, we search for tour with lowest cost. If during the search we encounter a tour with cost C<sub>t</sub>
and later find a partial solution with cost C<sub>a</sub> > C<sub>t</sub>, there's no point in continuing down this route

Combinatorial searches, when combined with pruning, can find the optimal solution for small optimization problems. How small depends on the problem,
but typical sizes are betwen 15 and 50 items

### Heuristic Search methods

#### Random Sampling (Monte Carlo method)

- Repeatedly construct random solutions, evaluate them (cost-wise) and stop whenever a "good enough" solution is found. Generally good enough means
we're tired of waiting. Report best solution found in the course of sampling
- Requires that we're able to select elements uniformly at random
- Works when
  - there's a high number of acceptable solutions
  - there's no coherence in the solution space; no sense of "getting closer" to a solution (TSP is **not** such a problem, it is highly coherent)

#### Local Search

- Uses a local neighbourhood around every element in the solution space
- Proceeds to the most promising candidate in X's nhood
- Want to find a general transition mechanism by chaning the current solution slightly rather than generating the nhood graph. Typical transitions:
  - Swapping random pair of items
  - Inserting/deleting a single item in the solution
- Works when
  - there is great coherence in the solution space
  - whenever the cost of incremental evaluation is cheaper than the cost of global evaluation
- Primary drawback is that once we find a local optimum, nothing more to do other than try a new random point

#### Simulated annealing

- Allows transitions to more expensive (inferior) solutions
- Prevents getting stuck in local optima
- Every loop does a random "cooling schedule", which governs if we accept a bad solution as a function of time
- At the beginning of the search we are eager to use randomness to explore widely. As search progresses, we seek to
limit transitions to local improvements and optimizations
- Temperature decrementing function is usually of the form t<sub>k</sub> - a*t<sub>k-1</sub>, to produce exponential decay instead of linear
- Acceptance criteria, when C(s<sub>i</sub>) < C(s<sub>i + 1</sub>) **or** transition probability is greater than some random number (allowing negative transitions)
  - At starting temperatures, most transitions are accepted and as tme goes by, this chance gets reduced (Probability is inversely proportional to (k-t))
- Stop when current solution has not changed or improved with the last iteration

## String Matching

- For short patterns, trivial O(mn) algorithm suffices (hard to beat for m < 5 ). _Usually_ runs in linear time
  - On a mismatch, we don't need to go back to the spot where the pattern match began, we can continue
  from where the mismatch happened

## Combination (Binomial coefficient, n-choose-k)

- <sub>n</sub>C<sub>k</sub> = n! / k!(n-k)!

## Bit Vectors

- int >> 5 - find the word (>> 5 is division by 32, 2<sup>5</sup>=32)
- int & 32 - find the bit within a word (int mod 32, `int & 011111b` or `int & 0x1F`)
- Setting a bit
  - `x | 1 << pos`
  - `array[i >> 32] |= 1 << (i & 0x1F)`
- clearing a bit: 
  - `x & ~(1 << pos)`
  - `array[i>>32] &= ~(1 << (i & 0x1F))`
- flipping a bit:
  - `x ^ (1 << pos)`
  - `array[1 >> 32] ^= 1 << (i & 0x1F)`
- Testing a bit: 
  - `x & (1 << pos)`
  - `array[i >> 32] & 1 << (i & 0x1F)`
- power of 2?
  - `(x & (x - 1)) == 0`

## Powers of 2
5 32
8 256
10 1024
16 65536
20 1M
30 1B
32 4GB
40 1T

### String manipulation

_ ASCII printable characters 32 - 127
- `"abbbc".charCodeAt(i) - 32` (or `- charCode('A')` depending on whether symbols/numbers are present)
- `String.fromCharCode(65) // A`