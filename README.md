# UC10 – Case-Insensitive & Space-Ignored Palindrome Check (String Normalization Technique)

## 1. Running Procedure

Follow these steps to run **UC10**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc10.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc10.java
   ```

5. Run the program:

   ```bash
   java uc10
   ```

6. Enter a string when prompted.

7. The program will display whether the entered string is a **Palindrome** or **Not a Palindrome**, while ignoring spaces and letter case.

---

## 2. Flow of Program

**Start**  
→ Take string input from user  
→ Normalize string (remove spaces and convert to lowercase)  
→ Apply palindrome checking logic  
→ Compare characters from both ends  
→ Display result (Palindrome / Not Palindrome)  
→ **End**

This unit represents palindrome validation using **string preprocessing and normalization** techniques.

---

## 3. Objective

The objectives of **UC10** are:

* To perform **case-insensitive palindrome checking**.
* To ignore **spaces** while validating input.
* To understand **string preprocessing techniques**.
* To apply **regular expressions** for input normalization.
* To implement palindrome validation using basic string operations.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **Scanner class** for user input
* **String preprocessing**
* **Regular expressions (`replaceAll`)**
* **String normalization (`toLowerCase`)**
* Character comparison using indexing
* While loop traversal
* Boolean return logic
* Efficient string handling

---

## 5. Working of UC10 (Use Case 10 – Normalized String Validation)

### UC10 Description

This use case checks whether a string is a **palindrome** after removing spaces and converting all characters to lowercase.  
The normalized string is then checked using standard palindrome comparison logic.

### Steps Performed

1. Program execution begins in the `main()` method.
2. User input is taken using a **Scanner**.
3. The input string is normalized:
   * Spaces are removed using regular expressions.
   * All characters are converted to lowercase.
4. Two pointers are initialized:
   * One at the beginning of the string.
   * One at the end of the string.
5. Characters at both positions are compared.
6. If characters match:
   * Pointers move toward the center.
7. If any mismatch occurs:
   * The palindrome condition fails immediately.
8. If all comparisons match:
   * The string is confirmed as a palindrome.
9. Scanner resource is closed and program ends.

### Outcome

The user receives palindrome validation that ignores formatting differences such as spaces and letter casing, demonstrating practical **string preprocessing** and **input normalization** techniques.

This approach is efficient because:

* It simplifies comparison using normalized input.
* It runs in **O(n)** time complexity.
* It uses minimal additional memory.

---

## Source Code (UC10)

```java
import java.util.*;

public class uc10 {

   public static boolean isPalindrome(String input) {

      String processed = input.replaceAll("\\s+", "").toLowerCase();

      int start = 0;
      int end = processed.length() - 1;

      while (start < end) {
         if (processed.charAt(start) != processed.charAt(end)) {
            return false;
         }
         start++;
         end--;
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