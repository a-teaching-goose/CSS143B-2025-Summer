## THIS IS A SAMPLE
## THIS IS A SAMPLE
## THIS IS A SAMPLE
## THIS IS A SAMPLE

# 2025 Summer UWB CSS 143B Midterm Exam 2

### Rules

- Date: August 07, 2025
- Time: 11:15 PM – 1:15 AM PDT (2 hrs)
- Closed-book exam: 
    - You may not use textbooks, class notes, or any external resources.
    - No electronic devices: Laptops, tablets, calculators, and smartphones are not allowed. 
    - Please hand phone to instructor if going to the bathroom.
    - No internet access of any kind from anywhere. 
- Allowed materials:
    - One A4-sized cheatsheet (front and back, handwritten or printed).
    - Blank sheets of paper for scratch work.
- Please hand phone to instructor if going to the bathroom.

---

*Start of Exam*

Use the following code for the questions

```java
interface Speakable {
    void speak(String words);
}

abstract class Animal implements Speakable {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

abstract class Pet extends Animal {
    public Pet(String name) {
        super(name);
    }
    public abstract void receiveTreat();
    public abstract int getAge();
    public speak(String words, int times) {
        ...
    }
}

class Dog extends Pet {
    private String ownerName;
    private int age;

    public Dog(String name, String ownerName, int age) {
        super(name);
        this.ownerName = ownerName;
        this.age = age;
    }

    @Override
    public void speak(String words) {
        System.out.println("Dog barks: " + words);
    }

    @Override
    public void receiveTreat() {
        System.out.println(name + " happily eats a treat!");
    }

    @Override
    public int getAge() {
        return age;
    }
}

class Cat extends Pet {
    private int age;
    public Cat(String name, int age) {
        super(name);
        this.age = age;
    }
    @Override
    public void speak(String words) {
        System.out.println("Cat meows: " + words);
    }
    @Override
    public void receiveTreat() {
        System.out.println(name + " gracefully eats a treat!");
    }
    @Override
    public int getAge() {
        return age;
    }
}

```

---

## Question 1 (2pt): Single choice. Which statement is correct?

- B. The `speak(String words, int times)` method is an example of **overloading**, while `speak(String words)` in `Dog` is an example of **overriding**.
- D. Overloading and overriding are identical because they both reuse the same method name `speak`.
- A. The `@Override` annotation in `Dog` allows method overloading with a different parameter list.
- C. Both `speak` methods in `Dog` are examples of **overriding** because they share the same name as a superclass method.

---

## Question 3 (2pt): Single choice. Which statement is correct?

- D. If Animal were not declared abstract but still contained the abstract method speak, the code would fail to compile.
- C. An abstract class cannot contain any implemented methods, only declarations.
- B. Animal cannot be instantiated directly because it is declared abstract.
- A. Animal can still be instantiated because being abstract only affects private methods.

---

## Question 6 (5pt): Write a static method that gives a treat only to dogs of age 3 or older.

```java
public static boolean feedOnePet(Animal animal) {
    // TODO: Your code here




}
```

Use this unit test to understand how this function should work.

```java
import org.junit.Test;
import static org.junit.Assert.*;

public class FeedOnePetTest {

    @Test
    public void testFeedOnePet() {
        Object[][] testCases = new Object[][] {
            // { Animal instance, Expected return value }
            { new Dog("Buddy", "Alice", 2), false },   // Dog too young → no treat
            { new Dog("Charlie", "Bob", 3), true },    // Dog old enough → treat
            { new Dog("Max", "David", 5), true },      // Dog older than threshold → treat
            { new Cat("Whiskers", 4), false },         // Not a dog → no treat
            { null, false }                            // Null input → no treat
        };

        for (Object[] testCase : testCases) {
            Animal inputAnimal = (Animal) testCase[0];
            boolean expected = (Boolean) testCase[1];
            boolean actual = Main.feedOnePet(inputAnimal);
            assertEquals("Failed for animal: " + 
                         (inputAnimal == null ? "null" : inputAnimal.getName()), 
                         expected, actual);
        }
    }
}
``` 

## Question 8 (10pt): Implement `equals` for Pet


8.2 (2pt) Why use @Override for equals?

- D. It automatically generates a hashCode() method.
- A. It generates an optimized version of equals() for faster runtime.
- B. It is required for all methods in Java.
- C. It tells the compiler we are overriding a method defined in Object.

---

## Question 9 (10pt): Linked List

9.1 (5 pt) Write a static method swapFirstAndLast for a singly linked list of integers. You are given the head node of a linked list (or null if the list is empty). You must swap only the first and last node in the list.

Requirements:

- Do nothing if the list is empty or has only one node.
- Assume the node class is defined as:

```java
class ListNode {
    int value;
    ListNode next;
    public ListNode(int value) {
        this.value = value;
    }
}
```

Example:

- Input: 1 → 2 → 3 → 4
- Output: 4 → 2 → 3 → 1


---

11.2 (2pt) Collision handling

- B. They use linked lists or trees to store multiple items at the same index.
- D. They call equals() on all keys in the table to rebuild it every time a collision occurs.
- A. They automatically resize the array until no collisions remain.
- C. They reject one of the items to ensure unique indexes.

