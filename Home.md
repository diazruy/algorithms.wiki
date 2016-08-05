## Growth Rates and Dominance relations
* n! useless for n >= 0
* 2n impractical for n > 40
* n2 usable up to n = 10k, useless for n > 1M
* n and nlogn practical 1B+
* lgn
* `1 < n log n < n < log n < n2 < n3 < 2n < n!`

## Data Structures

- Contiguous: Array, matrix, heap, hash table
- Linked: lists, trees, graph
- Containers
  - Retrieval independent of content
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
    while x != nil && k != node.key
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
   x  C
  / \
  A B
  ```
* After inserting (just like regular insert) setting the new node as red, run an auxiliary RB-Insert-Fixup to recolour nodes and perform rotations
  * Case 1: z's uncle is red - recolour parent and uncle black and grandparent red. Repeat with grandparent as z
  * Case 2: z's uncle y is black and z is a right child - left rotation on z's parent, ans z becomes z's new left (the former parent) to transform to case 3
  * Case 3: z's uncle y is black and z is a left child - (colour changes?) rotate right
* After deleting, run auxiliar rb-delete-fixup if y is black (the spliced node)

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
- Unique path from root to node x is the shortes path. Can reconstruct path following ancestor chain up from x.parent (can be done with a stack or recursively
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
  processVertex(u)
  u.entry = time
  time++
  for edgenode in u.edges
    processVertexEarly(edgenode.vertex)
    v = edge.vertex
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
- Topological sorting - on Directed Acyclic Graphs (DAG) orders vertices on a line such that all directed edges go left to right. Not possible if graph contains a directed cycle. Each DAG has at least one topological sort.   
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
    - Find directed cycles with DFS (any back edge plus down path is a cycle, all vertices of which form a strongly connected component. Reduce to single vertex and repeat. Terminate when no directed cycle remains and each vertex represents a strongly connected component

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
  # Formulate answer as recurrence relation or recursive algorithm
  # Show that the number of parameters values taken by the recurrence is bounded by a small polynomial
  # Specify an order of evaluation for the recurrence so that the partial results you need are always available when you need them

### Optimal substructure

- if an optimal solution to the problem contains within it optimal solutions to subproblems. This could also mean that a Greedy strategy applies.
- must ensure that the range of subproblems considered includes those used in an optimal solution
- Pattern:
  # you show that a solution consists of making a choice. Making choice leaves one or more subproblems to solve
  # you suppose that for a given problem you are given the choice that leads to an optimal solution
  # given this choice, determine which subproblems ensue and how to characterize the resulting space of subproblems
  # show that the solutions to the subproblems used within the optima solution must themselves be optimal by using a cut-and-paste technique
- uses optimal substructure in a bottom-up fashion (as opposed to greedy which is top-down)
- subproblems must be independent (the solution to one subproblem does not affect the solution to another subproblem). They do not share resources

### Overlapping subproblems

- the space of subproblems must be "small" so that a recursive algorithm solves the same subproblems over and over rather than generating new subproblems
- they're the same subproblem that occurs as a subproblem of different problems
- a problem where divide and conquer is more suitable is that where each a new problem arises at each step of the recursion
- we often store which choice we made in each subproblem so that we don't need to reconstruct this information from the costs that we stored.

### Memoization

- memoize the natural, but inefficient, recursive algorithm
- maintain a table with subproblem solutions bu the control structure for filling the table is more like the recursive algorithm
- each entry in table has initial special value to incidate it has not been filled yet
- first time a subproblem is encountered, its solution is stored in the table
- each subsequent time, the value from the table is looked up and returned
- presupposes that the set of subproblem parameters is known and that the relation between table positions and subproblems is established. Alternatively, memoize by hashing the subproblem parameters as keys
- if all subproblems must be solved at least once, bottom-up DP algorith usually outperforms a top-down memoized by a constant factor.
- if some subproblems in the space need not be solved, the memoized solution only solves the ones that are definitely required.