## 📘 2025 Summer CSS 143 A — In-Lecture Quiz

### 📅 Quiz Info

- **Date & Time:** July 1, 2025, 11:20 AM – 11:40 AM (20 minutes)  
- **Policy:** Closed book (no laptop, phone). Cheatsheet (1 page A4 front-and-back) OK. 
- **Submission Instructions:**  
  Write your answers on a blank sheet of paper. Include **your full name** and **student ID** at the top to avoid name duplication. Submit your paper to the instructor when finished.

---

### ❓ Question 1: What will be the output of the following code?

```java
public class Main {
    public static void main(String[] args) {
        int a = 5, b = 10;
        swap(a, b);
        System.out.println("a = " + a + ", b = " + b);
    }

    static void swap(int x, int y) {
        int temp = x;
        x = y;
        y = temp;
    }
}
```

#### Choose one:

**A.** `a = 5, b = 10`  
**B.** `a = 10, b = 5`  
**C.** `a = 0, b = 0`  
**D.** `a = -5, b = -10`

---

### ✅ Answer:
```
(Write your answer here: Single-choice. A, B, C, or D)
```

---

### ❓ Question 2: Modify the code so the values of `a` and `b` are actually swapped in `main` after calling `swap`

#### Desired Output:
```
a = 10, b = 5
```

#### Hint:
Use an array or another wrapper to allow changes to persist outside the method.

#### Code Template (Fill in the missing parts):

```java
public class Main {
    public static void main(String[] args) {
        // TODO: Declare and initialize the array
        // TODO: Call the swap method
        // TODO: Print the swapped values
    }

    // TODO: Define the swap method that modifies the array values
}
```

---
