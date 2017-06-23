# Huffman Codes

* jonathan

```
j = 1
o = 1
n = 2
a = 2
t = 1
h = 1
```

* 2
	* j
	* o

* 2
	* t
	* h

* 4
	* n
	* 2
		* j
		* o

* 4
	* a
	* 2
		* t
		* h

* 8
	* 4 [0]
		* n [0]
		* 2 [1]
			* j [0]
			* o [1]
	* 4 [1]
		* a [0]
		* 2 [1]
			* t [0]
			* h [1]

```
n = 00
j = 010
o = 011
a = 10
t = 110
h = 111
```

* `01001100101101111000`

# Greedy Algorithms

## Interval Scheduling

* **Goal**: Find maximum subset of mutually compatible jobs
* **Greedy Algorithm**:
	* Consider jobs in increasing order of finish time.
	* Take each job provided it's compatible with the ones already taken.

## Interval Partitioning

* **Goal**: Find minimum number of classrooms to schedule all lectures so that no two occur at the same time in the same room.
* **Greedy Algorithm**:
	* Consider lectures in increasing order of start time.
	* Assign lecture to any compatible classroom.

## Scheduling to Minimizing Lateness

* **Goal**: Schedule all jobs to minimize maximum lateness lateness `L = max lj`.
* **Greedy Algorithm**:
	* Earliest deadline first.

## Binary Heap

* Filled on all levels, except last, where filled from left to right
* Every child greater than (or equal to) parent
* Min element is in root
* Use an array:
	* Parent(i) = floor(i/2)
	* Left(i) = 2i
	* Right(i) = 2i+1
* Insertion:
	* Insert into next available slot
	* Bubble up until it's heap ordered (Peter Principle)
* Delete Min:
	* Exchange root with rightmost leaf
	* Bubble root down until it's heap ordered (Power Struggle Principle)
* Heapsort:
	* Insert N items into binary heap
	* Perform N delete-min operations
	* `O(n log n)` sort
	* No extra storage

## Shortest Path in a Graph

* **Goal**: Find shortest directed path from `s` to `t`.
* **Dijkstra**:
	* Find the node closest to the s, then the second closest, then the third closest, and so on...
	* Maintain a set of **explored nodes** S for which we have determined the shortest path distance `d(u)` from `s` to `u`.
	* Initialize `S = { s }`, `d(s) = 0`
	* Repeatedly choose unexplored node `v` which minimizes the path increment, add `v` to `S`.
	* Efficient implementation:
		* Maintain a priority queue of unexplored nodes, prioritized by the path distance.

## Coin Changing

* **Goal**: Given currency denominations: `1, 5, 10, 25, 100`, devise a method to pay amount to customer using fewest number of coins.
* **Cashier's Algorithm**:
	* At each iteration, add coin of the largest value that does not take us past the amount to be paid.

## Selecting Breakpoints

* **Goal**: Makes as few refueling stops as possible.
* **Truck Driver's Algorithm**:
	* Go as far as you can before refueling.

# Divide and Conquer

* Break up problem into several parts
* Solve each part recursively
* Combine solutions to sub-problems into overall solution
* Most common usage:
	* Break up problem of size `n` into **two** equal parts of size `n/2`
	* Solve two parts recursively
	* Combine two solutions into overall solution in **linear time**

## Mergesort

* Divide array into two halves
* Recursively sort each half
* Merge two halves to make sorted whole

## Counting Inversions

* **Divide**: Separate list into two pieces
* **Conquer**: Recursively count inversions in each half
* **Combine**: Count inversions where `ai` and `aj` are in different halves, and return sum of three quantities:
	* First half
	* Second half
	* Combination
* **Combine[2]**: Sort each half before combining.

## Closest Pair of Points

* **Divide**: Draw vertical line `L` so that roughly `n/2` points on each side.
* **Conquer**: Find closest pair in each side recursively.
* **Combine**: Find closest pair with one point in each side, and return best of 3 solutions.
* **Combine[2]**:
	* Delete all points further than the min distance from separation line `L`.
	* Sort remaining points by `y`-coordinate.
	* Scan points in `y`-order and compare distance between each point and next `7` neighbors. If any of these distances is less than min distance, update min distance.
	* Return min distance.

## Integer Multiplication

* **Karatsuba Multiplication**:
	* Add two `n/2` digit integers.
	* Multiply **three** `1/2` n-digit integers.
	* Add, subtract and shift `1/2` n-digit integers to obatin result.

## Matrix Multiplication

* **Divide**: Partition `A` and `B` into `1/2`n-by-`1/2`n blocks.
* **Conquer**: Multiply `8` `1/2`n-by-`1/2`n recursively.
* **Combine**: Add appropriate products using `4` matrix additions.

## Fast Matrix Multiplication

* **Divide**: Partition `A` and `B` into `1/2`n-by-`1/2`n blocks.
* **Compute**: `14` `1/2`n-by-`1/2`n matrices via `10` matrix additions.
* **Conquer**: Multiply `7` `1/2`n-by-`1/2`n recursively.
* **Combine**: `7` products into `4` terms using `8` matrix additions.

# Dynamic Programming

* Break up a problem into a series of overlapping sub-problems, and build up solutions to larger and larger sub-problems.

## Weighted Interval Scheduling

* **Goal**: Find maximum weight subset of mutually compatible jobs.
* **Notation**: Label jobs by finishing time: `f1 <= f2 <= ... <= fn`.
* **Definition**: `p(j)` is the largest index `i < j` such that job `i` is compatible with `j`.
* **Binary Choice**:
	* `OPT` selects job `j`
		* Can't use incompatible jobs
		* Must include optimal solution to problem consisting of remaining compatible jobs `1, 2, ..., p(j)`
	* `OPT` does not select job `j`
		* Must include optimal solution to problem consisting of remaining compatible jobs `1, 2, ..., j-1`
* **Memoization**: Store results of each sub-problem in a cache. Lookup as needed.
* **Bottom-up Dynamic Programming**: Unwind recursion
	* Sort jobs by finish time
	* Compute `p(1), p(2), ..., p(n)`
	* `M[0] = 0`
	* For `1` to `n`
		* `M[j] = max (vj + M[p(j)], M[j-1])`

## Maior Subsequência Crescente

* **Exemplo**:
	* `A = (2, 3, 14, 5, 9, 8, 4)`
	* Maior subsequência crescente de `A` é `2, 3, 5, 9`
* Seja `L(i)` o tamanho da maior subsequência crescente que termina em `a(i)` (`a(i)` pertence a subsequência)
	* Exemplo: `L = (1, 2, 3, 3, 4, 4, 3)`
* O tamanho da maior subsequência cresce é `max { L(1), L(2), ..., L(n) }`

## Knapsack Problem

* **Goal**: Fill knapsack so as to maximize total value
* **Binary Choice**:
	* `OPT` does not select item `i`
		* `OPT` selects best of `{1, 2, ..., i-1}` using weight limit `w`
	* `OPT` selects item `i`
		* New weight limit = `w - wi`
		* `OPT` selects best of `{1, 2, ..., i-1}` using this weight limit

## Sequence Alignment

### String Similarity

* **Edit Distance**:
	* Gap penalty `delta`, mismatch penalty `alpha_pq`
	* Cost: sum of gap and mismatch penalties
* **Goal**: Given two strings, find alignment of minimum cost.
* **Definitions**:
	* An alignment `M` is a set of ordered pairs `xi-yj` such that each item occurs in at most one pair and no crossings.
	* The pair `xi-yj` and `xi'-yj'` cross if `i < i'`, but `j > j'`.
	* `Cost(M) = sum(alpha_xi_yj) + sum(delta_i:xi) + sum(delta_j:yj)`
* **Problem Structure**:
	* `OPT` matches `xi-yj`
		* pay mismatch for `xi-yj` + min cost of aligning two strings `x_i-1` and `y_j-1`
	* `OPT` leaves `xi` unmatched
		* pay gap for `xi` and min cost of aligning `x_i-1` and `yj`
	* `OPT` leaves `yj` unmatched
		* pay gap for `yj` and min cost of aligning `xi` and `y_j-1`

### Sequence Alignment in Linear Space

* Two vectors of `m` positions: LAST and CURRENT

# Graphs

## Undirected Graphs

* `G = (V, E)`
* `V`: nodes
* `E`: edges between pairs of nodes
* `n = |V|`
* `m = |E|`
* `d(u)`: degree is the number of neighbors of `u`
* **Property**: For every graph `G`, the sum of degrees of `G` equals twice the number of edges.

### Graph Representation: Adjacency Matrix

* `n`-by-`n` matrix with `A_uv = 1` if `(u,v)` is an edge

### Graph Representation: Adjacency List

* Node indexed array of lists

### Paths and Connectivity

* Sequence `P` of nodes `v1, v2, ..., vk-1, vk` with the property that each consectuive pair `vi, vi+1` is joined by an edge in `E`
* A path is **simple** if all nodes are distinct
* An undirected graph is **connected** if for every pair of nodes `u` and `v`, there is a path between `u` and `v`.

### Cycle

* A path `v1, v2, ..., vk-1, vk` in which `v1 = vk`, `k > 3`, and the first `k-1` nodes are all distinct.

### Distance

* Number of edges of the shortest path connecting `s` to `t` in `G`.

### Trees

* Undirected graph that is connected and does not contain a cycle
* `G` has `n-1` edges

### Rooted Tree

* Given a tree `T`, choose a root node `r` and orient each edge away from `r`

## Graph Traversal

### BFS (Breadth First Search)

* Explore outward from `s` in all possible directions, adding nodes one layer at a time
* **Theorem**: For each `i`, `Li` consists of all nodes at distance exactly `i` from `s`. There is a path from `s` to `t` iff `t` appears in some layer.
* A BFS tree is the tree induced by a BFS search on `G`.
	* The root of the tree is the start point of the BFS
	* A node `u` is a parent of `v` if `v` is first visited when the BFS traverses the neighbors of `u`
* Uses queue

### DFS (Depth First Search)

* Usa pilha.
* Seja `T` a árvore produzida por uma DFS em `G` e seja `vw` uma aresta de `G`. Se `v` é visitada antes de `w`, então `v` é ancestral de `w` em `T`.

### Connected Component

* `S` is a connected set if and only if `v` is reachable from `u` and `u` is reachable from `v` for every `u,v` in `S`
* `S` is a component if and only if:
	* `v` is a connected set
	* for every `u` in `V-S`, `S union { u }` is not connected

### Flood Fill

* Node: Pixel
* Edge: Two neighboring lime pixels
* Blob: Connected component of lime pixels

## Testing Bipartiteness

### Bipartite Graphs

* An undirected graph is bipartite if the nodes can be colored red or blue such that every edge has one red and one blue end
* It cannot contain an odd length cycle
* **Lemma**: Let `G` be a connected graph, and `L` be the layers produced by BFS starting at node `s`. Exactly one of the following holds:
	* No edge of `G` joins two nodes of the same layer, and `G` is bipartite
	* An edge of `G` joins two nodes of the same layer, and `G` contains odd-length cycle

## Connectivity in Directed Graphs

* Edge `(u,v)` goes from node `u` to node `v`

### Strong Connectivity

* Node `u` and `v` are **mutually reachable** if there is a path from `u` to `v` and also a path from `v` to `u`
* A graph is **strongly connected** if every pair of nodes is mutually reachable
* **Algorithm**:
	* Pick any node `s`
	* Run BFS from `s` in `G`.
	* Run BFS from `s` in reversed `G`.
	* Return true iff all nodes reached in both `BFS` executions

## DAGs and Topological Ordering

### Directed Acyclic Graphs

* An DAG is a directed graph that contains no directed cycles.
* A **topological order** of a directed graph is an ordering of its nodes as `v1, v2, ..., vn` so that for every edge `(vi, vj)` we have `i < j`.
* If `G` has a topological order, then `G` is a DAG.
* If `G` is a DAG, then `G` has a node with no incoming edges.
* If `G` is a DAG, then `G` has a topological ordering.
* Algorithm to find a topological order:
	* Include a vector count in BFS/DFS that stores the number of remaining edges that are incident in `v`.

## Strongly Connected Components

* A maximal sub-graphs such that for any two vertices `u` and `v` in `Ci`, there is a path from `u` to `v` and from `v` to `u`.


## Prim Algorithm

1. Associate with each vertex `v` of the graph a number `C[v]` (the cheapest cost of a connection to `v`) and an edge `E[v]` (the edge providing that cheapest connection). To initialize these values, set all values of `C[v]` to `+infinity` and set each `E[v]` to a special flag value indicating that there is no edge connecting `v`to earlier vertices.
1. Initialize an empty forest `F` and a set `Q` of vertices that have not yet been included in `F`
1. Repeat the following steps util `Q` is empty:
	1. Find and remove a vertex `v` from `Q` having the minimum possible value of `C[v]`
	1. Add `v` to `F` and, if `E[v]` is not the special flag value, also add `E[v]` to F
	1. Loop over the edges `vw` connecting `v` to other vertices `w`. For each such edge, if `w` still belongs to `Q` and `vw` has smaller weight than `C[w]`, perform the following steps:
		1. Set `C[w]` to the cost of edge `vw`
		1. Set `E[w]` to point to edge `vw`.
1. Return `F`

## Kruskal

* Create a forest `F`, where each vertex in the graph is a separate tree
* Create a set `S` containing all the edges in the graph
* While `S` is nonempty and `F` is not yet spanning
	* Remove and edge with minimum weight from `S`
	* If the removed edge connects two different trees then add it to the forest `F`, combining two trees into a single tree


```
A = empty
foreach v in G.V:
	MAKE-SET(v)
foreach (u, v) in G.E ordered by weight(u, v), increasing:
	if FIND-SET(u) != FIND-SET(v):
		A = A union {(u, v)}
		UNION(u, v)
return A
```
