## SAMPLE! 
## SAMPLE! 
## SAMPLE! 
## SAMPLE! 
## SAMPLE! 
## SAMPLE! 
## SAMPLE! 

### 2025 CSS 143A Summer Midterm Exam 1

(2pt) What happens when the following code is executed?

```java
ElasticArray original = new ElasticArray(20, 15);
original.write(19, 10);
ElasticArray copy = new ElasticArray(original);
original.write(19, 20);
System.out.println(copy.read(19));
```


(2pt) Consider the following code snippet from the ElasticArray class:

```java
public ElasticArray(int capacity, int chunkSize) {
    this.chunkSize = chunkSize;
    this.capacity = capacity;
    data = new int[capacity];
}

public ElasticArray(ElasticArray anotherArray) {
    this.chunkSize = anotherArray.chunkSize;
    this.capacity = anotherArray.capacity;
    data = new int[capacity];
    for (int i = 0; i < capacity; i++) {
        this.data[i] = anotherArray.data[i];
    }
}
```

Main code

```java
public static void main(String[] args) {
    ElasticArray a = new ElasticArray(5, 5);
    a.write(0, 42);
    a.write(1, 100);

    ElasticArray b = a; // reference copy
    ElasticArray c = new ElasticArray(a); // deep copy

    b.write(0, 77);     // modifies 'a' and 'b' shared data
    c.write(1, 200);    // modifies only 'c'

    System.out.println(a.read(0) + " " + a.read(1));
    System.out.println(b.read(0) + " " + b.read(1));
    System.out.println(c.read(0) + " " + c.read(1));
}
```

What will this program print? (Note: you should be able to answer this without running the code)

```


```

(10pt) You are given a class ElasticArray that stores an internal int[] array with a variable capacity. You are to override the toString() method so that it returns the contents of the array in a comma-separated format, such as:

````
{1,2,3,4}
````

Example 1:

```java
ElasticArray arr = new ElasticArray(4, 5);
arr.write(0, 10);
arr.write(1, 20);
System.out.println(arr.toString());
```

Output

```
{10,20,0,0}
```

Example 2:

```java
ElasticArray arr = new ElasticArray(4, 5);  // initial capacity = 4
arr.write(9, 99);  // triggers capacity increase to fit index 9
System.out.println(arr.toString());
```

Output

```
{0,0,0,0,0,0,0,0,0,99}
```

Your code

```java
@Override
public String toString() {







}
```


(2pt) When designing the ElasticArray class, you choose a chunkSize that controls how much the array grows each time it needs to resize.

What is the best way to decide the appropriate chunkSize to use?

- A. Always choose a large chunk to minimize the number of resizes
- B. Always choose the smallest possible chunk to avoid wasting memory
- C. The chunk size does not matter if you call write() only once
- D. Choose the chunk size based on whether your application values memory efficiency or write speed more

(10pt) Write code to implement a binary search in array sorted in ascending order.

```java



```

(2pt) Consider the following Java method:

```java
static void swap(Float x, Float y) {
    Float temp = x;
    x = y;
    y = temp;
}
```

And this code that calls it:

```java
Float a = 10;
Float b = 20;
swap(a, b);
System.out.println(a + " " + b);
```

What will this program print and why?

```



```


(3pt) You are given three parallel arrays:

```java
int[] scores = {85, 92, 75, 60, 95};
String[] names = {"Alice", "Bob", "Charlie", "David", "Eve"};
int[] ids = {1002, 1005, 1001, 1003, 1004}; // unique student IDs
```

Each scores[i] corresponds to names[i] and ids[i].

Your task is to sort all three arrays in descending order by score. If there is a tie in the score, break the tie using the name in ascending alphabetical order (A-Z). All data must remain aligned.

Expected Output After Sorting:

```
scores: [95, 92, 85, 75, 60]
names:  ["Eve", "Bob", "Alice", "Charlie", "David"]
ids:    [1004, 1005, 1002, 1001, 1003]
```

Implement this using bubble sort, not built-in sorting methods like Arrays.sort().

```java
public static void bubbleSortByScoreThenName(int[] scores, String[] names, int[] ids) {










}
```
