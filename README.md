# UC7 – Palindrome Check Using Deque (Optimized Front & Rear Comparison)

## 1. Running Procedure

Follow these steps to run **UC7**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc7.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc7.java
   ```

5. Run the program:

   ```bash
   java uc7
   ```

6. Enter a string when prompted.

7. The program will display whether the entered string is a **Palindrome** or **Not a Palindrome**,  
   while **ignoring spaces, special characters, and letter case**.

---

## 2. Flow of Program

**Start**  
→ Take string input from user  
→ Remove non-alphanumeric characters and convert to lowercase  
→ Insert characters into **Deque (Double Ended Queue)**  
→ Remove and compare first & last characters  
→ Repeat until deque size ≤ 1  
→ Display result (Palindrome / Not Palindrome)  
→ **End**

This unit represents an **optimized palindrome validation approach** using a **single data structure (Deque)**.

---

## 3. Objective

The objectives of **UC7** are:

* To perform **case-insensitive palindrome checking**.
* To **ignore spaces and special characters** in the input.
* To demonstrate the use of the **Deque data structure**.
* To understand **front and rear operations** in a double-ended queue.
* To implement a **more optimized solution** without using multiple data structures.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **Scanner class** for user input
* **Regular expressions (`replaceAll`)** for string preprocessing
* **String normalization (`toLowerCase`)**
* **Deque interface**
* **ArrayDeque implementation**
* **Insertion using `addLast()`**
* **Removal using `removeFirst()` and `removeLast()`**
* **While loop with size-based condition**
* **Boolean return logic**
* **Resource management with `scanner.close()`**

---

## 5. Working of UC7 (Use Case 7 – Deque-Based Optimized Validation)

### UC7 Description

This use case checks whether a string is a **palindrome** after:

* Removing **special characters and spaces**
* Converting all letters to **lowercase**

It uses a **Deque** to compare characters from both ends directly,  
eliminating the need for separate Queue and Stack structures.

### Steps Performed

1. Program execution begins in the `main()` method.
2. User input is taken using a **Scanner**.
3. The input string is **processed**:
   * Non-alphanumeric characters are removed.
   * All letters are converted to lowercase.
4. Each processed character is inserted into a **Deque** using `addLast()`.
5. The program repeatedly:
   * Removes a character from the **front** using `removeFirst()`.
   * Removes a character from the **rear** using `removeLast()`.
   * Compares both characters.
6. If any mismatch occurs:
   * The palindrome condition fails immediately.
7. If all comparisons match:
   * The string is confirmed as a palindrome.
8. Scanner resource is closed and program ends.

### Outcome

The user receives a **highly efficient palindrome validation**,  
demonstrating **string preprocessing + Deque-based data structure usage** in Java.

This approach is considered more optimized than UC6 because:

* It uses only **one data structure**
* It avoids redundant storage
* It directly compares front and rear elements

---

## Source Code (UC7)

```java
import java.util.*;

public class uc7 {

    public static boolean isPalindrome(String input) {

        String processed = input.replaceAll("[^a-zA-Z0-9]", "").toLowerCase();

        Deque<Character> deque = new ArrayDeque<>();

        for (char ch : processed.toCharArray()) {
            deque.addLast(ch);
        }

        while (deque.size() > 1) {
            if (deque.removeFirst() != deque.removeLast()) {
                return false;
            }
        }

        return true;
    }

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter a string: ");
        String input = scanner.nextLine();

        if (isPalindrome(input)) {
            System.out.println("The string is a palindrome.");
        } else {
            System.out.println("The string is not a palindrome.");
        }

        scanner.close();
    }
}
```