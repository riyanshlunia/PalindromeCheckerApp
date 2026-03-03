# UC13 – Performance Comparison of Palindrome Algorithms (Execution Time Analysis)

## 1. Running Procedure

Follow these steps to run **UC13**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc13.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc13.java
   ```

5. Run the program:

   ```bash
   java uc13
   ```

6. Enter a string when prompted.

7. The program will execute multiple palindrome algorithms, measure execution time, and display performance results.

---

## 2. Flow of Program

**Start**  
→ Take string input from user  
→ Execute multiple palindrome algorithms  
→ Measure execution time using `System.nanoTime()`  
→ Store execution durations  
→ Display comparison results  
→ **End**

This unit represents performance evaluation and comparison of different palindrome checking approaches.

---

## 3. Objective

The objectives of **UC13** are:

* To compare performance of different palindrome algorithms.
* To measure execution time using **System.nanoTime()**.
* To understand algorithm efficiency.
* To analyze runtime differences between approaches.
* To introduce basic performance benchmarking in Java.

---

## 4. Topics Covered

This use case demonstrates the following Java concepts:

* **System.nanoTime()**
* Execution time measurement
* Algorithm benchmarking
* Method comparison
* String processing
* Loop-based validation
* Performance analysis techniques
* Console output formatting

---

## 5. Working of UC13 (Use Case 13 – Performance Analysis)

### UC13 Description

This use case evaluates and compares the execution performance of different palindrome checking algorithms by measuring their runtime durations.

### Steps Performed

1. Program execution begins in the `main()` method.
2. User input is taken using a **Scanner**.
3. Multiple palindrome algorithms are executed sequentially:
   * Iterative comparison method
   * Stack-based method
4. Before execution, start time is recorded using `System.nanoTime()`.
5. After execution, end time is recorded.
6. Execution duration is calculated as:

   ```
   executionTime = endTime - startTime
   ```

7. The runtime of each algorithm is displayed.
8. Results are compared and printed to the console.
9. Program execution ends.

### Outcome

The user receives a comparison of palindrome algorithms based on execution time, demonstrating practical performance evaluation and algorithm analysis.

This approach helps understand:

* Runtime efficiency
* Algorithm trade-offs
* Practical benchmarking techniques

---

## Source Code (UC13)

```java
import java.util.*;

public class uc13 {

   // Iterative Approach
   public static boolean iterativePalindrome(String input) {
      int start = 0;
      int end = input.length() - 1;

      while (start < end) {
         if (input.charAt(start) != input.charAt(end))
            return false;
         start++;
         end--;
      }
      return true;
   }

   // Stack Approach
   public static boolean stackPalindrome(String input) {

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

   public static void main(String[] args) {

      Scanner scanner = new Scanner(System.in);
      System.out.print("Enter a string: ");
      String input = scanner.nextLine();

      // Iterative Timing
      long start1 = System.nanoTime();
      boolean result1 = iterativePalindrome(input);
      long end1 = System.nanoTime();

      // Stack Timing
      long start2 = System.nanoTime();
      boolean result2 = stackPalindrome(input);
      long end2 = System.nanoTime();

      System.out.println("\nResults:");
      System.out.println("Iterative Method: " + result1 +
              " | Time: " + (end1 - start1) + " ns");

      System.out.println("Stack Method: " + result2 +
              " | Time: " + (end2 - start2) + " ns");

      scanner.close();
   }
}
```