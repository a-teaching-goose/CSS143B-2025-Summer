<img width="30%" height="374" alt="image" src="https://github.com/user-attachments/assets/8eb3fe0f-6a82-464c-b68f-405802e5b816" />


## A (Mini) Search Engine (60pt)

Ready to take on google yet? Let's give it a try. We'll call this "project Elgoog" ;)

In this project, we are going to build a mini search engine that can perform fast phrase search. 

The idea and algorithm design of this project original came from [this unfortunately-no-longer-avaialble post :(](http://www.ardendertat.com/2011/05/30/how-to-implement-a-search-engine-part-1-create-index/). The original post was using Python. Here we'll use Java, and it's been built into a fully functional website. 

This project and its solution are discussed in greater details in [4 "walkthrough" videos](https://www.youtube.com/playlist?list=PLmZYijop2pDatP34RIAYGXsCJfNTUG5RR).

### The Search Engine

- The search engine Elgoog keeps a "collection" of documents (e.g. [here](http://35.89.61.70:8081/docs) for an example).
- Each "document" contains a string of english words.
- A search phrase is a list of english words spearated by one or more white spaces.
- For a search request, Elgoog returns an ascendingly sorted list of *document id* that contain the search phrase in exact matches ("exact" means both words & order of words).

[Here](https://github.com/a-teaching-goose/2025-Spring-143-final-project/blob/main/src/test/java/IntegrationTest.java#L46) are some test cases to help you understand it.

### The Assumptions

To simplify things, one can make the following assumptions:

- Search is conducted in the unit of English word (e.g. search won't work on paritial match of any word). 
- Search phrase only contains a list of english words.
- Words in search phrase and documents are separated by white spaces.
- For simplicty, each document is represented by a String of words, and all words are lowercase.
- No non-alphabetical character exist in any document and search phrase.

### The Website

The code for website is way beyond this class, so this part is provided to you. It's written using [Spring Boot](https://spring.io/projects/spring-boot). It uses an in-memory database to store the documents and index. To finish this project successfully, you just need to know how to start the website to write code and test it. 

After this 143 semester, this project would also be a good starting point if you need to create a website of your own. This website actually was made from recycling a startup project of the instructor.

[Here](http://ec2-18-236-66-224.us-west-2.compute.amazonaws.com:8081/) is what the project website looks like when the search engine code is finished. Use this to see how searching should work.

The website works on port 8081. On your local machine, open it by typing *http://localhost:8081* in a browser.

There are 3 services:

1. http://localhost:8081: The main search home page. */search* and */home* are redirected to the same home page
2. http://localhost:8081/docs: Shows all the documents currently used
3. http://localhost:8081/reindex: Replace the documents with a new set

### The Tasks

The indexer is already implemented so what's to be done is just the searcher:

- [Indexer, already completed](https://github.com/a-teaching-goose/2025-Spring-143-final-project/blob/main/src/main/java/edu/uwb/css143/service/IndexerImpl.java#L12): Process documents into a data structure named *index* that allows faster searches on the same data set. Read this code to understand how the index is structured.
- [Searcher, to do](https://github.com/a-teaching-goose/2025-Spring-143-final-project/blob/main/src/main/java/edu/uwb/css143/service/SearcherImpl.java#L62): Search given phrases using the index.

Indexing is to be executed only once when a set of documents are loaded into the website (at startup or through the */reindex* service), while the searching should be carried out against the same index for the same set of documents.

Upon finish, not only your test should pass all the tests, its search performance should beat an given [naive search](https://github.com/a-teaching-goose/2025-Spring-143-final-project/blob/main/src/main/java/edu/uwb/css143/service/SearcherImpl.java#L30). 

Here's an example:

<img width="30%" height="541" alt="image" src="https://github.com/user-attachments/assets/5d64d558-0eb0-4c68-bc4a-6da03ba4071e" />

Here our search only takes about 15% of the running time of the naive search.

### The Tests

#### Unit tests

Unit tests for indexer and searcher are provided. Upon finish, these tests should pass.

#### Integration tests

Integration tests that verifies indexer and searcher work together correctly are provided. Upon finish, these tests should pass. Extra credits for adding more tests. See below for details.

#### E2E (end to end) tests

Start the webiste on your dev machine. Then go to browser and type "http://localhost:8081" in the address bar. This brings up the website's search page. Use this to verify your indexing and searching work end-to-end altogether by making searches and checking results. The output also compare your search result with the naive search both in terms of search result and running time. If the search results don't match, very likely your code needs some further work.

Note that all the above kinds of tests will be run in the GitHub pull request bot validation.

<img width="30%" height="237" alt="image" src="https://github.com/user-attachments/assets/e5cd1e36-5522-4225-80c7-9b7066a21019" />


### The Design

Ready for taking on this work? The design of indexer and searcher is [here](design.md).

### Extra Credits
- (3pt) Add a new integration test (in its own function) in [IntegrationTest](https://github.com/a-teaching-goose/2025-Spring-143-final-project/blob/main/src/test/java/IntegrationTest.java) with at least 5 new documents, and at least 3 search cases. This is a new test with new documents, not new additional documents to the existing test. DO NOT CHANGE THE EXISTING TESTS. The "3 search cases" means 3 different search phrases. And of course, this new test needs to pass to qualify for the extra credits.
- (1pt) Answer [this question](https://github.com/a-teaching-goose/2025-Spring-143-final-project/blob/main/src/main/java/edu/uwb/css143/service/SearcherImpl.java#L13) in comments.
- (1pt) Your search performance does beat the naive version performance. Add your proof [here](https://github.com/a-teaching-goose/2025-Spring-143-final-project/blob/main/src/main/java/edu/uwb/css143/service/SearcherImpl.java#L71).
- (1pt) the footer of the website says this 

<img width="30%" height="245" alt="image" src="https://github.com/user-attachments/assets/fee8b290-7b6e-4a39-99da-69a24600c8f4" />

This doesn't look right. Add a fix to correct this to "UW Bothell CSS 143B, by [your name]", replace "your name" with your actualy name.
