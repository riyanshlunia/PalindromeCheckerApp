# UC8 – Palindrome Check Using Singly Linked List (Half Reversal Technique)

## 1. Running Procedure

Follow these steps to run **UC8**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc8.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc8.java
   ```

5. Run the program:

   ```bash
   java uc8
   ```

6. The program will display whether the given string is a **Palindrome** or **Not a Palindrome** using a linked list approach.

---

## 2. Flow of Program

**Start**  
→ Take string input  
→ Convert characters into a **Singly Linked List**  
→ Find middle using Fast & Slow pointers  
→ Reverse second half of the linked list  
→ Compare first half and reversed second half  
→ Display result (Palindrome / Not Palindrome)  
→ **End**

This unit represents a palindrome validation approach using a **dynamic data structure (Singly Linked List)**.

---

## 3. Objective

The objectives of **UC8** are:

* To implement palindrome checking using a **Singly Linked List**.
* To understand **node creation and traversal**.
* To apply the **Fast and Slow Pointer technique**.
* To perform **in-place linked list reversal**.
* To implement an efficient solution using **O(1) extra space**.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **Custom Node class**
* **Singly Linked List implementation**
* **Node insertion and traversal**
* **Fast and Slow Pointer algorithm**
* **Linked list reversal**
* **Character comparison logic**
* **While loop traversal**
* **Boolean return logic**
* **Efficient memory usage**

---

## 5. Working of UC8 (Use Case 8 – Linked List Based Validation)

### UC8 Description

This use case checks whether a string is a **palindrome** by converting the input string into a **Singly Linked List** and comparing both halves after reversing the second half of the list.

### Steps Performed

1. Program execution begins in the `main()` method.
2. The input string is converted into a linked list where each character becomes a node.
3. Two pointers are initialized:
   * Slow pointer moves one node at a time.
   * Fast pointer moves two nodes at a time.
4. When traversal completes, the slow pointer reaches the middle of the list.
5. The second half of the linked list is reversed using in-place reversal.
6. Nodes from the first half and reversed second half are compared sequentially.
7. If any mismatch occurs:
   * The palindrome condition fails immediately.
8. If all characters match:
   * The string is confirmed as a palindrome.
9. Program ends after displaying the result.

### Outcome

The user receives an efficient palindrome validation demonstrating **linked list manipulation**, **pointer techniques**, and **optimized comparison logic** in Java.

This approach is efficient because:

* It uses only **constant extra memory**
* It performs comparison in **linear time**
* It avoids creating additional data structures

---

## Source Code (UC8)

```java
class Node {
    char data;
    Node next;

    Node(char data) {
        this.data = data;
        this.next = null;
    }
}

public class uc8 {

    Node head;

    void insert(char c) {
        Node newNode = new Node(c);

        if (head == null) {
            head = newNode;
            return;
        }

        Node temp = head;
        while (temp.next != null)
            temp = temp.next;

        temp.next = newNode;
    }

    Node reverse(Node node) {
        Node prev = null;
        Node current = node;
        Node next;

        while (current != null) {
            next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        return prev;
    }

    boolean isPalindrome() {

        if (head == null || head.next == null)
            return true;

        Node slow = head;
        Node fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        Node secondHalf = reverse(slow);
        Node firstHalf = head;

        while (secondHalf != null) {
            if (firstHalf.data != secondHalf.data)
                return false;

            firstHalf = firstHalf.next;
            secondHalf = secondHalf.next;
        }

        return true;
    }

    public static void main(String[] args) {

        String input = "madam";

        uc8 list = new uc8();

        for (char c : input.toCharArray()) {
            list.insert(c);
        }

        if (list.isPalindrome()) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not Palindrome");
        }
    }
}
```