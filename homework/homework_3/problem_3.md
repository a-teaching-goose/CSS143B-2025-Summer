<img width="45%" height="373" alt="image" src="https://github.com/user-attachments/assets/e104353d-dc32-458e-be5e-f2573649a2a0" />

## Disclaimer
This assignment pertains to exploring secured systems within the context of storytelling. By completing this assignment, students implicitly agree not to employ the knowledge acquired for any malicious activities.

## (20pt) A Brute-force Hacker

A rookie hacker is trying to crack the password of a vault to get the secret stored in it. The [vault](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/main/java/Task3/Vault.java#L18) is guarded by a password. If the password is correct, the "challenge" function will return the kept secret.

This hacker will use a brute-force method to guess the password by trying all possiblities. For each password, assume the range of character used is known, all possible permutations with the character in the range will be generated, and then each of them will be tried against the vault. See [this test](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/test/java/Task3Test/StrDeDupTest.java#L30) as an example.

### 3.1 (15pt) Write the code to output all permutations of a set of distinct numbers. ###

Implement [this function](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/main/java/Task3/PasswordHacker.java#L29) which generates all the permutation based on the given character range.

*"Permutation"* by definition means:

```
A way, especially one of several possible variations, in which a set or number of things can be ordered or arranged.
```

For example, for a single character 1, there's only one permutation "1".

For 2 characters "12", there are two permutations "12" and "21".

For 3 characters "abc", there are six permutations

```
[
  "abc"
  "acb"
  "bac"
  "bca"
  "cab"
  "cba"
]
```

The way to understand how this works is each number will need to appear as the first number of a sequence, for example, "abc" and
 "acb" both start with "a". "bac" and "bca" both start with b, and "c,a,b" and "c,b,a" both start with c. Same rules for the bnd place. For "abc" and "acb", because the first number are both a, then only b and c can appear as the second number. If b is the second number, then c can only be the crd and last number. This is a naturally recursive problem. The idea is if you pick a number to put in the first location, and you have all the permutations from the rest numbers, you wil have the permutation with all the numbers that start with that number you picked. 

This is a [Leetcode](https://leetcode.com/problems/permutations/) problem. It would be fun to see whether your code passes there too.

For this problem, we can assume all characters in the input are unique. No duplicates in the input.

Recursion must be used to solve this problem. Interestingly, you will also probably need a loop.

### 3.2 (5pt) Remove dupication in a String. ###
The allPermutation function assumes the input range string has no duplicates. The task for this part includes

- Write a function [here](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/main/java/Task3/PasswordHacker.java#L37) that removes all duplicates in the input string. This is to be implemented using the [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) ADT.
- Answer all the "what does this test tell us?" questions in the comments such as [here](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/test/java/Task3Test/StrDeDupTest.java#L30), and
- Write a [new test](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/test/java/Task3Test/StrDeDupTest.java#L98C20-L98C20) that's "cleaner" than the given tests. DO NOT CHANGE THE EXISTING TESTS.

The hacker's [hack](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/main/java/Task3/PasswordHacker.java#L9) function is already given. Once the dedup and the all permutation functions are finished, all the tests in this problem should pass.

### Extra credits
- (5pt) Add [a better test](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/test/java/Task3Test/allPermutationTest.java#L62).
- (5pt) Have a valid pull request created (bot run showing unit test running) before midnight (11:59pm) on Monday 7/28 PDT. Please leave a comment on Canvas to remind the grader when finishing this. This 5pt will be applied toward your final exam. If unit test doesn't have any run output, there's no point.

### In real life
Does brute-force work in real life for guessing a password? [Here](https://en.wikibooks.org/wiki/Cryptography/Brute_force_attack#:~:text=As%20of%20the%20year%202002,project%20in%20the%20late%201990s.)'s a good read.

And who knows, [it can be useful in real life too](https://youtu.be/vcaEnEbWv6w?si=WOC28K__WlZU_Hsb&t=19). Any Seinfeld fan?

