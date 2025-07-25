![image](https://user-images.githubusercontent.com/252020/201439671-04adca0c-67af-4892-ab0b-2371cc7a76cf.png)

## Sort a single linked list RECURSIVELY （25pt)

### Team Project
This task is a team project. The two functions to be implemented can be worked on two separate persons from our class. Follow the comments and add the name of your team members in the code upon finish. If you prefer to work solo, that's also fine. If you want to work on one of the functions but cannot find a team members, please ping the instructor. Peng can also act as your team member. 

### Setup

In this task, we are writing the code to sort a single linked list. 

This problem has been discussed in the lecture. Here's the [slides](https://github.com/a-teaching-goose/CSS143B-2024-Spring/tree/main/week_07_dictionary_recursion).

To be honest, the solution is pretty difficult to come up with (doesn't mean your shouldn't try), and it's not really the point for a homework. To make life a bit easier, the algorithm will be presented to you here. All you need to do is put the idea into code and see it come alive running, backed by tests. The followoing paragraph will describe the algorithm. You might want to pause here for some thinking if you want to challenge yourself to come up with your own algorithm following the above requirements.

Note that his linked list implementation does *NOT* use a dummy node.

### Algorithm

Given a list, e.g.

```
4->2->1->8->5->3->10->9->n
```

The idea is to split it into two halves:

List 1:

```
4->2->1->8->n
```

List 2: 

```
5->3->10->9->n
```

Using the idea of recursion, if we get both list 1 and list 2 sorted, then we'll have

List 1:

```
1->2->4->8->n
```

List 2: 

```
3->5->9->10->n
```

All we need to do now is to **combine** the two lists into one list:

```
1->2->3->4->5->8->9->10->n
```

But how do we sort list 1 and list 2 to begin with? Well, think about this question for a second, out loud even......

This is the same task of sorting a linked list right? Then we can use the same idea recursively. If we break each of these 2 lists into their two halves, sort all the halves and merge them, we can sort list 1 and list 2. 

So to get this task done, we essentially have 3 functions:

1. Break a linked list into two equally sized lists (or size by 1)
2. Sort both halves
3. Merge the sorted halves back into one lists. 

During this process, we cannot allocate any collection data structure like array or queue or array list or stack. And we cannot change any node's value. 

The sort function is provided to you

```java
    public static ListNode sortList(ListNode head) {
        if (head == null) {
            return null;
        }
        if (head.next == null) {
            return head;
        }
        
        // break the list in half from middle
        ListNode mid = findMidAndBreak(head);
        
        // sort the first half and then second half separately
        ListNode firstList = sortList(head);
        ListNode secondList = sortList(mid);
   
        // merge the two sorted lists   
        return mergeSortedSingleLinkedLists(firstList, secondList);
    }
```

This is the "glue" to put all 3 tasks together. And you need to write the other two functions:

- Function 1 (10pt): 

```java
    // break the list in half from middle
    public static ListNode findMidAndBreak(ListNode head) {

    }
```

findMidAndBreak breaks the given list from the middle into two lists. The first half should still start with *head*, and it returns the head node of the 2nd half.

- Function 2 (15pt): 

```java
    // merge the two sorted lists
    public static ListNode mergeSortedSingleLinkedLists(ListNode list1, ListNode list2) {

    }
```

This function takes two sorted linked lists, merges them into one sorted list, and then returns the head node. No new node can be created for this, and both lists can be visited from head to end only once. Do not use any array or any other large storage for this ask. It needs to be done with O(1) space.

Tests are provided for the above two functions. Once both tests passed, the sort list function should also pass its test. And that feels nice. 

### Extra Credits
Implement findMidAndBreak with no more than one loop through the list to get 5 points extra.

Happy sorting :)
