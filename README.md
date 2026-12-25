# python-assment-3
# Python Assignment 3 — Loops, Control Statements & Functions

This repository contains my solutions for **Python Assignment 3**, built as part of my **Data Analytics** learning journey. It covers fundamental Python concepts including `while` loops, control flow statements (`break`, `continue`, `else`), `for` loops with `range()`, and user-defined functions.

---

## 📋 Tasks Included

### 1. Number Guessing Game (`while` Loop & Control Statements)
- Generates a random secret number between `1` and `10` using `random.randint(1, 10)`.
- Gives the user **3 attempts** to guess the number.
- Uses:
  - `continue` to handle out-of-range guesses without deducting an attempt.
  - `break` to exit the loop immediately when the user guesses correctly.
  - `while...else` to display a *"Better luck next time!"* message if all attempts are used.

### 2. Multiplication Table Generator (`for` Loop & `range()`)
- Prompts the user to enter a number.
- Uses a `for` loop with `range(1, 11)` to calculate and print the multiplication table from `1` to `10` in the format `number x i = result`.

### 3. BMI Calculator (User-Defined Function)
- Defines a reusable function `calculate_bmi(weight, height)` using the formula:
  $$\text{BMI} = \frac{\text{weight (kg)}}{\text{height (m)}^2}$$
- Prompts the user for weight and height, calls the function, and displays the BMI formatted to 2 decimal places.

---

## 🛠️ Technologies Used
- **Python 3**
- **Google Colab** (for writing and testing the notebook)

---

## 🚀 How to Run
1. Download or open the `.ipynb` / `.py` file from this repository.
2. Open it in **Google Colab**, **Jupyter Notebook**, or any Python IDE (e.g., VS Code).
3. Run each cell/script and follow the on-screen input prompts.

---

## 📸 Sample Outputs

### Task 1: Number Guessing Game
```text
Guess the number (between 1 and 10): 2
Too low. Try again.
Guess the number (between 1 and 10): 15
Your guess is out of range. Please guess a number between 1 and 10.
Guess the number (between 1 and 10): 5
Too high. Try again.
Guess the number (between 1 and 10): 3
Congratulations! You guessed the correct number.
