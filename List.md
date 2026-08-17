# 📚 Java Collections Framework: List Interface and ArrayList

> **Study Notes**
>
> This document covers the **List Interface** and **ArrayList**, including their features, internal working, commonly used methods, resizing mechanism, time complexity, and frequently asked interview questions.

---

# 📑 Table of Contents

- [1. Collections Framework Overview](#1-collections-framework-overview)
- [2. List Interface](#2-list-interface)
- [3. Features of List](#3-features-of-list)
- [4. List Implementations](#4-list-implementations)
- [5. ArrayList](#5-arraylist)
- [6. Creating an ArrayList](#6-creating-an-arraylist)
- [7. Common ArrayList Methods](#7-common-arraylist-methods)
- [8. Iterating Through an ArrayList](#8-iterating-through-an-arraylist)
- [9. Internal Working of ArrayList](#9-internal-working-of-arraylist)
- [10. Capacity vs Size](#10-capacity-vs-size)
- [11. Resizing Mechanism](#11-resizing-mechanism)
- [12. Removing Elements](#12-removing-elements)
- [13. trimToSize()](#13-trimtosize)
- [14. Different Ways to Create a List](#14-different-ways-to-create-a-list)
- [15. Arrays.asList()](#15-arraysaslist)
- [16. List.of()](#16-listof)
- [17. addAll()](#17-addall)
- [18. remove() Method Overloading](#18-remove-method-overloading)
- [19. Converting a List to an Array](#19-converting-a-list-to-an-array)
- [20. Sorting an ArrayList](#20-sorting-an-arraylist)
- [21. Time Complexity](#21-time-complexity)
- [22. Interview Questions](#22-interview-questions)
- [23. Summary](#23-summary)

---

# 1. Collections Framework Overview

The **Java Collections Framework (JCF)** provides a set of interfaces and classes used to store and manipulate groups of objects.

## Hierarchy

```text
Collection (Interface)
        │
        ▼
      List (Interface)
        │
 ┌──────┼──────────┬──────────┬──────────┐
 ▼                 ▼          ▼          ▼
ArrayList      LinkedList   Vector     Stack
```

The `List` interface extends the `Collection` interface.

Therefore, every class that implements `List` must implement:

- Collection methods
- List-specific methods

---

# 2. List Interface

## Definition

```java
public interface List<E> extends Collection<E>
```

## When Should You Use a List?

Use a `List` when:

- The insertion order must be preserved.
- Duplicate elements are allowed.
- Elements need to be accessed using indexes.

---

# 3. Features of List

## ✅ Ordered Collection

Elements are stored in the same order in which they are inserted.

```java
List<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

System.out.println(list);
```

### Output

```text
[10, 20, 30]
```

---

## ✅ Duplicate Elements Are Allowed

```java
List<Integer> list = new ArrayList<>();

list.add(10);
list.add(10);
list.add(20);

System.out.println(list);
```

### Output

```text
[10, 10, 20]
```

---

## ✅ Index-Based Access

Elements can be accessed using indexes.

```java
list.get(0);

list.get(1);
```

---

# 4. List Implementations

| Implementation | Description |
| :--- | :--- |
| `ArrayList` | Dynamic array |
| `LinkedList` | Doubly linked list |
| `Vector` | Synchronized dynamic array |
| `Stack` | LIFO (Last In, First Out) data structure |

## Common Characteristics

- Order is preserved.
- Duplicate values are allowed.

---

# 5. ArrayList

An `ArrayList` is a **dynamic array**.

Unlike traditional arrays, an `ArrayList` automatically increases its size when necessary.

---

## Traditional Array

```java
int[] arr = new int[10];
```

### Limitation

- The size is fixed.

---

## ArrayList

```java
ArrayList<Integer> list = new ArrayList<>();
```

### Advantage

- The size grows dynamically.

---

# 6. Creating an ArrayList

## Method 1: Using ArrayList Directly

```java
ArrayList<Integer> list = new ArrayList<>();
```

---

## Method 2: Using the List Interface (Recommended)

```java
List<Integer> list = new ArrayList<>();
```

---

## Method 3: Using Generics

```java
List<String> list = new ArrayList<>();
```

### Why Use Generics?

Generics provide:

- Type safety
- Compile-time checking
- Better readability

---

# 7. Common ArrayList Methods

## add()

Adds an element at the end of the list.

```java
list.add(1);
list.add(5);
list.add(80);
```

---

## get()

Returns the element at a specific index.

```java
System.out.println(list.get(0));
```

### Output

```text
1
```

---

## size()

Returns the total number of elements.

```java
System.out.println(list.size());
```

### Output

```text
3
```

---

## contains()

Checks whether an element exists.

```java
list.contains(50);
```

### Output

```text
true
```

---

## remove()

Removes an element.

```java
list.remove(2);
```

Removes the element at index `2`.

---

## set()

Replaces an existing element.

```java
list.set(2, 50);
```

---

# 8. Iterating Through an ArrayList

## Traditional for Loop

```java
for (int i = 0; i < list.size(); i++) {
    System.out.println(list.get(i));
}
```

---

## Enhanced for Loop (for-each)

```java
for (Integer value : list) {
    System.out.println(value);
}
```

---

# 9. Internal Working of ArrayList

Internally, an `ArrayList` uses an array.

```text
ArrayList
     │
     ▼
 Object[]
```

When the internal array becomes full:

```text
Step 1: Create a larger array

        ↓

Step 2: Copy existing elements

        ↓

Step 3: Insert the new element
```

---

# 10. Capacity vs Size

> ⭐ Very important interview question.

---

## Size

The number of elements currently stored.

```java
List<Integer> list = new ArrayList<>();

System.out.println(list.size());
```

### Output

```text
0
```

---

## Capacity

The size of the internal array.

### Default Capacity

```text
10
```

---

## Example

```java
List<Integer> list = new ArrayList<>();
```

| Property | Value |
| :--- | :--- |
| Size | 0 |
| Capacity | 10 |

---

# 11. Resizing Mechanism

## Growth Formula

```text
New Capacity = Old Capacity × 1.5
```

---

## Example

```text
11 → 16
```

---

## Resizing Process

```text
Old Array (Full)

        ↓

Create a Larger Array

        ↓

Copy Existing Elements

        ↓

Insert the New Element
```

---

# 12. Removing Elements

Suppose the list contains:

```text
[10, 20, 30, 40, 50]
```

Remove `30`.

```text
Before

[10, 20, 30, 40, 50]

        ↓

After

[10, 20, 40, 50]
```

All elements on the right side shift one position to the left.

---

# 13. trimToSize()

`ArrayList` does **not** automatically reduce its capacity after removing elements.

Use `trimToSize()` to reduce the internal array size.

```java
list.trimToSize();
```

### Benefits

- Reduces memory usage
- Removes unused internal capacity

---

# 14. Different Ways to Create a List

## Using `new ArrayList()`

```java
List<Integer> list = new ArrayList<>();
```

---

## Using `Arrays.asList()`

```java
List<String> days =
        Arrays.asList(
                "Monday",
                "Tuesday"
        );
```

---

## Using `List.of()` (Java 9+)

```java
List<Integer> list =
        List.of(1, 2, 3);
```

---

# 15. Arrays.asList()

Creates a **fixed-size list**.

```java
List<String> list =
        Arrays.asList(
                "Monday",
                "Tuesday"
        );
```

---

## ✅ Allowed

```java
list.set(1, "Wednesday");
```

---

## ❌ Not Allowed

```java
list.add("Thursday");
```

### Exception

```text
UnsupportedOperationException
```

---

# 16. List.of()

Introduced in **Java 9**.

Creates an **immutable list**.

```java
List<Integer> list =
        List.of(1, 2, 3);
```

---

## ❌ Not Allowed

```java
list.add(4);

list.remove(1);

list.set(0, 100);
```

### Exception

```text
UnsupportedOperationException
```

---

# 17. addAll()

Adds an entire collection to another collection.

```java
List<Integer> list1 =
        new ArrayList<>();

List<Integer> list2 =
        List.of(4, 5, 6);

list1.addAll(list2);
```

---

# 18. remove() Method Overloading

> ⭐ Very important interview question.

---

## remove(int index)

```java
list.remove(1);
```

Removes the element at index `1`.

---

## remove(Object o)

```java
list.remove(Integer.valueOf(1));
```

Removes the object `1`.

---

## Example

```java
List<Integer> list =
        new ArrayList<>(
                List.of(1, 2, 3)
        );

list.remove(1);

System.out.println(list);
```

### Output

```text
[1, 3]
```

---

```java
list.remove(Integer.valueOf(1));

System.out.println(list);
```

### Output

```text
[2, 3]
```

---

# 19. Converting a List to an Array

## Method 1

```java
Object[] array =
        list.toArray();
```

---

## Method 2 (Recommended)

```java
Integer[] array =
        list.toArray(
                new Integer[0]
        );
```

---

## For Strings

```java
String[] array =
        list.toArray(
                new String[0]
        );
```

---

# 20. Sorting an ArrayList

## Using `Collections.sort()`

```java
List<Integer> list =
        new ArrayList<>(
                List.of(2, 1, 3)
        );

Collections.sort(list);

System.out.println(list);
```

### Output

```text
[1, 2, 3]
```

---

## Using `List.sort()`

```java
list.sort(null);
```

Passing `null` uses the **natural ordering**.

---

# 21. Time Complexity

| Operation | Time Complexity |
| :--- | :--- |
| `get()` | O(1) |
| `add()` | O(n) (Worst Case) |
| `remove()` | O(n) |
| Iteration | O(n) |

---

# 22. Interview Questions

## What is the default capacity of an ArrayList?

```text
10
```

---

## What is the difference between size and capacity?

| Size | Capacity |
| :--- | :--- |
| Number of actual elements | Size of the internal array |

---

## Is ArrayList internally implemented using an array?

```text
Yes
```

---

## Does ArrayList automatically shrink after removing elements?

```text
No
```

Use:

```java
trimToSize();
```

---

## What is the difference between `Arrays.asList()` and `List.of()`?

| Feature | Arrays.asList() | List.of() |
| :--- | :--- | :--- |
| Size | Fixed | Immutable |
| `set()` | ✅ Allowed | ❌ Not Allowed |
| `add()` | ❌ Not Allowed | ❌ Not Allowed |
| `remove()` | ❌ Not Allowed | ❌ Not Allowed |

---

# 23. Summary

## List Interface

- Preserves insertion order
- Allows duplicates
- Supports index-based access

---

## ArrayList

- Dynamic array
- Default capacity = `10`
- Growth factor = `1.5`
- Internally uses `Object[]`

---

## Important Methods

```java
add()
get()
set()
remove()
contains()
size()
addAll()
toArray()
sort()
trimToSize()
```

---

> 🚀 Quick Revision:
>
> **List = Ordered + Duplicates + Indexing**
>
> **ArrayList = Dynamic Array + Fast Access + Automatic Resizing**
