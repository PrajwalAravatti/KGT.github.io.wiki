COURSE LEARNING REFLECTIONS:

**1) what are the kind of problems we see in nature?**

1)The fundamental problem solving  techniques are seen in natural process.
iteration can be seen in natural cycles like day and night and organisms adapting to different environmental conditions.

recursion can be  seen in branching of trees and in the structure of DNA molecule of organisms.

back tracking can be seen in  process of natural selection and Darwin's theory where organisms Pruns  the non functional characters.

**what is space and time efficiency? why are they important? Explain the different classes of problems and orders of growth**

2)space efficiency is the measure of how much extra space the algorithm take apart from input.
  and time efficiency is the measure of the total running time of an algorithm.

Delivering quicker results and improving user experience.

More Scalable: Handling larger datasets and complex problems.

More Resource-Efficient: Conserving energy and reducing hardware costs.

More Reliable: Preventing out-of-memory errors and system crashes.

Ultimately, efficient algorithms are crucial for building high-performance, scalable, and cost-effective software systems. 
  
|different classes of problem | order of growth|
|-----------------------------|----------------|
|1)problems whose runtime remains same regardless of input size| constant |
|2)problem whose run time grows slowly increase logarithmically as input size grows| logarithmic |
|3) problems whose runtime  increases proportionally to input size| linear |
|4)problems whose runtime grows faster  than linear but slower than quadratic | linear logarithmic |
|5)problems whose running time grows quadratically in nested loops | quadratic |
|6)problems whose runtime increases even more steeper than quadratic | cubic |
|7)problems whose runtime  grows exponentially  with each additional input | exponential |

**Take away from design principles**

Decomposition:
Break complex problems into smaller, manageable sub-problems to simplify analysis and implementation. This approach fosters modularity and clarity.

Pattern Recognition:
Identify recurring structures or behaviors to apply known solutions or algorithms effectively. This saves time and provides confidence in the approach.

Abstraction:
Focus on essential details while ignoring unnecessary specifics. Abstraction simplifies complexity and allows for the generalization of solutions.

Brave and Cautious Travel:
Balance exploration and risk. Be bold in innovation but cautious in execution, ensuring solutions are robust against edge cases.

Pruning:
Eliminate unnecessary paths or choices early (e.g., backtracking, alpha-beta pruning). This reduces computational overhead and improves efficiency.

Lazy Propagation :
Delay computations until absolutely necessary. This can optimize memory and runtime, especially in scenarios like segment trees or database queries.

Sliding Window:
Use a dynamic subset of data to maintain efficiency in problems involving contiguous subarrays or sequences, avoiding redundant recalculations.

Level Order Traversal:
Explore data or trees layer by layer to ensure systematic processing. This is useful for breadth-first approaches in hierarchical structures.

Hierarchical Data:
Understand and leverage tree-like relationships to organize, navigate, and query data efficiently (e.g., file systems, DOM).

Edge Relaxation:
Iteratively improve estimates for paths in graph algorithms (e.g., Dijkstra's). This embodies the principle of incremental refinement.

Balancing and Rotations:
Maintain equilibrium in data structures (e.g., AVL trees, heaps) to ensure optimal performance for operations like search, insert, and delete.

Kleene Closure:
Recognize repetitive patterns (e.g., regular expressions) to handle sequences and automate tasks in pattern-matching problems.

Pre-Computing:
Compute and store intermediate results for reuse (e.g., prefix sums, factorials) to speed up repeated queries.

Parental Dominance:
Leverage hierarchical dominance (e.g., heaps, priority queues) to manage constraints and prioritize efficiently.

Prefix and Suffix:
Use cumulative computations from the start or end of a sequence to simplify problems (e.g., two-pointer methods).

Partitioning:
Divide data into disjoint subsets for independent processing or to enforce constraints (e.g., quicksort, divide-and-conquer).

Bit Manipulations:
Utilize low-level operations for efficiency, especially in problems involving binary representations or flags.

Memoization:
Store results of expensive function calls to avoid redundant computations, optimizing recursive solutions.

Invariants:
Identify and maintain properties that hold true throughout the execution of an algorithm, ensuring correctness.

Shortest Path Trees:
Construct tree-like structures to represent optimal solutions in graph problems, minimizing redundancies and costs.

**hierarchical data**

Tree: A non-linear data structure with a hierarchical relationship between nodes.

Binary Search Tree (BST): A tree where nodes are ordered, allowing efficient search, insertion, and deletion.

AVL Tree: A self-balancing BST that ensures efficient operations by maintaining a balance factor for each node.

2-3 Tree: A balanced tree that allows nodes to have two or three children.

Red-Black Tree: A self-balancing BST that uses color-coding to maintain balance.

Heap: A tree-based data structure that can be used to implement priority queues.

Trie: A tree-based data structure used for efficient string searching and prefix matching.

**The need of array query algorithms and their implications .Their applications and principles**

Array query algorithms are essential for efficiently retrieving information from a specific portion 
of a dataset without recalculating from scratch every time. In scenarios where frequent queries 
about data sub-ranges are needed—such as finding the sum, minimum, or maximum between 
two indices—direct computation can be slow, especially for large datasets. Range query 
algorithms work in reducing the time complexity.
As already stated, range queries are essential for efficiently accessing data within specific 
intervals. Structures like lookup tables, segment trees, sparse tables, and fenwick trees enable fast 
processing of these queries.

Application of array queries

Websites like amazon allow customers to filter products based on price ranges.
apps like google maps help user  find nearby  places by using  using their current location.
financial trading platforms use range to allow traders to analyze stock performance over specific time period.

principle 

pre computation

divide and conquer

lazy propagation

difference between trees and graphs and their traversals.

|TREES | GRAPHS |
|------|--------|
|it is a collections of nodes and edges| it is a collection of vertices and edges |
|there is a unique node called root node| there is no unique node |
|Acyclic  graph | cyclic |

|Pre order | In order |Post order |
|----------|----------|-----------|
|root->left->right |left->root->right |left->right->root |
|                  | gives elements in sorted order |      |

|DFS | BFS |
|----|-----|
|Brave ones | cautious ones |
|stack is used | queue is used |
|tree edges are back edges | tree edges are cross edges |

**Sorting and Searching Algorithms**
Sorting:

Bubble sort.

Selection Sort.

Insertion sort.

Quicksort.

Mergesort.

Heap sort.

Searching:

1.Binary Search: Logarithmic time for sorted data.

Applications: Database queries, information retrieval.

Importance of Graph Algorithms
Spanning Trees:
Minimum spanning tree (Prim’s or Kruskal’s algorithm): Network design and circuit layout.

Shortest Paths:
Dijkstra’s Algorithm: Routing in GPS systems.

Floyd-Warshall Algorithm: Finding shortest paths between all pairs of nodes.
