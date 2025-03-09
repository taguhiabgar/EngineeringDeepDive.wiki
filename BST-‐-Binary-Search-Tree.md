# Binary search tree

Binary search trees and hash tables act like sets. The values have no order.

_**Exercise: Implement binary search tree mirroring, using queue (non-iterative).**_

# Comparators

A comparator must satisfy the following rules:
1. `A` is not less than `A`
2. If `A < B`, then `B` is not less than `A`
3. If `A < B` and `B < C`, then `A < C`

Comparator declaration in C++:
```
bool operator() (const T& left, const T& right);
```

There are **2 ways to implement comparators**: `struct` and `global function`.

1. Implementation with **struct**:
```
struct DeliveryComparator {
    bool operator()(const T& x, const T& y) { ... }
}
```

2. Implementation with **global function**:
```
bool compareDeliveries(const T& x, const T& y) { ... }
```

# Traversals

Traversals:
- **in_order**: results in an increasing sequence of values. In-order traversal is considered to be the natural order.
    1. left
    2. root
    3. right
- **pre_order**
    1. root
    2. left
    3. right
- **post_order**
    1. left
    2. right
    3. root

To find the next item in **in-order traversal**:
```
if right subtree exists:
    move left
    find the minimal value
else:
    go up in ancestors hierarchy, until the child is less than parent
    (same as - while the child remains it's parent's right child)
```

That is the way how **STL** implements iterators of trees (example: [`std::set::iterator`](https://en.cppreference.com/w/cpp/container/set)).

Finding the next element in the worst case is **O(N-1)**, but on average it's **2=O(1)** time.

# Batch Construction
The median value should be chosen as root.

# STL containers implemented with BST
- map
- set
- multimap
- multiset

# Additional Literature

## Books

### Introduction to Algorithms - CLRS
**Chapter 12. Binary Search Trees**

12.1. What is a binary search tree?
12.2. Querying a binary search tree
12.3. Insertion and deletion
12.4. Randomly built binary search trees

### Cracking the Coding Interview - Gayle Laakmann
**Chapter IX. Interview Questions - Data Structures**

Chapter 4. Trees and Graphs
- Types of Trees
- Binary Tree Traversal
- Binary Heaps (Min-Heaps and Max-Heaps)

### Grokking Algorithms - Aditya Bhargava
**Chapter 11. Where to Go Next**

Trees

## Courses

### [designgurus.io] [Grokking Data Structures and Algorithms for Coding Interviews](https://www.designgurus.io/course/grokking-data-structures-for-coding-interviews)
1. [Introduction to Tree](https://www.designgurus.io/course-play/grokking-data-structures-for-coding-interviews/doc/introduction-to-tree)
2. [Binary Search Tree (BST)](https://www.designgurus.io/course-play/grokking-data-structures-for-coding-interviews/doc/binary-search-tree-bst)






