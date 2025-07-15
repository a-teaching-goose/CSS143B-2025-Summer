# CSS 143A Midterm Study Guide – Summer 2025

## Exam Info
- **Duration**: 2.5 hours  
- **Format**: Mix of multiple choice, code reading, short answer, and coding  
- **Allowed materials**: One A4 cheatsheet (front and back), handwritten or typed

---

## Topics You Should Understand

### Java Fundamentals
- Constructors and how they are used to initialize objects
- Use of `this` keyword to distinguish instance variables from parameters
- Method overloading and constructor chaining
- Access modifiers (`public`, `private`, `default`) and their effects

### Object References and Copying
- Difference between reference assignment (`ElasticArray b = a`) and object copying (`new ElasticArray(a)`)
- What it means to perform a deep copy vs. a shallow copy
- How object state changes affect copies or shared references

### Arrays and Memory
- Behavior of array references in Java
- How arrays behave when passed to methods
- Array default values (e.g., `int[]` initialized to 0s)
- Resizing an array manually (not built-in like Python or JavaScript)

### Exception Handling (especially in testing)
- What exceptions like `IndexOutOfBoundsException` mean
- How to write JUnit tests that expect exceptions
- When to use `@Test(expected = ...)` vs. try-catch (focus on the former)

---

## Testing and Assertions
- How to write meaningful JUnit 4 test cases
- Use of `assertEquals`, `assertArrayEquals`
- Understanding expected vs. actual outputs
- Thinking about edge cases:
  - Empty arrays
  - Null inputs
  - Arrays of unequal lengths
  - Out-of-bound access

---

## Thinking Critically About Code
- Read short code snippets and predict output
- Identify whether objects share state or operate independently
- Spot subtle issues like:
  - Ineffective `swap()` due to Java's pass-by-value
  - Tests with wrong assumptions (e.g., assuming ascending sort)

---

## Practical Coding Skills

### Basic Algorithms
- Understand Bubble Sort logic and how to:
  - Modify it for descending order
  - Use it with parallel arrays (e.g., sorting names alongside scores)

### Array Resizing Strategy
- Know what happens internally when an array must grow
- Tradeoffs between chunk size, memory use, and performance
- How frequent resizing affects efficiency

### Writing Utility Methods
- `toString()` implementation without using `Arrays.toString()`
- Using loops and string concatenation carefully (e.g., avoiding trailing commas)

---

## Design & Maintenance Concepts
- The three core goals of writing good software:
  - Correctness (program works as intended)
  - Efficiency (performance in time and space)
  - Maintainability (readability, extensibility)

---

## How to Study Effectively

### Practice
- Re-implement and test methods like:
  - Deep copying an object
  - Custom `toString()` methods
  - Safe reading and writing to arrays
  - Sorting algorithms with parallel structures

### Review Lectures & Labs
- Focus on concept explanation and in-class exercises related to ElasticArray
- Revisit how data flows between objects and methods
- Look at previous code reviews or feedback

### Build a Cheatsheet
- Include:
  - Syntax and examples for `@Test`, assertions, and exceptions
  - Key method and constructor patterns
  - Definitions of deep copy, reference assignment, and pass-by-value
  - Example output for code snippets you've tested

---

## Check Your Understanding
- For every concept, ask yourself:
  1. Can I explain this clearly to a friend?
  2. Can I implement it in code?
  3. Can I spot errors or misunderstandings in a test?

---

## Common Mistakes to Avoid
- Confusing shallow copy with deep copy
- Assuming arrays auto-resize like in other languages
- Forgetting that Java passes references by value
- Not testing edge cases (nulls, empty arrays, out-of-bounds)
- Misreading test expectations (especially order)

---
