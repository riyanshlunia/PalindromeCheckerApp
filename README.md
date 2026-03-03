# UC12 – Strategy Pattern for Palindrome Algorithms (Dynamic Algorithm Selection)

## 1. Running Procedure

Follow these steps to run **UC12**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc12.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc12.java
   ```

5. Run the program:

   ```bash
   java uc12
   ```

6. Enter a string and select the palindrome strategy when prompted.

7. The program will dynamically choose a palindrome algorithm and display whether the entered string is a **Palindrome** or **Not a Palindrome**.

---

## 2. Flow of Program

**Start**  
→ Define `PalindromeStrategy` interface  
→ Implement multiple strategies (StackStrategy, DequeStrategy)  
→ Take user input  
→ Select strategy at runtime  
→ Inject chosen strategy into checker class  
→ Execute palindrome check using selected algorithm  
→ Display result (Palindrome / Not Palindrome)  
→ **End**

This unit represents palindrome validation using the **Strategy Design Pattern**.

---

## 3. Objective

The objectives of **UC12** are:

* To dynamically select palindrome algorithms at runtime.
* To understand the **Strategy Design Pattern**.
* To apply **interfaces and polymorphism** in Java.
* To separate algorithm implementation from execution logic.
* To design flexible and extensible software architecture.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **Interfaces**
* **Polymorphism**
* Strategy Design Pattern
* Runtime dependency injection
* Class abstraction
* Multiple algorithm implementations
* Stack and Deque data structures
* Object-oriented design principles

---

## 5. Working of UC12 (Use Case 12 – Strategy Pattern Based Validation)

### UC12 Description

This use case checks whether a string is a **palindrome** using different algorithms that can be selected dynamically at runtime.  
Each algorithm is implemented as a separate strategy class that follows a common interface.

### Steps Performed

1. A `PalindromeStrategy` interface defines a common method `checkPalindrome()`.
2. Multiple strategy classes implement this interface:
   * `StackStrategy`
   * `DequeStrategy`
3. User input is taken using a **Scanner**.
4. The user selects which strategy to use.
5. The selected strategy object is injected into a checker class.
6. The checker executes the palindrome validation using the chosen algorithm.
7. The result is returned and displayed.
8. Program execution ends.

### Outcome

The user receives palindrome validation through a flexible architecture that allows algorithms to be added or replaced without modifying existing code.

This approach provides:

* High extensibility
* Better maintainability
* Runtime algorithm flexibility
* Strong adherence to OOP design principles

---

## Source Code (UC12)

```java
import java.util.*;

// Strategy Interface
interface PalindromeStrategy {
    boolean checkPalindrome(String input);
}

// Stack Strategy
class StackStrategy implements PalindromeStrategy {

    public boolean checkPalindrome(String input) {

        Stack<Character> stack = new Stack<>();

        for (char c : input.toCharArray()) {
            stack.push(c);
        }

        for (char c : input.toCharArray()) {
            if (c != stack.pop())
                return false;
        }

        return true;
    }
}

// Deque Strategy
class DequeStrategy implements PalindromeStrategy {

    public boolean checkPalindrome(String input) {

        Deque<Character> deque = new ArrayDeque<>();

        for (char c : input.toCharArray()) {
            deque.addLast(c);
        }

        while (deque.size() > 1) {
            if (deque.removeFirst() != deque.removeLast())
                return false;
        }

        return true;
    }
}

// Context Class
class PalindromeChecker {

    private PalindromeStrategy strategy;

    public PalindromeChecker(PalindromeStrategy strategy) {
        this.strategy = strategy;
    }

    public boolean execute(String input) {
        return strategy.checkPalindrome(input);
    }
}

// Main Class
public class uc12 {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter a string: ");
        String input = scanner.nextLine();

        System.out.println("Choose Strategy:");
        System.out.println("1. Stack Strategy");
        System.out.println("2. Deque Strategy");

        int choice = scanner.nextInt();

        PalindromeStrategy strategy;

        if (choice == 1) {
            strategy = new StackStrategy();
        } else {
            strategy = new DequeStrategy();
        }

        PalindromeChecker checker = new PalindromeChecker(strategy);

        if (checker.execute(input)) {
            System.out.println("The string is a palindrome.");
        } else {
            System.out.println("The string is not a palindrome.");
        }

        scanner.close();
    }
}
```