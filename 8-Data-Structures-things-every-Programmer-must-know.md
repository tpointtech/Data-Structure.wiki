Data structures are a special way to organize and store data in computers so that it is easier to perform data operations. Data structures are used in many areas of Computer Science and Software Engineering.

Nearly every program and software system has data structures. [Data structure](https://www.tutorialandexample.com/data-structures-tutorial) are also covered in the foundations of Computer Science as well as Software Engineering. This topic is crucial for Software Engineering interview questions. Developers must be familiar with data structures.

This article will briefly explain 8 data structures that every programmer should know.

* [Array](https://github.com/tpointtech/Data-Structure/wiki/8-Data-Structures-things-every-Programmer-must-know#1-array)
* [Linked list](https://github.com/tpointtech/Data-Structure/wiki/8-Data-Structures-things-every-Programmer-must-know#2-linked-list)
* [Stacks](https://github.com/tpointtech/Data-Structure/wiki/8-Data-Structures-things-every-Programmer-must-know#3-stacks)
* [Queue](https://github.com/tpointtech/Data-Structure/wiki/8-Data-Structures-things-every-Programmer-must-know#4-queues)
* [Hash Table]( https://github.com/tpointtech/Data-Structure/wiki/8-Data-Structures-things-every-Programmer-must-know#5-hash-tables)
* [Tree](https://github.com/tpointtech/Data-Structure/wiki/8-Data-Structures-things-every-Programmer-must-know#6-trees)
* [Heap](https://github.com/tpointtech/Data-Structure/wiki/8-Data-Structures-things-every-Programmer-must-know#7-heaps)
* [Graph](https://github.com/tpointtech/Data-Structure/wiki/8-Data-Structures-things-every-Programmer-must-know#8-graph)

## 1. Array

An array is a fixed-size structure that can hold items of the exact same data type. An array can contain integers, floating-point numbers or strings. It also includes arrays of multiple arrays (such a 2-dimensional array). Random access is possible with arrays because they are indexed.

### Array operations

**Traverse:** Look at the elements and then print them.

**Search:** Find an element within the array. Search the element using its index or its value

**Update:** Change the value of an element in a particular index

You cannot insert elements into an array or delete elements from it immediately. Arrays are limited in size. To insert an element into an array, you must first create a new array of increased size (currently size + 1), copy existing elements, and then add the element. You can also delete an element from an array with a smaller size.

### Applications of arrays

These are used to create other data structures like [array lists](https://www.tutorialandexample.com/array-data-structure/), heaps or hash tables, vectors, and matrices.

This is used for various sorting algorithms, such as quick sort, insertion sort, bubble sort, and merge sort.

## 2. Linked list

A linked list is a linear sequence that contains items linked in a linear order. You must access data sequentially. Random access is not possible. Linked lists allow for a flexible and simple representation of dynamic sets.

Let's take a look at the terms linked lists. Figure 2 will give you a better idea.

Nodes are the names given to elements in a linked listing.

Each node has a key and a pointer for its successor node, also known as next.

Head refers to the first element in the linked list.

The tail is the last element in the linked list.

These are the different types of linked list available.

List that is only linked Only forward-facing items can be rearranged.

Doubly linked List You can reverse the order of items by traversing them in either forward or backward directions. Prev is an additional pointer that points to the previous node.

Circular linked lists-- [Linked list](https://www.tutorialandexample.com/linked-list-data-structure/)s in which the prev and next pointer of the heads point to the tails, respectively.

### Operation of linked lists

**Search:** Use a linear search to find the element that contains the key k from the linked list. This will return a pointer to the element.

**Insert:** Add a key to the linked lists. Insertion can be done in three ways: insert at beginning, end and middle of list.

**Delete:** Removes element x from a linked list. A single step cannot be used to delete a node. You can delete a node in three ways: delete at the beginning, delete at the end and delete at the middle.

### Applications for linked lists

This is used in compiler design for symbol table management.

This is used to switch between programs by using Alt + Tab (implemented with Circular Linked List).

## 3. Stacks

A stack is a LIFO structure that allows you to access the last element at once. It can be found in many programming languages. Because it looks like a real-world stack, a stack of plates, this structure is called "stack".

### Stack operations

Below are the two basic operations that can all be done on a stack. To get a better understanding, please refer to Figure 3.

**Push:** Add an element to the top of the stack.

**Pop:** Delete and return the topmost element.

To check the status of a stack, you can use the following functions.

**Peek:** Returns the top element of the stack, without deleting it.

**IsEmpty:** Find out if the stack has been empty.

**IsFull:** Find out if your stack is full.

### Application of stacks

This is used for expression evaluation (e.g. Used for expression evaluation (e.g.

This is used to implement function calls in Recursion Programming.

## 4. Queues

A queue is a FIFO structure, which means that the first element to be accessed can be accessed first. It can be found in many programming languages. Because it looks like a real queue, people are waiting in queues to get into the queue.

### Queue operations

Below are the basic operations that can occur in a [Queue](https://www.tutorialandexample.com/queue-data-structure/). For a better understanding of queue operations.

Enqueue - Insert an element at the end of the queue

Dequeue - Delete the element at the start of the queue

### Application of queues

Multithreading thread management software.

This is used to implement queueing systems (e.g. Priority queues

## 5. Hash Tables

A Hash Table stores data structures that store values with keys associated with them. It also supports efficient lookup if the key associated with each value is known. It is therefore very efficient at inserting and searching regardless of how large the data may be.

Direct Addressing is a method that uses one-to-one mapping of the keys and values when storing data in a table. This approach is not ideal for large numbers of key-value pairs. Given the amount of memory on a computer, this table may become too large and make it difficult or impossible to store. This problem is avoided by using hash tables.

### Hash Function

The hash function (h), a special function, is used to solve the above problem of direct addressing.

Direct accessing stores a key value in slot k. We calculate the table's index (slot) for each value. The hash value, which is the index of the table to the value, is the value that is calculated by the hash function for key k.

h(k) = k % m

h: Hash function

k: The key from which the hash value should been determined

m: The size of the hashtable (number of available slots). A prime value not very close to a power of 2 is a good choice.

Consider the hash function H(k) = 20 %, where the hash table size is 20. We will calculate the hash value for each key to determine where the index should be in the hash tables. Let's say we have the keys hash and hash table index.

1 - 1%20 1

5 - 5%20-5

23 - 23%20, - 3

63- 63%20- 3

The collisions can occur when the hash function generates an identical index for more keys than one. These are the examples we have seen. You can solve collisions by choosing a suitable hash function, h, and using techniques like chaining or open addressing.

### Applications of hash tables

This is used to implement database indexes.

This is used to implement associative arrays.

This is used to implement the "set” data structure.

## 6. Trees

[Trees](https://www.tutorialandexample.com/tree-in-ds/) are hierarchical structures that link data together. This structure is not like a linked listing, where items are linked in linear order.

Over the decades, a variety of tree types have been created to meet specific constraints and suit different applications. Examples include binary search tree (B tree), treap red-black tree (treap), splay tree AVL tree and the n-ary.

### Binary Search Trees

Binary search tree (BST) is, as its name implies, a binary tree in which data is organized in a hierarchical manner. This data structure stores the values in sorted order.

These attributes are present in every node of a binary search tree.

Key: The value stored within the node.

Left: The pointer towards the left child.

Right: The pointer towards the right child.

p: Pointer to the parent node.

Binary search trees have a distinctive property that makes them stand out from other trees. This property is called the binary-search tree property.

Let x be an element in a binary search tree.

If y is a subtree node of x, then the value of y.key = x.key

If y is a subtree node of x, then the value of y.key = x.key

### Tree applications

**Binary Trees:** These trees are used to implement expression solvers and expression parsers.

**Binary Search Tree:** Used in many search apps where data are constantly entering or leaving.

Heaps are used by JVM (Java Virtual Machine), to store Java objects.

Treaps are used in wireless networking.

You can find my articles on 8 tree data structures and binary search trees that self-balance.

8 Tree Data Structures That Are Worth Knowing

A look at 8 tree data structures

Self-Balancing Binary search Trees 101

Introduction to Self-Balancing Binary search Trees

## 7. Heaps

A Heap is an example of a [binary tree](https://www.tutorialandexample.com/traversal-of-binary-tree/) in which the parent nodes are compared with their children and their values, and are then arranged accordingly.

Let's see how we can represent heaps. Trees and arrays are both possible ways to represent heaps. how to represent a binary heap with a binary tree or an array.

There are two types of heaps.

**Min Heap** -- The key of a parent is equal or less than its children's. This property is known as the min-heap. The heap's minimum value will be found in the root.

**Max Heap** -- The key of a parent is greater or equal to its children's. This property is known as the max-heap. The heap's maximum value will be found in the root.

### Applications of heaps

Use in Heapsort Algorithm

This is used to implement priority queues because the priority values can order according to the heap property. An array can also be used to implement the heap.

Queue functions can also be implemented with heaps in O(log n).

This is used to determine the kth smallest or largest value in an array.

You can find my article on how to implement a heap with the Python heap Q module.

Introduction to Python Heap Q Module

This is a simple introduction to Python's heap-q module.

## 8. Graph

A graph is composed of a finite number of nodes or vertices and a set edges linking these nodes.

The number of vertices within a graph determines its order. The number of edges within a [Graph](https://www.tutorialandexample.com/graph-data-structure/) determines its size.

If two nodes are connected by the same edge, they are considered to be adjacent.

### Directed graphs

If all edges of a graph G have a direction that indicates what is the start and end vertex, it is called a directed graph.

(u,v) is incident to vertex u or leaves it and is incident or enters vertex vertex.

Self-loops : Edges that run from a vertex to themselves.

### Undirected Graphs

If all of its edges are in the same direction, a graph G is undirected. It can travel between the two vertices in either direction.

A vertex that is not connected to another node in the graph is considered isolated.

### Application of graphs

This is used to represent social media networks. Each user is a vertex. When users connect, they create an edge.

This is used to represent search engines and web pages. Hyperlinks are used to link web pages together on the internet. Each page is a vertex, and the hyperlink between two pages represents an edge. This is used for Page Ranking in Google.

This is used to represent routes and locations in GPS. The edges are the paths connecting locations and the vertices are the locations. This is used to determine the shortest route from one location to another.