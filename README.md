# UC11 – Object-Oriented Palindrome Service (Encapsulation-Based Design)

## 1. Running Procedure

Follow these steps to run **UC11**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc11.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc11.java
   ```

5. Run the program:

   ```bash
   java uc11
   ```

6. Enter a string when prompted.

7. The program will display whether the entered string is a **Palindrome** or **Not a Palindrome** using an object-oriented design.

---

## 2. Flow of Program

**Start**  
→ Create `PalindromeChecker` class  
→ Accept string input from user  
→ Call `checkPalindrome()` method  
→ Process string internally  
→ Compare characters using internal data structure  
→ Return result to main method  
→ Display result (Palindrome / Not Palindrome)  
→ **End**

This unit represents palindrome validation using an **Object-Oriented Programming (OOP)** approach.

---

## 3. Objective

The objectives of **UC11** are:

* To encapsulate palindrome logic inside a dedicated class.
* To apply the **Encapsulation** principle of OOP.
* To follow the **Single Responsibility Principle**.
* To separate business logic from program execution.
* To design reusable and maintainable code.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **Classes and Objects**
* **Encapsulation**
* Method abstraction
* Object interaction
* Stack/Array internal processing
* String handling
* Boolean return logic
* Clean code organization

---

## 5. Working of UC11 (Use Case 11 – Object-Oriented Palindrome Service)

### UC11 Description

This use case checks whether a string is a **palindrome** by encapsulating all validation logic inside a dedicated `PalindromeChecker` class.  
The main program interacts only through a public method, improving modularity and code reuse.

### Steps Performed

1. Program execution begins in the `main()` method.
2. User input is taken using a **Scanner**.
3. An object of `PalindromeChecker` class is created.
4. The `checkPalindrome()` method is called with the input string.
5. The method internally processes the string using an array or stack logic.
6. Characters are compared from both ends.
7. If any mismatch occurs:
   * The method returns false.
8. If all characters match:
   * The method returns true.
9. The result is displayed to the user and program ends.

### Outcome

The user receives palindrome validation implemented using **object-oriented design principles**, demonstrating clean architecture and reusable service-based logic.

This approach improves:

* Code modularity
* Maintainability
* Reusability
* Separation of concerns

---

## Source Code (UC11)

```java
import java.util.*;

class PalindromeChecker {

   public boolean checkPalindrome(String input) {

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
}

public class uc11 {

   public static void main(String[] args) {

      Scanner scanner = new Scanner(System.in);
      System.out.print("Enter a string: ");
      String input = scanner.nextLine();

      PalindromeChecker checker = new PalindromeChecker();

      if (checker.checkPalindrome(input)) {
         System.out.println("The string is a palindrome.");
      } else {
         System.out.println("The string is not a palindrome.");
      }

      scanner.close();
   }
}
```