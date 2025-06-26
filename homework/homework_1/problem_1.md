<img width="50%" alt="image" src="https://user-images.githubusercontent.com/252020/192609269-910a6de6-dd28-45dd-8f06-4e193d9c18c8.png">

(sketch from [this post](https://dev.to/wdiep10/introduction-to-binary-search-using-javascript-2m15))

## (20pt) Binary Search

Don't know about you but I hate looking for things. Keys in the house. A specific photo in my iPhone album. A [regression bug](https://en.wikipedia.org/wiki/Software_regression) in GitHub commits history. Annoying and frustrating. And this is where computer can help.

Introducing [Binary search](https://www.baeldung.com/java-binary-search)! And let's warm up our 143 quarter by writing the code for it.

### Setup

-  Given:
    -  A sorted (small to large, aka non-decreasing) integer array, and
    - A target integer number
- Return:
    - The index of the array where the target number exists in the array, or
    - -1 if not found (why is -1 okay as an indicator of NOT FOUND?)

### Example

Read the [unit test cases code](https://github.com/a-teaching-goose/2025-Spring-143A-hw-1/blob/main/src/test/java/Problem1Test.java#L12) to understand how the binary search should behave. Given a certain input to the binary search, what is the expected outputs? Tests in software programming is more than just for checking answers. Properly written test codes also act like documentation. It explains the problem to be solved. Like musician can read music notes from other musicians, programmers should be used to reading codes written by others. 

### Notes

If you need help, [here](https://www.geeksforgeeks.org/binary-search/) is a good start. Note that binary search can be implemented with or without recursion. If you are comfortable with recursion already, feel free to use it. Otherwise for-loop would be just fine. In fact, which method do you think is faster? (you can answer this in your code as a comment if you want to)

When the homework is done, your code should pass all the tests that come from the assignment and those your added.

Do not remove or change any given tests in this file. It says the following in the file:

<img width="205" alt="image" src="https://user-images.githubusercontent.com/252020/192611781-34555060-e3a2-43cc-89e3-1a7de7541fcc.png">

