<img width="50%" alt="image" src="https://user-images.githubusercontent.com/252020/195521321-c98b7530-5cd6-492c-be47-d65effce5ca1.png">
     
[sketch source](http://www.urbansketchers.org/2009/12/sketching-at-historic-bookstore-in.html) 

This homework was developed based on Programming Projects 8.2 & 8.3 on page 518 in our textbook "Absolute Java" 6th edition.

## (40pt) Design OOP for A Media Store

### Setup

A local media rental store needs to write a software to manage some operations for their books and movies. 

There are two kinds of media: book and movie. Both media types have an **id** field as its store unique identifier. 

There are two kinds of book in the store, fiction and romance.

There are two kinds of movie in the store, action and comedy.

Partial class implementation for Book, BookFiciton, BookRomance, Movie, MovieAction, MovieComedy are provided. Your task involves finishing all the parts marked with

<img width="250" alt="image" src="https://user-images.githubusercontent.com/252020/195521213-096c1314-18e8-47f7-8fa4-031822e9ed2a.png">

### Notes

All tests are provided. You do not need to add any more tests, and more importantly, DO NOT CHANGE OR REMOVE any existing tests. Simply leave the test file alone. 

Use the tests as a "user manual" for how the media store functions should work. In specific, two functions to be implemented are

- equals

```java
    @Override
    public boolean equals(Object obj) {
        // homework
    }
```

This function is used to compare a movie with another movie, and a book with another book, but **not** a book with a movie (return false in this case). A movie equals another movie only when their **id** are the same. Same rule for books being equal. 

- calculate late fee

```java
    @Override
    public int calcLateFees(int numOfDaysPastDue) {
        // homework
    }
```

For all books and comedy movies, late fee is calculated by

```
numOfDaysPastDue x lateFeePerDayInDollar
```

For action movies, late fee is calculated slightly differently. Use the same fomula above if the number of days past due are less than 5 days. Otherwise use the following：

```
2 x numOfDaysPastDue x lateFeePerDayInDollar
```

As you can see, action movies are popular and therefore more penalty if returned late.

The calcLateFees functions is declared in an interface:

```java
public interface StoreMediaOperations {
    int calcLateFees(int numOfDaysPastDue);
    int getLateFeeInDollar();
}
```

With this interface, the store can calculate late fees for a mixed set of store medias in a simple for-loop like this

```java
StoreMediaOperations[] s = new StoreMediaOperations[4];
s[0] = new BookFiction("t1", "au1", "g1");
s[1] = new BookRomance("t2", "au2");
s[2] = new MovieAction("r1", "t1");
s[3] = new MovieComedy("r2", "t2");
for (StoreMediaOperations storeMediaOperations : s) {
	fees += storeMediaOperations.calcLateFees(dayMissed);
}
```

Test 'testStoreMediaCalcLateFees' verifies this logic specificially. 
