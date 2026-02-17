````md
# UC6 – Palindrome Check Using Queue and Stack (Ignoring Case & Special Characters)

## 1. Running Procedure

Follow these steps to run **UC6**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc6.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc6.java
````

5. Run the program:

   ```bash
   java uc6
   ```

6. Enter a string when prompted.

7. The program will display whether the entered string is a **Palindrome** or **Not a Palindrome**,
   while **ignoring spaces, special characters, and letter case**.

---

## 2. Flow of Program

**Start**
→ Take string input from user
→ Remove non-alphanumeric characters and convert to lowercase
→ Insert characters into both **Queue (FIFO)** and **Stack (LIFO)**
→ Compare characters removed from queue with characters popped from stack
→ Display result (Palindrome / Not Palindrome)
→ **End**

This unit represents an **enhanced palindrome validation approach** using **multiple data structures**.

---

## 3. Objective

The objectives of **UC6** are:

* To perform **case-insensitive palindrome checking**.
* To **ignore spaces and special characters** in the input.
* To demonstrate the combined use of **Queue and Stack data structures**.
* To strengthen understanding of **FIFO vs LIFO behavior**.
* To implement a **more realistic and user-friendly palindrome checker**.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **Scanner class** for user input
* **Regular expressions (`replaceAll`)** for string preprocessing
* **String normalization (`toLowerCase`)**
* **Queue interface with `LinkedList` implementation**
* **Stack data structure (`java.util.Stack`)**
* **Character iteration using enhanced `for` loop**
* **While loop and conditional comparison**
* **Boolean flag control logic**
* **Resource management with `scanner.close()`**

---

## 5. Working of UC6 (Use Case 6 – Advanced Palindrome Validation)

### UC6 Description

This use case checks whether a string is a **palindrome** after:

* Removing **special characters and spaces**
* Converting all letters to **lowercase**

It then compares characters using both **Queue** and **Stack** to validate palindrome behavior.

### Steps Performed

1. Program execution begins in the `main()` method.
2. User input is taken using a **Scanner**.
3. The input string is **processed**:

   * Non-alphanumeric characters are removed.
   * All letters are converted to lowercase.
4. Each processed character is inserted into:

   * A **Queue** (front-to-rear order).
   * A **Stack** (reverse order due to LIFO).
5. The program repeatedly:

   * Removes a character from the **Queue**.
   * Pops a character from the **Stack**.
   * Compares both characters.
6. If any mismatch occurs:

   * The palindrome flag becomes **false** and loop stops.
7. Final result is displayed:

   * **True → “The string is a palindrome.”**
   * **False → “The string is not a palindrome.”**
8. Scanner resource is closed and program ends.

### Outcome

The user receives a **robust and realistic palindrome validation**,
demonstrating **string preprocessing + Queue & Stack data-structure usage** in Java.

---

## Source Code (UC6)

```java
import java.util.*;

public class uc6 {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter a string: ");
        String input = scanner.nextLine();

        String processed = input.replaceAll("[^a-zA-Z0-9]", "").toLowerCase();

        Queue<Character> queue = new LinkedList<>();
        Stack<Character> stack = new Stack<>();

        for (char ch : processed.toCharArray()) {
            queue.add(ch);
            stack.push(ch);
        }

        boolean isPalindrome = true;

        while (!queue.isEmpty()) {
            if (!queue.remove().equals(stack.pop())) {
                isPalindrome = false;
                break;
            }
        }

        if (isPalindrome) {
            System.out.println("The string is a palindrome.");
        } else {
            System.out.println("The string is not a palindrome.");
        }

        scanner.close();
    }
}
```
