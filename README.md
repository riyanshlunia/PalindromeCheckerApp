# UC9 – Palindrome Check Using Recursion (Call Stack Technique)

## 1. Running Procedure

Follow these steps to run **UC9**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc9.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc9.java
   ```

5. Run the program:

   ```bash
   java uc9
   ```

6. Enter a string when prompted.

7. The program will display whether the entered string is a **Palindrome** or **Not a Palindrome** using recursion.

---

## 2. Flow of Program

**Start**  
→ Take string input from user  
→ Call recursive function with start and end indices  
→ Compare characters at start and end positions  
→ Move indices inward using recursive calls  
→ Base condition terminates recursion  
→ Display result (Palindrome / Not Palindrome)  
→ **End**

This unit represents palindrome validation using a **recursive approach** supported by the **call stack**.

---

## 3. Objective

The objectives of **UC9** are:

* To implement palindrome checking using **recursion**.
* To understand the concept of a **base condition**.
* To learn how recursive calls divide problems into smaller subproblems.
* To understand how the **call stack** manages recursive execution.
* To develop logical problem-solving using recursive techniques.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **Recursion**
* Recursive method calls
* Base condition handling
* String character comparison
* Call Stack behavior
* Method parameters and return values
* Conditional statements
* Boolean return logic

---

## 5. Working of UC9 (Use Case 9 – Recursive Validation)

### UC9 Description

This use case checks whether a string is a **palindrome** using recursion.  
The recursive function compares characters from the beginning and end of the string and continues inward until a base condition is reached.

### Steps Performed

1. Program execution begins in the `main()` method.
2. User input is taken using a **Scanner**.
3. A recursive method is called with:
   * Start index (0)
   * End index (length − 1)
4. The recursive function compares characters at both indices.
5. If characters match:
   * The function calls itself with updated indices.
6. Base condition occurs when:
   * Start index becomes greater than or equal to end index.
7. If any mismatch occurs:
   * The recursion stops and returns false.
8. If recursion completes successfully:
   * The string is confirmed as a palindrome.
9. Scanner resource is closed and program ends.

### Outcome

The user receives palindrome validation using a **recursive algorithm**, demonstrating how problems can be solved by repeatedly breaking them into smaller subproblems managed by the **call stack**.

This approach highlights:

* Logical problem decomposition
* Efficient recursive thinking
* Automatic memory handling through the call stack

---

## Source Code (UC9)

```java
import java.util.*;

public class uc9 {

    public static boolean isPalindrome(String str, int start, int end) {

        if (start >= end)
            return true;

        if (str.charAt(start) != str.charAt(end))
            return false;

        return isPalindrome(str, start + 1, end - 1);
    }

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter a string: ");
        String input = scanner.nextLine();

        if (isPalindrome(input, 0, input.length() - 1)) {
            System.out.println("The string is a palindrome.");
        } else {
            System.out.println("The string is not a palindrome.");
        }

        scanner.close();
    }
}
```