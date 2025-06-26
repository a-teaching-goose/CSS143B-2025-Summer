<img width="50%" alt="image" src="https://user-images.githubusercontent.com/252020/192613380-58793445-1a88-49f9-b8d3-442058450e80.png">

## (20pt) Bubble Sort

In task 1, the input array of the binary search has to be sorted. But how does one sort an array in the first place?

In this task, we are answering this by writting the code to sort an array. There are many sorting algorithms, some faster, some slower. The algorithm we are implementing is called bubble sort. It is fast enough for an array of smaller size. 

### Setup

-  Given:
    - An integer array, and
- Return:
    - The same array (do not allocate another array) with all the original numbers in sorted order 

### Example

Read the [unit test cases](https://github.com/a-teaching-goose/2025-Spring-143A-hw-1/blob/main/src/test/java/Problem2Test.java#L8) to understand how the code should behave. Only one input and its corresponding output is provided. You will be adding more as part of this task.

### Scoring

- 10 points for finishing the bubble sort
- 10 points for adding 5 more test cases. These test cases can be added only in these part:

<img width="50%" alt="image" src="https://user-images.githubusercontent.com/252020/192615407-09a541d4-bd4a-4911-8064-c3e23093c114.png">

- No additional space of the size of the array can be used. This is called "in-place" or *O(1)* space. We'll talk about big O notation at a later time.

### Testing

*"But, what do I write in a test?"*, you ask. Great question!

When you write test, imagine your code will be used on an airplane that you yourself will ride some day. You want to make sure the code does what it's supposed to do and does not **misbehave**. When writing code, even for your own function, get in the mindset of a challenger to try to "break" the code by showing it does not work properly with various possible inputs. For example:

- What if the input array is already sorted?
- What if the input array is reversely sorted, from large to small?
- What if it's all the same numbers?
- Does it work with negatie numbers?
- What if there's duplicates?

If you have a coding buddy in this class, try writing test cases against each other's bubble sort, and see if you can break your buddy's claim that his code "works fine".

### "TODO"

IntelliJ has a pretty cool function to mark and list TODO in the code. We are using this in our 143B to list all the work to do for a homework. 

<img width="499" alt="image" src="https://user-images.githubusercontent.com/252020/192615704-e55d70cb-100d-4d34-addf-3356bb4c9bc5.png">

Click it and you'll see all the places where your attention and work are needed.

### Wait, but how does bubble sort work?

It works by comparing neighbouring elements and making swaps if numbers are out of order. And the code would continue doing this (hint: in a loop) until all numbers are in the right order. 

Bubble sort will be discussed in class. If you need help understanding it, [here](https://www.geeksforgeeks.org/bubble-sort/) is a good start. 



