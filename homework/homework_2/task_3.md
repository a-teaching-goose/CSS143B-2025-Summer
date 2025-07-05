<img width="50%" alt="image" src="https://github.com/user-attachments/assets/0ca0d4c7-ced8-4301-8dbc-f0e96653a974" />

photo from this [article about data deduplication](https://towardsdev.com/an-introduction-to-data-deduplication-99c0efde0c18)

## (25pt) Remove Duplicates From A Sorted Array

Duplication is *almost* always bad for computer system. One exception is high availablibility system, and otherwise, it takes additional space to store and wastes precious computing power to sort through. 

### Setup

-  Given:
    - An ascendingly (from small to large) sorted integer array
- Return:
    - The same array with duplicates removed such that every element appears only once. Function returns the new length of all the non-unique numbers.
   
### Example

Given nums = [0, 0, 0, 1, 1, 2, 2, 3, 4, 5, 5]

- Return value is 6
- Array nums becomes [0, 1, 2, 3, 4, 5, ...], array content after index 5 is ignored in tests

Given nums = [0, 0, 0]:

- Return value is 1
- Array nums becomes [0, ...], array content after index 0 is ignored in tests

### Communication Points (5pt)

Same as problem 1, for 5pt out of this 25pt, at the beginning of the code, describe your algorithm in up to 5 sentences in comments. Zero point if it's missing or exceeds 5 senteces. 

### Testing (5pt)
Only 1 test case is provided as an example. **Add at least another 5 cases.** For this, still get in the mindset of *attacking* your own code to make sure it works *no matter what* inputs it takes. The tests should be only added as test cases here:

<img width="50%" alt="image" src="https://user-images.githubusercontent.com/252020/195519640-d8d39ca1-4073-4a25-80d0-f67cd8a35192.png">

### Notes

- You can assume the input array is always sorted in ascending order.
- The return value is the new length after all duplicates are removed.
- The input array is to be modified directly in place (without using extra space such as another array).
- The array should still be sorted ascendingly after duplicates are removed and contain all the unique numbers from the input array.

### Extra Credits (10 pt)
You earn an extra 10 pt if your code has *O(n)* time complexity and *O(1)* space complexity. That means, your code will go through the input array up to 1 pass without using any additional memory in the same order size of the input array. To be eligible for the extra credit, all tests in this problem need to pass. 

