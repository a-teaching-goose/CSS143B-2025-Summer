<img width="40%" height="1024" alt="image" src="https://github.com/user-attachments/assets/cc17d63f-3f73-4494-8a0b-66141fcfe506" />

## (5pt) Polymorphism Simulator

In the lecture, we showed this simplified diagram explaning how OOP Polymorphis works

<img width="50%" height="855" alt="image" src="https://github.com/user-attachments/assets/fd5e2cbf-a63c-480e-bc17-2f1e5215201c" />

The key idea is a series of tables are used to map the function calls to the right functions. 

If the base class (e.g., Pet) and derived class (e.g., Cat) both have a speak() function, the following code will call the speak() from the Cat class.

```java
Pet pet = new Cat(…);
pet.speak("hello"); // calls the speak from Cat class
```

But if the derived class does not have an overriden function, the function from the based class will be called. For example:

```java
Pet pet = new Cat(…);
pet.getName(); // calls the getName from Pet class
```

This homework offers a code that simulates a mechanism that implements such behaviors. The goal is to give us a way to see in action how this "magic" OOP feature "polymorphism" works behind the scene. Please first read the given tests and code thoroughly to understand the idea. We will also talk about this in the lecture. Once that, add your code [here](https://github.com/a-teaching-goose/2025-Summer-143A-hw-3/blob/main/src/main/java/Task2/OOPSimulator.java#L86) such that tests would pass. 

The code could be as simple as just 4 lines that does the following:

1. Find the object using given refernece
2. Find the vTable using the "memory address" stored in object
3. Find the function address using the "memory address" stored in vTable and function name
4. call the function

The teacher went a big crazy with this homework asking us to implement OOP using OOP, but it's for a good cause. The 'Aha' mement for understanding polymorphism would be worth it and go a long way beyond this class.
