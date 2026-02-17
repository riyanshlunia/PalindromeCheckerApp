Here is your **clean, correctly formatted Markdown** that you can **directly paste into a `.md` file**:

````md
# UC2 – Palindrome Checking Logic

## 1. Running Procedure

Follow these steps to run **UC2**:

1. Ensure **Java JDK** is installed on your system.
2. Save the file as `uc2.java`.
3. Open the terminal/command prompt in the project folder.
4. Compile the program:

   ```bash
   javac uc2.java
````

5. Run the program:

   ```bash
   java uc2
   ```

6. Enter a string when prompted.

7. The program will display whether the entered string is a **Palindrome** or **Not a Palindrome**.

---

## 2. Flow of Program

**Start**
→ Take string input from user
→ Reverse the entered string using a loop
→ Compare original string with reversed string
→ Display result (Palindrome / Not Palindrome)
→ **End**

This unit represents the **core palindrome validation logic** of the application.

---

## 3. Objective

The objectives of **UC2** are:

* To accept **user input** from the console.
* To implement **string reversal logic using a loop**.
* To determine whether a string is a **palindrome**.
* To display a **clear result message** to the user.
* To demonstrate **basic algorithmic thinking in Java**.

---

## 4. Topics Covered

This use case includes the following Java concepts:

* **Scanner class** for user input
* **String manipulation**
* **For loop** for reversing characters
* **Conditional statements (`if-else`)**
* **String comparison using `.equals()`**
* **Memory handling with `scanner.close()`**

---

## 5. Working of UC2 (Use Case 2 – Palindrome Validation)

### UC2 Description

This use case performs the **main functionality** of the Palindrome Checker App by verifying whether the entered string reads the same **forward and backward**.

### Steps Performed

1. The program starts execution from the `main()` method.

2. A **Scanner object** is created to read user input.

3. The user enters a **string value**.

4. The program:

   * Iterates through the string **from last character to first**.
   * Builds a **reversed string**.

5. The original string is compared with the reversed string using:

   ```java
   word.equals(reversed)
   ```

6. Based on comparison:

   * If equal → Display **Palindrome message**.
   * If not equal → Display **Not Palindrome message**.

7. The scanner resource is **closed**, and the program ends.

### Outcome

The user receives an **accurate palindrome check result**, confirming the **core functionality** of the Palindrome Checker Application.

---

## Source Code (UC2)

```java
import java.util.Scanner;

public class uc2 {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter a string: ");
        String word = scanner.nextLine();

        String reversed = "";

        for (int i = word.length() - 1; i >= 0; i--) {
            reversed = reversed + word.charAt(i);
        }

        if (word.equals(reversed)) {
            System.out.println("The string \"" + word + "\" is a Palindrome.");
        } else {
            System.out.println("The string \"" + word + "\" is NOT a Palindrome.");
        }

        scanner.close();
    }
}
```
