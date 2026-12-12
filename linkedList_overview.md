# LAB 01: LINKED LIST IN C
## Student Reference Guide – Data Structures

---

## 1. Introduction

A Linked List is a linear data structure in which elements are stored in separate memory locations called **nodes**.

Each node contains:
- **Data:** Stores the actual value.
- **Next:** Stores the address of the next node.

Unlike arrays, linked list elements are not stored in contiguous memory locations.

## 2. Learning Objectives

By the end of this lab, students should be able to:

- Understand the concept of linked lists.
- Understand structures and pointers.
- Create nodes dynamically using `malloc()`.
- Perform insertion and deletion operations.
- Traverse and display a linked list.
- Implement linked lists using C.

## 3. Real-Life Analogy

Consider a train where every coach is connected to the next coach.

- Each coach represents a node.
- Information inside a coach represents data.
- The connection between coaches represents a pointer.
- The last coach has no next coach, represented by `NULL`.

## 4. Structure of a Linked List

A linked list looks like this:

`HEAD → [10 | Next] → [20 | Next] → [30 | NULL]`

Here:
- HEAD points to the first node.
- Every node points to the next node.
- The last node points to NULL.

## 5. Declaration of a Node

### Syntax

```c
struct Node {
    int data;
    struct Node *next;
};
```

### Explanation

- `data` stores the value.
- `next` stores the address of the next node.
- `struct Node *next` is a self-referential pointer.

## 6. Dynamic Memory Allocation

We use `malloc()` to allocate memory dynamically.

### Syntax

```c
struct Node *newNode;

newNode = (struct Node*)malloc(sizeof(struct Node));
```

Remember to include:

```c
#include <stdio.h>
#include <stdlib.h>
```

## 7. Basic Operations

The main operations of a singly linked list are:

1. Creation
2. Traversal
3. Insertion
4. Deletion
5. Searching
6. Counting nodes
7. Reversing a linked list

---

# 8. Practical Programs

## Program 1: Create and Display a Linked List

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node *next;
};

int main() {
    struct Node *head = NULL;
    struct Node *second = NULL;
    struct Node *third = NULL;

    head = malloc(sizeof(struct Node));
    second = malloc(sizeof(struct Node));
    third = malloc(sizeof(struct Node));

    head->data = 10;
    head->next = second;

    second->data = 20;
    second->next = third;

    third->data = 30;
    third->next = NULL;

    struct Node *temp = head;

    while(temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->next;
    }

    free(head);
    free(second);
    free(third);

    return 0;
}
```

**Output:**

```text
10 20 30
```

## Program 2: Insert a Node at the Beginning

```c
void insertBeginning(int value) {
    struct Node *newNode;

    newNode = malloc(sizeof(struct Node));

    newNode->data = value;
    newNode->next = head;

    head = newNode;
}
```

**Logic:**

1. Create a new node.
2. Store the value.
3. Make its next point to the current head.
4. Update head to the new node.

## Program 3: Insert a Node at the End

```c
void insertEnd(int value) {
    struct Node *newNode, *temp;

    newNode = malloc(sizeof(struct Node));

    newNode->data = value;
    newNode->next = NULL;

    if(head == NULL) {
        head = newNode;
        return;
    }

    temp = head;

    while(temp->next != NULL) {
        temp = temp->next;
    }

    temp->next = newNode;
}
```

**Logic:**

1. Create a new node.
2. Store the value.
3. Set its next to NULL.
4. Traverse until the last node.
5. Connect the last node to the new node.

## Program 4: Delete a Node from the Beginning

```c
void deleteBeginning() {
    struct Node *temp;

    if(head == NULL) {
        printf("List is empty");
        return;
    }

    temp = head;
    head = head->next;

    free(temp);
}
```

**Logic:**

1. Check whether the list is empty.
2. Store the current head in temp.
3. Move head to the next node.
4. Free the previous first node.

## Program 5: Count Total Nodes

```c
int countNodes() {
    int count = 0;
    struct Node *temp = head;

    while(temp != NULL) {
        count++;
        temp = temp->next;
    }

    return count;
}
```

---

# 9. Common Mistakes

| Mistake | Explanation |
|---|---|
| Forgetting malloc() | Memory is not allocated for the new node. |
| Forgetting NULL | The last node must point to NULL. |
| Incorrect head update | Can cause loss of the linked list. |
| Not using free() | Causes memory leaks. |
| Incorrect traversal | May cause invalid memory access. |

# 10. Practice Questions

### Basic Level

1. Create a singly linked list with 5 nodes.
2. Display all elements of a linked list.
3. Count the total number of nodes.
4. Find the sum of all node values.
5. Search for a given element.

### Intermediate Level

1. Insert a node at the beginning.
2. Insert a node at the end.
3. Insert a node at a specific position.
4. Delete a node from the beginning.
5. Delete a node from the end.
6. Delete a node from a specific position.
7. Find the maximum and minimum element.

### Advanced Level

1. Reverse a singly linked list.
2. Find the middle node.
3. Find the second-largest element.
4. Detect a loop in a linked list.
5. Remove duplicate elements.

# 11. Viva Questions

1. What is a linked list?
2. What is a node?
3. What is a self-referential structure?
4. Why do we use malloc()?
5. What is the purpose of the head pointer?
6. What is the significance of NULL?
7. What is the difference between an array and a linked list?
8. What is the time complexity of insertion at the beginning?
9. What is the time complexity of traversal?
10. Why should we use free()?

# 12. Quick Revision

| Operation | Time Complexity |
|---|---|
| Traversal | O(n) |
| Search | O(n) |
| Insertion at beginning | O(1) |
| Insertion at end | O(n) |
| Deletion at beginning | O(1) |
| Counting nodes | O(n) |

---

**End of Lab 01 – Linked List in C**

*Learn the logic, understand the pointers, and practise the programs independently.*