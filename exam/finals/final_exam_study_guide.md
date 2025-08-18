# CSS 143B Summer 2025 — Final Exam Study Guide

## 1. Binary Trees and Traversals
- Be able to perform tree traversals:
  - Pre-order (root → left → right)  
  - In-order (left → root → right)  
  - Post-order (left → right → root)  
- Understand the difference between a binary tree and a binary search tree (BST).  
- Be able to spot when a binary tree is not a valid BST, and reason about how to fix it.  
- Translate a drawn tree into traversal sequences.

---

## 2. Fibonacci Sequences in Trees
- Recall the properties of the Fibonacci sequence:
  - Starts with 0, 1 (sometimes 1, 1)  
  - Each subsequent number is the sum of the previous two  
- Understand that a BST’s in-order traversal produces a sorted list of values.  
- Be able to check whether a list of integers (from a BST traversal) matches the Fibonacci sequence.  
- Skills needed:
  - Writing helper functions  
  - Using recursion or iteration  
  - Comparing sequences systematically

---

## 3. Debugging Recursive Tree Traversals
- Be able to read and debug recursive tree functions.  
- Recognize null pointer issues (e.g., calling `.left` on a null root).  
- Trace the execution order of recursive print functions.  
- Understand pre-order traversal logic and predict the exact output.  
- Distinguish between a binary tree and a binary search tree, and explain why one is or isn’t a BST.

---

## 4. Algorithmic Problem-Solving (Bridge Puzzle Type)
- Be familiar with algorithmic puzzles involving:
  - Time/resource constraints  
  - Optimizing sequences of moves  
- Practice reasoning about trade-offs such as fastest + slowest crossing together, who returns, etc.  
- Be able to explain why a solution does or does not work under strict constraints.

---

## 5. Shallow vs. Deep Copy in Java
- Understand the difference:
  - Shallow copy → copies references  
  - Deep copy → duplicates all data, so modifying one does not affect the other  
- Recognize when `addAll()` or constructor-based copying only performs a shallow copy.  
- Write tests that detect the bug (changing one collection should not affect the other).  
- Implement a correct deep copy of a nested list structure in Java.

---

## 6. Big-O Complexity
- Know that Big-O applies to both time and space complexity.  
- Be able to compare algorithms that trade off time vs. space.  
- Recall standard complexities:
  - Bubble sort: O(n²) time, O(1) space  
  - Constant-time vs. linear time trade-offs  

---

## 7. Dictionary ADT & Hashing
- Know the dictionary/hashtable ADT operations: insert, get, handle collisions.  
- Understand collision resolution methods (e.g., chaining).  
- Recognize that dictionary lookups are not always O(1) (depends on hashing and collisions).  
- Properties of a good hash function: simple and O(1) computation.

---

## 8. Search Optimization
- Recall why indexing improves search efficiency:
  - Naive search → scan all documents word by word  
  - Indexed search → use a hash map / inverted index for faster lookup  
- Understand caching and parallelization as valid optimizations.  
- Be able to reason about what is not an optimization (e.g., removing indexes).

---

## 9. Data Structure Trade-offs
- Compare arrays, linked lists, and BSTs:
  - Arrays → fast random access, slow insert/delete in middle  
  - Linked lists → slow random access, efficient inserts/removes at ends  
  - BSTs (balanced) → efficient search, insert, delete  
- Recognize trade-offs in searching vs. updating across these structures.

---

## 10. Coding with Stacks
- Be comfortable using a Stack in Java to reverse or reorder values.  
- Practice extracting digits from numbers and outputting them in a specific order.  
- Implement solutions without recursion, using iteration plus a stack.

---

## 11. Unit Testing (Extra Credit)
- Understand the value of unit tests even when they cannot guarantee correctness:
  - Catching regressions  
  - Increasing confidence in correctness  
  - Clarifying expected behavior  
  - Improving design and modularity  
- Be able to explain why testing is still worthwhile despite limitations.

---
