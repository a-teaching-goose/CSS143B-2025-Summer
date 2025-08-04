# CSS 143B Midterm Exam 2 Study Guide

## Exam Info

- Date: August 07, 2025
- Time: 11:15 PM – 1:15 AM PDT (2 hrs) - Note: not 2.5 hours 
- Closed-book exam: 
    - You may not use textbooks, class notes, or any external resources.
    - No electronic devices: Laptops, tablets, calculators, and smartphones are not allowed. 
    - Please hand phone to instructor if going to the bathroom.
    - No internet access of any kind from anywhere. 
- Allowed materials:
    - One A4-sized cheatsheet (front and back, handwritten or printed).
    - Blank sheets of paper for scratch work.
- Please hand phone to instructor if going to the bathroom.

## Repos for Studying Code

- https://github.com/a-teaching-goose/2025-Spring-143A-elastic-array
- https://github.com/a-teaching-goose/2025-Spring-143A-elastic-array-part-2
- https://github.com/a-teaching-goose/2025-Spring-143A-elastic-array-part-3
- https://github.com/a-teaching-goose/2025-Spring-143A-linked-list-map
- https://github.com/a-teaching-goose/2025-Spring-143A-linked-list-map-2
- https://github.com/a-teaching-goose/2025-Spring-143A-map-aka-dictionary

## Object-Oriented Programming Concepts
- **Abstract classes and interfaces**  
  - Understand what an abstract class is and why it cannot be instantiated.  
  - Know that abstract classes can have both abstract and implemented methods.  
  - Understand interfaces and how classes implement them.  
  - Be able to explain the difference between abstract classes and interfaces.

- **Inheritance and access modifiers**  
  - Know what `protected` means and how it differs from `private` and `public`.  
  - Understand how a subclass accesses inherited fields and methods.

- **Overloading vs. overriding**  
  - Understand what it means to override a method vs. overload it.  
  - Recognize method signatures and how Java determines which method is called.  
  - Understand polymorphism when calling methods on a parent reference pointing to a child object.

- **Using `super` keyword**  
  - Know how `super()` calls the parent class constructor and why it’s used.

- **Virtual table and runtime polymorphism**  
  - Know how Java determines which overridden method to call at runtime.  
  - Understand the concept of a virtual table (vtable).

---

## Implementing Methods
- Be able to write a simple method using `instanceof` to determine object type.  
- Implement methods that act differently based on conditions, such as giving treats only to certain pets.  
- Practice checking for `null` to avoid runtime errors.

---

## Arrays and Index-Based Problems
- Iterating through arrays and checking specific indexes (like odd indexes).  
- Handling edge cases, such as `null` arrays and `null` elements.  
- Using `instanceof` to filter elements by type.

---

## Equality in Objects
- Overriding `equals()` method:  
  - Understand how to check for the same class type.  
  - Compare object fields using `.equals()` for Strings and `==` for primitives.  
  - Understand why `@Override` is used when overriding `equals()`.

- **Object class basics**  
  - Know that all classes implicitly extend `Object`.  
  - Understand what it means to override methods from `Object`.

---

## Linked Lists
- Understand linked list structure (`ListNode`) and how nodes link to each other.  
- Be able to swap the first and last node in a singly linked list.  
- Know when to handle edge cases (e.g., empty list or single-element list).

- **Linked list vs array performance**  
  - Know which operations linked lists are better or worse at compared to arrays.  
  - Understand why inserting at the start of a linked list is more efficient.

- **Stacks using linked lists**  
  - Know how to implement a stack where push and pop can be efficient using a linked list.  
  - Understand why the head is typically used as the top of the stack.

- **Swapping primitives vs. objects**  
  - Know why swapping primitive values in a method doesn’t affect the original variables.  
  - Understand how modifying object fields inside a method can change the original structure.

---

## Recursion – Climbing Stairs Problem
- Be able to write a recursive function to count ways to climb stairs (1-step or 2-steps at a time).  
- Know how recursive calls branch out and create a tree of calls.  
- Understand why naive recursion can be inefficient (repeated subproblems).  
- Be able to draw or describe the call tree for small inputs.

---

## Hash Tables
- **Performance characteristics**  
  - Know why hash tables are faster than arrays and linked lists for lookups (average O(1)).  
  - Understand that they are not as efficient for ordered sequence searching because they do not maintain order.

- **Collision handling**  
  - Understand how collisions can occur when multiple keys hash to the same bucket.  
  - Know that a common collision resolution technique is chaining using linked lists.

---

## Code Readability and Conditions
- Know why unnecessary `else` after a `return` should be avoided.  
- Understand how reducing nested conditions improves readability and maintainability.

---

## Compile-time vs. Runtime Checks
- Understand compile-time method resolution (checking if a method exists in a type).  
- Know why some errors (like calling a method not defined in a parent class) are caught at compile time.  
- Understand runtime behavior when overridden methods are called.

---
