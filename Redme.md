# Pattern Generator and Number Analyzer 

A console-based Python application that allows users to generate custom geometric patterns and perform statistical or analytical checks on a specific range of numbers.

##  Features

- **Menu-Driven Interface:** Easy to navigate options for different tasks.
- **Pattern Generator:** Creates geometric patterns based on user-defined row counts.
- **Number Analyzer:** 
  - Iterates through a user-defined range (`start` to `end`).
  - Identifies and labels each number as **Even** or **Odd**.
  - Calculates and displays the **grand total sum** of all numbers in that range.
- **Graceful Exit:** Clean program termination with a goodbye message.

##  How It Works (Sample Output)

```text
Welcome to the Pattern Generator and Number Analyzer!

Select an option:
1. Generate a pattern
2. Analyzer a Range of numbers
3. Exit

Enter your choice: 1
Enter the number of rows for pattern: 5

Pattern:
*
**
***
****
*****

Enter your choice: 2
Enter the start of the range: 10
Enter the end of the range: 15
Number 10 is Even
Number 11 is Odd
Number 12 is Even
Number 13 is Odd
Number 14 is Even
Number 15 is Odd
Sum of all numbers from 10 to 15 is: 75

Enter your choice: 3
Exiting the program. Goodbye!
```

## 🛠️ Requirements & Installation

1. Make sure you have **Python 3.x** installed on your system.
2. Clone or download this repository.
3. Open your terminal or VS Code inside the project directory.

## 💻 How to Run

Execute the following command in your terminal:

```bash
python logicbox.py
```

## 📜 Code Structure

- `logicbox.py`: Main Python file containing the menu loop, pattern generation logic, and range analysis algorithm.
