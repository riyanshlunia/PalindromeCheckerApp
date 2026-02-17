Here is your **UC5 README in clean `.md` format**, ready to paste directly into a Markdown file:

````md
# UC5 – Palindrome Check Using Stack

## 1. Running Procedure

Follow these steps to run **UC5**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc5.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc5.java
````

5. Run the program:

   ```bash
   java uc5
   ```

6. Enter a string when prompted.

7. The program will display whether the entered string is a **Palindrome** or **Not a Palindrome** using a **Stack-based approach**.

---

## 2. Flow of Program

**Start**
→ Take string input from user
→ Push all characters into a **Stack**
→ Pop characters one by one in reverse order
→ Compare popped characters with original string
→ Display result (Palindrome / Not Palindrome)
→ **End**

This unit represents the **data-structure-based palindrome validation** of the application.

---

## 3. Objective

The objectives of **UC5** are:

* To implement palindrome checking using the **Stack data structure**.
* To understand **Last-In-First-Out (LIFO)** behavior.
* To compare **manual reversal vs. stack-based reversal**.
* To strengthen **data structure and algorithm concepts in Java**.
* To provide an alternative **efficient logical approach** for palindrome detection.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **Scanner class** for user input
* **Stack data structure (`java.util.Stack`)**
* **Push and Pop operations**
* **Character comparison logic**
* **Boolean flag control**
* **Conditional statements (`if-else`)**
* **Memory/resource handling with `scanner.close()`**

---

## 5. Working of UC5 (Use Case 5 – Stack-Based Palindrome Validation)

### UC5 Description

This use case checks whether a string is a **palindrome** using a **Stack**, which naturally reverses the order of characters due to its **LIFO** property.

### Steps Performed

1. Program execution begins from the `main()` method.
2. A **Scanner object** reads the user input string.
3. A **Stack of characters** is created.
4. The program:

   * Pushes each character of the string into the stack.
   * Pops characters one by one to obtain the **reverse order**.
5. Each popped character is compared with the corresponding character in the original string.
6. If any mismatch occurs:

   * The boolean flag `isPalindrome` becomes **false**.
   * The loop stops immediately.
7. Based on the flag value:

   * **True → Palindrome message displayed**.
   * **False → Not Palindrome message displayed**.
8. The scanner resource is closed and the program ends.

### Outcome

The user receives a **correct palindrome result** using a **data-structure-oriented approach**, demonstrating practical use of **Stacks in algorithm design**.

---

## Source Code (UC5)

```java
import java.util.Scanner;
import java.util.Stack;

public class uc5 {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter a string: ");
        String input = scanner.nextLine();

        // Create Stack
        Stack<Character> stack = new Stack<>();

        // Push characters into stack
        for (int i = 0; i < input.length(); i++) {
            stack.push(input.charAt(i));
        }

        boolean isPalindrome = true;

        // Pop characters and compare
        for (int i = 0; i < input.length(); i++) {

            char poppedChar = stack.pop();

            if (input.charAt(i) != poppedChar) {
                isPalindrome = false;
                break;
            }
        }

        // Print result
        if (isPalindrome) {
            System.out.println("The string \"" + input + "\" is a Palindrome ✅");
        } else {
            System.out.println("The string \"" + input + "\" is NOT a Palindrome ❌");
        }

        scanner.close();
    }
}


