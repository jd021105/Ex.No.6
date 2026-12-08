1# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 29-11-2026
# Register no. 212223060038
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

# Experiment: Multiple AI Tools for Code Generation and Analysis

## Aim

To develop and execute Python programs using multiple AI tools by integrating AI-generated code, comparing their outputs, identifying errors, optimizing performance, and generating useful insights through code analysis.

## AI Tools Required

- ChatGPT
- Google Gemini
- Microsoft Copilot
- Python IDE (VS Code / PyCharm)

## Explanation

This experiment explores the use of multiple AI tools for generating and analyzing programming solutions.

A specific programming problem is selected from an application of interest. The same problem is provided to different AI tools using a programmer persona prompt.

The generated programs are compared based on code quality, correctness, readability, efficiency, and performance.

The experiment also involves identifying bugs, improving the generated code, explaining its time and space complexity, and creating unit test cases.

Finally, manual coding and AI-assisted coding approaches are compared to understand the advantages and limitations of AI in software development.

## Selected Application

Student Marks Management System

## Problem Statement

Develop a Student Marks Management System that accepts student details and subject marks, calculates the total and average marks, determines the grade, and displays the student's academic performance.

The program should validate the input values, handle invalid marks, and produce accurate results.

---

## Step 1 – Selecting the Programming Problem

The selected problem is to create a simple Student Marks Management System.

The program should perform the following operations:

1. Accept the student's name.
2. Read marks for multiple subjects.
3. Calculate the total marks.
4. Calculate the average marks.
5. Assign a grade based on the average.
6. Display the final result.
7. Handle invalid inputs appropriately.

## Step 2 – Preparing the Persona-Based Prompt

Persona prompting is a technique in which the AI is assigned a specific professional role to generate more relevant responses.

### Prompt

"Act as an experienced Python programmer. Develop a Student Marks Management System using Python.

The program should accept a student's name and marks in five subjects, calculate the total and average, assign a grade based on the average, and display the result.

Include input validation, proper error handling, readable code, and comments. Explain the program in simple terms."

## Step 3 – Generating Code Using Multiple AI Tools

The same prompt is provided to different AI tools to generate programming solutions.

### Tool 1 – ChatGPT

**Generated Python Code:**

```python
def calculate_grade(average):
    if average >= 90:
        return "A"
    elif average >= 75:
        return "B"
    elif average >= 60:
        return "C"
    elif average >= 50:
        return "D"
    else:
        return "F"


def main():
    name = input("Enter student name: ")

    marks = []

    for i in range(5):
        mark = float(input(f"Enter mark for subject {i+1}: "))

        if mark < 0 or mark > 100:
            print("Invalid marks! Enter between 0 and 100.")
            return

        marks.append(mark)

    total = sum(marks)
    average = total / len(marks)
    grade = calculate_grade(average)

    print("\n--- Student Result ---")
    print("Name:", name)
    print("Total:", total)
    print("Average:", average)
    print("Grade:", grade)


if __name__ == "__main__":
    main()
```

**Observation:**

ChatGPT generated a structured program using functions, loops, and conditional statements. It also included basic input validation.

### Tool 2 – Google Gemini

**Generated Python Code:**

```python
student_name = input("Enter student name: ")

marks = []

for i in range(5):
    mark = float(input("Enter subject mark: "))

    if 0 <= mark <= 100:
        marks.append(mark)
    else:
        print("Invalid mark entered.")
        exit()

total = sum(marks)
average = total / 5

if average >= 90:
    grade = "A"
elif average >= 75:
    grade = "B"
elif average >= 60:
    grade = "C"
elif average >= 50:
    grade = "D"
else:
    grade = "F"

print("\nStudent Result")
print("Name:", student_name)
print("Total Marks:", total)
print("Average:", average)
print("Grade:", grade)
```

**Observation:**

Gemini generated a straightforward solution using loops and conditional statements. The code is easy to understand but has less modular structure than the first solution.

### Tool 3 – Microsoft Copilot

**Generated Python Code:**

```python
def get_marks():
    marks = []

    for i in range(5):
        while True:
            try:
                mark = float(input(f"Enter mark {i+1}: "))

                if 0 <= mark <= 100:
                    marks.append(mark)
                    break
                else:
                    print("Marks must be between 0 and 100.")

            except ValueError:
                print("Please enter a valid number.")

    return marks


def display_result(name, marks):
    total = sum(marks)
    average = total / len(marks)

    if average >= 90:
        grade = "A"
    elif average >= 75:
        grade = "B"
    elif average >= 60:
        grade = "C"
    elif average >= 50:
        grade = "D"
    else:
        grade = "F"

    print("\nStudent Name:", name)
    print("Total Marks:", total)
    print("Average:", average)
    print("Grade:", grade)


name = input("Enter student name: ")
marks = get_marks()
display_result(name, marks)
```

**Observation:**

Copilot generated a program with functions and exception handling. It allows users to correct invalid inputs instead of immediately terminating the program.

---

## Step 4 – Comparison of AI-Generated Code

| Evaluation Criteria | ChatGPT | Gemini | Copilot |
|---|---|---|---|
| Code readability | Very Good | Good | Very Good |
| Code structure | Very Good | Good | Very Good |
| Input validation | Basic | Basic | Strong |
| Error handling | Basic | Limited | Good |
| Code reusability | Good | Moderate | Good |
| Overall quality | Very Good | Good | Very Good |

## Step 5 – Bug Identification and Code Optimization

The generated programs were reviewed to identify possible errors and improvements.

### Identified Issues

1. Some versions terminate when invalid marks are entered.
2. Non-numeric input may cause a runtime error.
3. Some programs use fixed values without reusable functions.
4. Input validation can be improved.
5. Repeated code can be reduced by using separate functions.

### Optimized Python Code

```python
def calculate_grade(average):
    if average >= 90:
        return "A"
    elif average >= 75:
        return "B"
    elif average >= 60:
        return "C"
    elif average >= 50:
        return "D"
    else:
        return "F"


def get_marks():
    marks = []

    for i in range(5):
        while True:
            try:
                mark = float(input(f"Enter marks for subject {i+1}: "))

                if 0 <= mark <= 100:
                    marks.append(mark)
                    break
                else:
                    print("Enter marks between 0 and 100.")

            except ValueError:
                print("Invalid input! Enter numeric values only.")

    return marks


def main():
    name = input("Enter student name: ")

    marks = get_marks()

    total = sum(marks)
    average = total / len(marks)
    grade = calculate_grade(average)

    print("\n--- Student Performance Report ---")
    print("Student Name:", name)
    print("Total Marks:", total)
    print("Average Marks:", round(average, 2))
    print("Grade:", grade)


if __name__ == "__main__":
    main()
```

**Optimization Benefits:**

- Functions improve code organization.
- Exception handling prevents unexpected termination.
- Input validation avoids incorrect marks.
- Reusable functions make maintenance easier.
- The program becomes easier to test and modify.

## Step 6 – Time and Space Complexity Analysis

Let n represent the number of subjects.

| Operation | Time Complexity |
|---|---|
| Reading marks | O(n) |
| Calculating total | O(n) |
| Calculating average | O(1) |
| Assigning grade | O(1) |
| Displaying results | O(1) |

**Overall Time Complexity:** O(n)

**Space Complexity:** O(n), because the program stores the marks in a list.

For five subjects, the program uses a fixed amount of storage, but its general complexity is O(n).

## Step 7 – Unit Testing

Unit testing is used to verify whether individual program functions produce the expected results.

### Test Cases

| Test Case | Input | Expected Output |
|---|---|---|
| 1 | 95, 92, 90, 94, 96 | Grade A |
| 2 | 80, 78, 75, 77, 80 | Grade B |
| 3 | 65, 62, 60, 63, 65 | Grade C |
| 4 | 55, 52, 50, 53, 55 | Grade D |
| 5 | 30, 35, 40, 25, 20 | Grade F |
| 6 | 110 | Invalid marks |
| 7 | Alphabetic input | Invalid input |

### Unit Test Code

```python
import unittest

def calculate_grade(average):
    if average >= 90:
        return "A"
    elif average >= 75:
        return "B"
    elif average >= 60:
        return "C"
    elif average >= 50:
        return "D"
    else:
        return "F"


class TestStudentMarks(unittest.TestCase):

    def test_grade_a(self):
        self.assertEqual(calculate_grade(95), "A")

    def test_grade_b(self):
        self.assertEqual(calculate_grade(80), "B")

    def test_grade_c(self):
        self.assertEqual(calculate_grade(65), "C")

    def test_grade_d(self):
        self.assertEqual(calculate_grade(55), "D")

    def test_grade_f(self):
        self.assertEqual(calculate_grade(35), "F")


if __name__ == "__main__":
    unittest.main()
```

**Observation:**

The unit tests verify the grade calculation for different average marks. All five test cases should pass when the program is executed.

## Step 8 – Manual Coding vs AI-Assisted Coding

| Comparison Factor | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code development | Written manually | Generated with AI support |
| Development time | Generally higher | Generally lower |
| Error identification | Requires manual checking | AI can suggest possible errors |
| Code optimization | Depends on programmer knowledge | AI can recommend improvements |
| Learning process | Improves independent problem-solving | Provides examples and explanations |
| Code accuracy | Depends on programmer | Requires verification |
| Productivity | Depends on experience | Can improve development speed |

### Discussion

Manual coding helps programmers develop independent programming skills and understand the logic behind a solution.

AI-assisted coding can reduce development time and provide alternative implementations. It can also help identify bugs, suggest improvements, and generate test cases.

However, AI-generated programs may contain logical errors or incomplete conditions. Therefore, programmers must understand, test, and verify the generated code before using it.

## Step 9 – Code Quality Analysis

The optimized program was evaluated based on the following factors:

| Quality Parameter | Analysis |
|---|---|
| Readability | Clear variable names and functions |
| Correctness | Calculates total, average, and grades |
| Reliability | Handles invalid numeric inputs |
| Reusability | Uses separate reusable functions |
| Maintainability | Easy to modify and update |
| Efficiency | Linear time complexity |
| Testability | Supports independent unit testing |

## Result

The experiment was successfully completed by generating Python programs using ChatGPT, Google Gemini, and Microsoft Copilot.

The generated programs were compared, reviewed for possible errors, optimized, and tested using unit test cases. The analysis demonstrated how multiple AI tools can assist programmers in code development, debugging, optimization, and software testing.

## Conclusion

Thus, the experiment demonstrated the effectiveness of using multiple AI tools for programming and code analysis. AI-assisted coding helps reduce development effort, identify potential bugs, improve code quality, and generate test cases.

The comparison between manual and AI-assisted coding showed that AI tools can improve programming productivity when used correctly. However, manual verification and testing remain essential to ensure the correctness and reliability of the final program.
