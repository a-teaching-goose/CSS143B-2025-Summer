## SAMPLE
## SAMPLE
## SAMPLE
## SAMPLE
## SAMPLE
## SAMPLE

### 2025 Summer UWB CSS 143B Final Exam

### Rules

- Date: August 21, 2025
- Time: 11:15 PM – 1:15 AM PDT (2 hrs)
- Closed-book exam: 
    - You may not use textbooks, class notes, or any external resources.
    - No electronic devices: Laptops, tablets, calculators, and smartphones are not allowed.
    - Please hand phone to instructor if going to the bathroom.
    - No internet access of any kind from anywhere.
- Allowed materials:
    - One A4-sized cheatsheet (front and back, handwritten or printed).
    - Blank sheets of paper for scratch work.
- Please hand phone to instructor if going to the bathroom.

---

*Start of Exam*

## Question 1 (8 pt): Based on the following tree

```bash
             7 
         /      \
       2          2
     /   \       / 
    10    6    9  
```

What is the pre-order, in-order and post-order traversal of the above tree

```bash

(2pt) pre-order:


(2pt) In-order:


(2pt) post-order:


```

(2pt) Is this a binary search tree? 

```bash


```

---

## Question 2 (6 pt): Implement isFib that stores a Fib sequence in a balanced binary search tree 

Given the following unit tests for the isFib:

```java
public class FibTest {
    @Test
    public void fibTree() {
        List<List<Integer>> numbers = new ArrayList<>(
                Arrays.asList(
                        new ArrayList<>(Arrays.asList(0, 1, 1, 2, 3, 5)),
                        new ArrayList<>(Arrays.asList(0, 1, 1, 2, 3, 5, 8)),
                        new ArrayList<>(Arrays.asList(0, 1, 1, 2, 3, 5, 8, 13, 21, 34)),
                        new ArrayList<>(Arrays.asList(0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610)),
                        new ArrayList<>(Arrays.asList(0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55)),
                        new ArrayList<>(Arrays.asList(0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597,
                                2584, 4181, 6765, 10946, 17711, 28657, 46368, 75025, 121393, 196418, 317811, 514229, 832040))
                )
        );

        for (List<Integer> numList : numbers) {
            TreeNode<Integer> root = generateBST(numList);
            assertTrue("test case: " + numList, Fib.isFib(root));
        }
    }

    private TreeNode<Integer> generateBST(List<Integer> sortedNumbers) {
        // TODO: your code here




    }
}
```

---

## Question 4 (5 pt): Suppose 4 friends A, B, C and D are going across a bridge. Their time alone across the bridge is:

```bash
A: 1 min
B: 2 min
C: 12 min
D: 15 min
```

They have to follow the same rule as the "pets across bridge" problem discussed in our lecture.

- Bridge can only allow up to two persons to pass at the same time
- When two persons walk the bridge, they walk at the pace of the slower person

What's the minimal time for all 4 to cross the bridge. List the steps. 

```bash



```

---


## Question 7 (1pt): Single choice. Which statement about the dictionary ADT is False? (!!! This is asking for FALSE)

- (A) Chaining can be used to solve the collision problem in dictionary
- (B) Dictionary function such as ***get(key)*** always has O(1) time complexity
- (C) The hash function needs to have low time complexity, preferably O(1)
- (D) Dictionary can be implemented with array

**Your Answer (for problem 7):**

```

```

---

## Question 9 (1pt): Single choice. Which statement is True?

When considering performance tradeoffs between array, linked list, and binary search tree (BST), which of the following is correct?

- (A) Arrays are always better than linked lists for insertion in the middle, since they don’t require shifting elements  
- (B) Linked lists allow constant-time access to the k-th element, unlike arrays  
- (C) Arrays always provide faster searching than binary search trees, regardless of balance  
- (D) None of the above

**Your Answer (for problem 9):**

```

```

---

## Question 11 (5pt): Coding

Implement the vertical number print.

---

