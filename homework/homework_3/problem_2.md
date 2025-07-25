<img width="20%" alt="image" src="https://user-images.githubusercontent.com/252020/198498203-e969f51f-acc2-4420-96a7-a7bf512ebb27.png">


## (30pt) Stack The ADT

Stack is an ADT (Abstract Data Type) that's very commonly used. 

### Setup

Unlike Queue which is First In First Out (FIFO), Stack is First In Last Out (FILO).

Similar to Queue, Stack can be implemented using either array or list.

The interace of a stack is provided:

```java
public interface Stack<T> {
    boolean push(T val);
    T pop();
    T peek();
    int size();
}
```

### 2.1 Implement Stack Using Array (5 pt)

Implement the ArrayStack where an array is used to store the stack data. For better efficiency, the top of the stack is selected at the **end** of the array. (Why? #exammaterials)

### 2.2 Implement Stack Using LinkedList (5 pt)

Implement the LinkedListStack where a LinkedList is used to store data. Let's use Java's [LinkedList](https://docs.oracle.com/javase/7/docs/api/java/util/LinkedList.html) for this. Same for efficiency, the **front** of the linked list is selected as the top of the stock. (Why? #exammaterials)

### 2.3 MinStack (10 pt)

Design a special kind of stack that can ***retrieve the minimum element in constant time without using loop to visit all the data in the stack***.

The MinStack class is based on your ArrayStack class from problem 2.1 as you can see from the "extends" operator. This means problem 2.1 needs to be done first.

```Java
public class MinStack extends ArrayStack<Integer> {
...
}
```

Complete the MinStack class such that:

- the constructor, pop(), push() work just like in a regular FILO stack. All of these should take constant time (meaning no loop is allowed to iterate elements in the stack)
- actual data should be stored in either or both the current stack and the auxilary [dataStore](https://github.com/a-teaching-goose/2024-spring-143-hw-3/blob/main/src/main/java/Problem2/MinStack.java#L7) stack object.
- getMin() returns the minimum element currently existing in the stack in constant time. *"constant time"* or *"O(1) time"* means to find this minimum value, your code should have use constant number of steps no matter how many data elements exist in the stack. It shouldn't need to loop through all the elements in the stack. Take a look at *testMinStackPushPop* and *testMinStackPush* for examples on how getMin() works.

FYI this is a [leetcode](https://leetcode.com/problems/min-stack/) problem so if it takes too long to solve, there's plenty of solution to learn from online.

### 2.4 Validate Parentheses (10 pt)

Now that you finished the Stack ADT, let's put it to some use.

Given a string containing *just* the characters '(', ')', '{', '}', '[' and ']', implement *ValidParentheses.isValid()* using *your ArrayStack* to determind if the input string is valid. Using other stack implementation will loose you all the points for this problem.

An input string is **valid** if and only if:

- Open brackets must be closed by the same type of brackets, and
- Open brackets must be closed in the correct order.

What about a null or empty string? Glad you asked. These are also considered valid.

Here are some examples of valid parentheses:
- null
- empty
- {}
- ()[]{}
- ([]) and []()
- ({[]}), [()()], ()[](), {}[[]]

On the countrary, the following are not "valid" parentheses string:
- ((]
- [)(}
- )(
- []{{]}
- [x], because none parenthesis character is not allowed

This is also a [leetcode problem](https://leetcode.com/problems/valid-parentheses/).
