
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

This homework offers a code that simulates a mechanism that implements such behaviors. The goal is to give us a way to see in action how this "magic" OOP feature "polymorphism" works behind the scene. 
