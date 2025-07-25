
<img width="45%" alt="image" src="https://user-images.githubusercontent.com/252020/198499274-fac0313b-0efd-4cdf-adbc-f4cca155180f.png">

## Single Linked List

All the following problems are assuming SingleLinkedList is *using a dummy head node*. Linked list does not *need to* have a dummy head, but having it [makes the code easier](https://stackoverflow.com/questions/37324972/what-is-a-dummy-head) to write.

### 3.1 (10 pt) Implement a copy constructor for SingleLinkedList
A [copy constructor](https://www.baeldung.com/java-copy-constructor) initializes a list by making an identical copy of the values in all the nodes in the given list.

This task is to implement the   copy constructor for a SingleLinkedList class. 

```java
    public SingleLinkedList(SingleLinkedList list) {
        // TODO: your code here
    }
```

For example:
Given a list that is  *h->1->2->3*, *h* is the head pointer pointing to a dummy head node. Run:
```java
SingleLinkedList newList = new SingleLinkedList(list);
```
and newList will be initialized as h->1->2->3. *list* and *newList* does **NOT** share any common nodes. This is usually referred to as a *deep* copy. In comparision, "shallow" copy means the list simply points to the same head node. We are looking for a deep copy in this problem.

### 3.2 (10 pt) Remove all nodes with the given value
```java
    public int removeAllOf(int valueToRemove) {
        // TODO: your code here
        return -1; // TODO: replace this with your code
    }
}
```
This function removes *all* nodes whose val equals valueToRemove, and returns the number of node actually removed.

For example:

- If the list is empty, after calling the removeAllOf() with any input, the list will still be empty and return 0
- If the list is 1->2->3, after calling the removeAllOf(3) the list will be 1->2, and return 1
- If the list is 1->2->4->2, after calling removeAllOf(2) the list will be 1->4, and return 2
- If the list is 1->1->4->2, after calling removeAllOf(1) the list will be 4->2, and return 2
- if the list is 3->3->3->3, after calling removeAllOf(3) the list will be empty, and return 4
- If the list is 1->1->4->2, after calling removeAllOf(5) the list will still be 1->1->4->2, and return 0

This is to be done in the original linked list. No new node can be created. 

### 3.3 (10 pt) Reverse a linked list iteratively
```java
public void reverse() {
    // homework
}
```

reverse() reverses the order of nodes (**not just the value**) in a linked list. For example:

* If the list is empty, after calling the reverseIterative() the list will still be empty
* If the list has 1, after calling the reverseIterative() the list will be 1
* If the list has 1->2->3, after calling the reverseIterative() the list will be 3->2->1
* If the list has 1->2->3->4, after calling the reverseIterative() the list will be 4->3->2->1

reverse() works by changing the order of existing nodes *without creating any new node or changing the value of any node*. This is to be done iteratively which means recursion is not allowed.

No additional storage like array, stack, queue or another linkedlist is allowed for this problem.
