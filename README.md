# 📘 Even or Odd Number Checker Using Python

## 📌 Project Overview

This is a beginner-friendly Python program that checks whether a given integer is **Even or Odd**.

The program uses a mathematical approach based on floor division (`//`) and multiplication instead of the commonly used modulus operator (`%`).

It demonstrates how mathematical operations and conditional statements can be used to solve basic programming problems.

## 🚀 Features

- Accepts an integer from the user.
- Checks whether the number is even or odd.
- Uses floor division (`//`) instead of the modulus operator (`%`).
- Displays the result using conditional statements.
- Simple and easy-to-understand logic.

## 🛠️ Technologies Used

- **Python 3**
- Integer Division (`//`)
- Conditional Statements (`if-else`)
- User Input Handling

## 💻 Source Code

```python
num = int(input("Enter the number: "))

if (num // 2) * 2 == num:
    print("Even Number")
else:
    print("Odd Number")
```

## 🧠 How It Works

### 1. Take Input from the User

```python
num = int(input("Enter the number: "))
```

- `input()` accepts a value from the user.
- `int()` converts the input into an integer.

### 2. Check Whether the Number Is Even or Odd

```python
if (num // 2) * 2 == num:
```

- `//` performs floor division.
- The result is multiplied by 2.
- The calculated value is compared with the original number.

**Logic:**
- If both values are equal, the number is Even.
- Otherwise, the number is Odd.

### 3. Display the Result

```python
if (num // 2) * 2 == num:
    print("Even Number")
else:
    print("Odd Number")
```

The `if-else` statement displays the appropriate result based on the condition.

## 🔄 Example Execution

**Example 1: Even Number**

```text
Enter the number: 6
Even Number
```

Calculation:

```text
(6 // 2) * 2
= 3 * 2
= 6
```

Since the result equals the original number, 6 is even.

**Example 2: Odd Number**

```text
Enter the number: 7
Odd Number
```

Calculation:

```text
(7 // 2) * 2
= 3 * 2
= 6
```

Since the result does not equal the original number, 7 is odd.

## 🔑 Key Concepts Demonstrated

- User input and type conversion
- Integer and floor division (`//`)
- Arithmetic operations
- Conditional statements (`if-else`)
- Comparison operators (`==`)
- Basic problem-solving logic

## ⏱️ Time and Space Complexity

- **Time Complexity:** O(1) – The program performs a fixed number of operations.
- **Space Complexity:** O(1) – It uses a constant amount of additional memory.

## 🔄 Alternative Approach Using Modulus

A more common and straightforward way to check even or odd numbers is by using the modulus operator (`%`).

```python
num = int(input("Enter the number: "))

if num % 2 == 0:
    print("Even Number")
else:
    print("Odd Number")
```

The modulus operator returns the remainder after division.

- Remainder `0` → Even Number
- Remainder `1` or `-1` → Odd Number

## 📚 Learning Outcomes

After completing this program, you will understand:

- How to identify even and odd numbers using mathematical logic.
- How floor division works in Python.
- How to use arithmetic and comparison operators.
- How to implement decision-making using `if-else`.
- How different approaches can solve the same programming problem.

## 👨‍💻 Author

**Pranay Jadhao**

Python Programming | Aspiring Data Analyst
