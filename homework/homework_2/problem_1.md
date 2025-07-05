<img width="434" alt="image" src="https://user-images.githubusercontent.com/252020/195514792-9c2b6c7f-3b1e-42ba-978d-25cafdc147b1.png">

## (25pt) The Dutch National Flag Problem

Believe it or not, there's a [wiki page](https://en.wikipedia.org/wiki/Dutch_national_flag_problem) for this exact problem. This problem is also popular in coding interview and [here](https://leetcode.com/problems/sort-colors/) is the LeetCode version. 

This problem is a sorting algorithm but for a specific kind of input array. If you think of bubble sort, that takes a nested loop to finish, and this one on the other hand, only takes 1 loop, which is a lot more efficient in term of running time. This is also a good exercise for Java basics.

### Setup

-  Given:
    - An array with only 0, 1, 2. There could be duplicates. All 3 numbers must all appear at least once. Not necessarily sorted in any way.
- Return:
    - The same array with all the 0s on the left, 1s in the middle and 2s on the right.

0, 1, 2 here represent color. So the test is written like this:

<img width="30%" alt="image" src="https://user-images.githubusercontent.com/252020/195516327-81f2fa0a-3a1c-4f7e-8d98-f91e040f50a6.png">


### Example

Please use the provided [unit tests](https://github.com/a-teaching-goose/2024-spring-143-hw-2/blob/main/src/test/java/Problem1Test.java#L12) for examples.

### Communication Points

For 5pt out of this 25pt, at the beginning of the code, describe your algorithm in up to 5 sentences in comments. Zero point if it's missing or exceeds 5 senteces. Imagine your description here is so a 5-year old could understand.

<img width="40%" alt="image" src="https://user-images.githubusercontent.com/252020/195516524-37e55a95-8b81-444d-aa5d-33baafef75fd.png">

### Notes

- The code is to be done with 1-pass through the array. No additional array can be used. Result should be in the same array provided.
- 1-pass or loosely *O(n)* if you know big O notation, doesn't always mean going from front to end or end to front. It could be from front and end at the same time.
- No sorting function of any kind is allowed. Those won't work with 1-pass through the array anyway.
- Counting how many 0s, 1s, and 2s and then rewriting the array is 2-pass, not 1-pass.

### Want more challenge?

Try it on [Leetcode](https://leetcode.com/problems/sort-colors/) too. See if you could pass all the tests there.

