<img width="611" alt="image" src="https://github.com/user-attachments/assets/3f04072b-f682-487a-967f-673e37df4c50" />

(sketch from [Duplicate Code](https://refactoring.guru/smells/duplicate-code))

## (20pt) Sum Of Duplicates


### Setup

This task is to dip our hands into the world of algorithm complexity analysis. Think of complexity as the "cost" of some code. This cost can mean time, space or energy. All can eventually be equated to money. Ideally we want our code to be as efficient as possible for lowest cost.

In this task,

-  Given:
    - An integer array (not sorted), and
- Return:
    - the sum of all *non-unique* elements

A *unique element* in an array is the element that appears **exactly once** in the array. And *non-unique* means it appears more than once.

### Scoring

- 10  for writing the *SumOfNonUnique* function.
- 10 points adding at least 5 test cases. Note the next section is already giving you 4 examples. Each of these could be turned into a test case. Also, the tests to add here include the call to the function and comparions using assert* functions.

### Example and Testing

In this task there's bearly any test provided by the instructor, hence not many given unit test cases to see how it works. 

Here are some examples:

Example 1:

```
Input: [3]
Output: 0
Explanation: There's only one element and it appears exactly once. So there's no non-unique element.
```

Example 2:

```
Input: [3, 2]
Output: 0
Explanation: There's no non-unique element.
```

Example 3:

```
Input: [2, 3, 2]
Output: 4
Explanation: There's one non-unique element 2, and it appeared twice so 2+2 is 4
```

Example 4:

```
Input: [2, 4, 2, 1, 4, -5, 4]
Output: 16
Explanation: 2 appeared twice and 4 did 3 times. 2 x 2 + 4 x 3 = 16
```

As part of the TODOs for this task, add your test in [this file](https://github.com/a-teaching-goose/2025-Summer-143A-hw-1/blob/main/src/test/java/Problem3Test.java). You can have more than one function if you like, but do not change any existing tests. 

### (5pt) Bonus point 

How would you improve your code? Write your answer in this [comment section](https://github.com/a-teaching-goose/2025-Summer-143A-hw-1/blob/main/src/main/java/Problem3.java#L10).

"Improve for what?", you ask.

Well, as a starter, efficiency. Think about this: how many times does your code iterate through the array during the run? Every iteration takes time. Each iteration of the loop takes time, and it tends to increase the time a lot when the array size grows. If there's 100 elements in the array and every run it iterates 100 (size of the array) times, that's 10,000 elements to visit. If the array size is 10,000, it becomes 1 million elements to visit.

To see the time complexity, a test called [largeArrayTest](https://github.com/a-teaching-goose/2025-Summer-143A-hw-1/blob/main/src/test/java/Problem3Test.java#L20) is provided with some tips in comments. Run it and see how long it takes. Now make some modification to your *SumOfNonUnique* function, and see whether you can reduce the running time. 

Another possible improvement is code clarity. Is it hard to read? Maybe a better variable name? Some ideas? Sure. [Here](https://a-nickels-worth.blogspot.com/2016/04/a-guide-to-naming-variables.html) is a start.

What about maintainability? Say if you were to add one more test case, how many lines of code do you have to change? Can it be reduced? Try to make it so that one only needs to change two lines to add a new test case. Problem 1 and 2 can be used as good examples of how to do this.
