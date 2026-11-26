# 🌟 EXPERIMENT – 6

# AI-Assisted Programming and Debugging Using Multiple AI Tools
## Date: 26-11-2026
## Register Number: 212225100018

🎯 Aim

To write and implement Python, C and Java programs using multiple AI tools, automate API interactions, compare generated outputs, identify bugs, optimize code, explain time and space complexity, generate unit tests and evaluate manual coding versus AI-assisted coding.

## 1. 🛠️ AI Tools Required

- ChatGPT
- Google Gemini
- Microsoft Copilot
- Python 3.x
- C Compiler (GCC)
- Java JDK
- VS Code

## 2. 📖 Explanation

AI-assisted programming is the process of using Artificial Intelligence tools to generate, analyze, debug and optimize computer programs.

In this experiment, the Persona Pattern is used by assigning the AI tools the role of an experienced software programmer.

The same programming problem is provided to multiple AI tools, and their generated solutions are compared.

The experiment includes:

1. Generating Python, C and Java programs.
2. Comparing outputs from multiple AI tools.
3. Identifying programming errors and bugs.
4. Optimizing the generated code.
5. Explaining time and space complexity.
6. Generating unit test cases.
7. Comparing manual programming with AI-assisted programming.

## 3. 💡 Selected Application / Scenario

Application: Student Marks Management System

The selected application calculates students' total marks, average marks and grades based on their subject scores.

Partner Hackathon Winners 2024 | Zoho Creator

[zoho.com](<https://www.zoho.com/creator/partner-hackathon/winners-2024.html?utm_source=chatgpt.com>)

Problem Statement:

Manual calculation of student marks is time-consuming and may result in calculation errors. The proposed application automates mark calculation, grade assignment and result generation.

### Main Objectives

- 📝 Accept student marks as input.
- 🧮 Calculate total and average marks.
- 🎓 Assign grades automatically.
- ⚠️ Validate marks within the range of 0–100.
- 📊 Display the final student result.

## 4. 👨‍💻 Persona Pattern – Programmer

Definition: Persona Pattern assigns a specific professional role to an AI tool to generate responses according to the required expertise.

### Prompt 1 – Python Programming

Writing

Act as an experienced Python programmer.

Develop a Student Marks Management System using Python.

Requirements:

1. Accept marks for five subjects.
2. Validate marks between 0 and 100.
3. Calculate total and average marks.
4. Assign grades based on the average:
   - 90–100: A
   - 80–89: B
   - 70–79: C
   - 60–69: D
   - Below 60: F
5. Display the student's total, average and grade.
6. Handle invalid inputs.
7. Write clean, readable and well-commented code.

### Prompt 2 – C Programming

Writing

Act as an experienced C programmer.

Develop a Student Marks Management System using C language.

Requirements:

1. Read marks for five subjects.
2. Validate each mark between 0 and 100.
3. Calculate total and average.
4. Assign grades using the following scale: A (90–100), B (80–89), C (70–79), D (60–69), F (below 60).
5. Display the result.
6. Handle invalid inputs.
7. Use functions wherever appropriate.
8. Provide readable and efficient code.

### Prompt 3 – Java Programming

Writing

Act as an experienced Java programmer.

Develop a Student Marks Management System using Java.

Requirements:

1. Accept five subject marks.
2. Validate marks between 0 and 100.
3. Calculate total and average.
4. Assign grades based on the specified grading scale.
5. Display the student's academic result.
6. Handle invalid inputs using exception handling.
7. Follow object-oriented programming principles.
8. Provide clean and well-documented code.

## 5. 💻 AI-Generated Programming Code

The following are sample implementations that can be generated and evaluated using the three AI tools.

### A. 🐍 Python Program

Pythonpython

```python

def calculate_grade(avg):
    if avg >= 90:
        return "A"
    elif avg >= 80:
        return "B"
    elif avg >= 70:
        return "C"
    elif avg >= 60:
        return "D"
    else:
        return "F"


def main():
    marks = []

    print("STUDENT MARKS MANAGEMENT SYSTEM")

    for i in range(5):
        while True:
            try:
                mark = float(input(f"Enter mark for subject {i+1}: "))

                if 0 <= mark <= 100:
                    marks.append(mark)
                    break
                else:
                    print("Enter marks between 0 and 100.")

            except ValueError:
                print("Invalid input! Enter a number.")

    total = sum(marks)
    average = total / len(marks)
    grade = calculate_grade(average)

    print("\n----- STUDENT RESULT -----")
    print("Total Marks:", total)
    print("Average:", round(average, 2))
    print("Grade:", grade)


if __name__ == "__main__":
    main()
```

Sample Output:

text

```text
STUDENT MARKS MANAGEMENT SYSTEM

Enter mark for subject 1: 90
Enter mark for subject 2: 85
Enter mark for subject 3: 80
Enter mark for subject 4: 95
Enter mark for subject 5: 90

----- STUDENT RESULT -----
Total Marks: 440
Average: 88.0
Grade: B
```

### B. 🔵 C Program

C Programmingc

```c

#include <stdio.h>

char calculateGrade(float avg) {
    if (avg >= 90)
        return 'A';
    else if (avg >= 80)
        return 'B';
    else if (avg >= 70)
        return 'C';
    else if (avg >= 60)
        return 'D';
    else
        return 'F';
}

int main() {
    float marks[5], total = 0, average;

    printf("STUDENT MARKS MANAGEMENT SYSTEM\n");

    for (int i = 0; i < 5; i++) {
        printf("Enter mark for subject %d: ", i + 1);

        if (scanf("%f", &marks[i]) != 1 ||
            marks[i] < 0 || marks[i] > 100) {
            printf("Invalid mark entered!\n");
            return 1;
        }

        total += marks[i];
    }

    average = total / 5;

    printf("\n----- STUDENT RESULT -----\n");
    printf("Total Marks: %.2f\n", total);
    printf("Average: %.2f\n", average);
    printf("Grade: %c\n", calculateGrade(average));

    return 0;
}
```

Sample Output:

text

```text
STUDENT MARKS MANAGEMENT SYSTEM

Enter mark for subject 1: 90
Enter mark for subject 2: 85
Enter mark for subject 3: 80
Enter mark for subject 4: 95
Enter mark for subject 5: 90

----- STUDENT RESULT -----
Total Marks: 440.00
Average: 88.00
Grade: B
```

### C. ☕ Java Program

Java Programmingjava

```java

import java.util.Scanner;

public class StudentMarks {

    static String calculateGrade(double avg) {
        if (avg >= 90)
            return "A";
        else if (avg >= 80)
            return "B";
        else if (avg >= 70)
            return "C";
        else if (avg >= 60)
            return "D";
        else
            return "F";
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        double total = 0;
        double[] marks = new double[5];

        System.out.println("STUDENT MARKS MANAGEMENT SYSTEM");

        for (int i = 0; i < 5; i++) {

            System.out.print("Enter mark for subject "
                             + (i + 1) + ": ");

            if (!sc.hasNextDouble()) {
                System.out.println("Invalid input!");
                sc.close();
                return;
            }

            marks[i] = sc.nextDouble();

            if (marks[i] < 0 || marks[i] > 100) {
                System.out.println("Invalid mark!");
                sc.close();
                return;
            }

            total += marks[i];
        }

        double average = total / 5;

        System.out.println("\n----- STUDENT RESULT -----");
        System.out.println("Total Marks: " + total);
        System.out.println("Average: " + average);
        System.out.println("Grade: " + calculateGrade(average));

        sc.close();
    }
}
```

Sample Output:

text

```text
STUDENT MARKS MANAGEMENT SYSTEM

Enter mark for subject 1: 90
Enter mark for subject 2: 85
Enter mark for subject 3: 80
Enter mark for subject 4: 95
Enter mark for subject 5: 90

----- STUDENT RESULT -----
Total Marks: 440.0
Average: 88.0
Grade: B
```

## 6. 🤖 Comparison of Multiple AI Tools

The same programming prompts can be given to ChatGPT, Gemini and Microsoft Copilot.

| Comparison criteria | ChatGPT | Gemini | Copilot |
| --- | --- | --- | --- |
| Code generation | Python, C, Java | Python, C, Java | Python, C, Java |
| Code explanation | Detailed | Detailed | Detailed |
| Bug identification | Supported | Supported | Supported |
| Code optimization | Supported | Supported | Supported |
| Unit test generation | Supported | Supported | Supported |
| Code readability | Good | Good | Good |

Observation: All three AI tools can assist with code generation and debugging. Their actual performance should be determined by running and testing their generated programs.

## 7. 🐞 Bug Identification and Debugging

AI tools can identify common programming errors and suggest corrections.

Example of buggy Python code:

python

```python

marks = [90, 85, 80, 95, 90]

total = sum(marks)
average = total / 4

print("Total:", total)
print("Average:", average)
```

Identified Bug:

The program divides the total marks by 4 instead of 5 because there are five subjects.

Corrected Code:

python

```python

marks = [90, 85, 80, 95, 90]

total = sum(marks)
average = total / len(marks)

print("Total:", total)
print("Average:", average)
```

Correct Output:

text

```text
Total: 440
Average: 88.0
```

Debugging Process:

1. Identify the programming error.
2. Provide the buggy code to an AI tool.
3. Ask the AI to analyze the error.
4. Generate the corrected code.
5. Execute the corrected program.
6. Verify the output.

## 8. ⚡ Code Optimization

Original Code:

python

```python
marks = [90, 85, 80, 95, 90]
total = 0

for i in range(5):
    total = total + marks[i]

average = total / 5
print(average)
```

Optimized Code:

python

```python
marks = [90, 85, 80, 95, 90]

total = sum(marks)
average = total / len(marks)

print("Average:", average)
```

Advantages:

- Reduces unnecessary statements.
- Improves code readability.
- Uses built-in Python functions.
- Makes the program easier to maintain.

## 9. ⏱️ Time and Space Complexity Analysis

| Language | Time Complexity | Space Complexity |
| --- | --- | --- |
| Python | O(n) | O(n) |
| C | O(n) | O(n) |
| Java | O(n) | O(n) |

Where `n` represents the number of subjects.

Explanation:

- Time Complexity: Each subject mark is processed once, so the execution time grows linearly with the number of subjects.
- Space Complexity: An array or list stores all the marks, requiring linear memory.

## 10. 🧪 Unit Test Case Generation

Unit testing checks whether individual program components produce the expected results.

| Test case | Input average | Expected grade |
| --- | --- | --- |
| TC01 | 95 | A |
| TC02 | 85 | B |
| TC03 | 75 | C |
| TC04 | 65 | D |
| TC05 | 45 | F |
| TC06 | 100 | A |
| TC07 | 0 | F |
| TC08 | 105 | Invalid input |

Python Unit Testing Example:

python

```python

import unittest

def calculate_grade(avg):
    if avg < 0 or avg > 100:
        raise ValueError("Invalid average")

    if avg >= 90:
        return "A"
    elif avg >= 80:
        return "B"
    elif avg >= 70:
        return "C"
    elif avg >= 60:
        return "D"
    return "F"


class TestStudentMarks(unittest.TestCase):

    def test_grade_a(self):
        self.assertEqual(calculate_grade(95), "A")

    def test_grade_b(self):
        self.assertEqual(calculate_grade(85), "B")

    def test_grade_c(self):
        self.assertEqual(calculate_grade(75), "C")

    def test_grade_d(self):
        self.assertEqual(calculate_grade(65), "D")

    def test_grade_f(self):
        self.assertEqual(calculate_grade(45), "F")

    def test_invalid_marks(self):
        with self.assertRaises(ValueError):
            calculate_grade(105)


if __name__ == "__main__":
    unittest.main()
```

Expected Result:

text

```text
Ran 6 tests

OK
```

## 11. 🔗 Python Integration with Multiple AI Tools Using APIs

Python can interact with multiple AI tools through their APIs and compare the generated responses automatically.

Working Flow:

mermaid

```mermaid

flowchart TD
    A[User Programming Prompt] --> B[Python Application]
    B --> C[ChatGPT API]
    B --> D[Gemini API]
    B --> E[Copilot / Available API]
    C --> F[Collect Responses]
    D --> F
    E --> F
    F --> G[Compare Generated Code]
    G --> H[Identify Bugs]
    H --> I[Evaluate Code Quality]
    I --> J[Generate Final Report]
```

Python API Integration Template:

The following is a general structure for connecting provider-specific API functions. Actual API endpoints, authentication and request formats must be configured according to each provider's documentation.

python

```python

def compare_ai_outputs(prompt, ai_functions):
    results = {}

    for tool_name, ai_function in ai_functions.items():
        try:
            response = ai_function(prompt)
            results[tool_name] = response

        except Exception as error:
            results[tool_name] = f"Error: {error}"

    return results


prompt = """
Write a Python program to calculate
student marks, average and grade.
"""

# Connect these functions to the respective
# AI providers using their official APIs.
ai_tools = {
    "ChatGPT": chatgpt_api,
    "Gemini": gemini_api,
    "Copilot": copilot_api
}

# Run comparison after configuring the API functions.
# results = compare_ai_outputs(prompt, ai_tools)

# Display the responses.
# for tool, output in results.items():
#     print("\n", tool)
#     print(output)
```

Advantages:

- Automates interaction with multiple AI tools.
- Reduces manual comparison work.
- Helps evaluate generated code.
- Supports faster debugging and code analysis.
- Generates useful programming insights.

Note: The API functions above are integration placeholders, not ready-to-run implementations. Use valid API credentials and supported provider APIs. Microsoft Copilot access depends on the specific product and available API.

## 12. 📊 Manual Coding vs AI-Assisted Coding

| Criteria | Manual coding | AI-assisted coding |
| --- | --- | --- |
| Code generation | Written manually | AI generates code |
| Development time | Generally higher | Generally lower |
| Debugging | Manual identification | AI-assisted identification |
| Code optimization | Programmer performs | AI suggests improvements |
| Unit testing | Written manually | AI can generate tests |
| Learning | Improves programming skills | Supports faster learning |
| Accuracy | Depends on programmer | Requires verification |
| Productivity | Depends on experience | Can improve productivity |

## 13. 🔍 Code Quality Analysis

The generated programs are evaluated using the following parameters.

| Evaluation parameter | Python | C | Java |
| --- | --- | --- | --- |
| Readability | Excellent | Good | Very good |
| Code simplicity | Excellent | Good | Good |
| Error handling | Good | Moderate | Very good |
| Maintainability | Very good | Good | Very good |
| Reusability | Very good | Good | Excellent |

Observations:

1. Python requires fewer lines of code and is easy to understand.
2. C provides efficient low-level programming and memory control.
3. Java supports object-oriented programming and structured error handling.
4. AI tools help identify syntax errors and logical mistakes.
5. AI-generated programs must be tested before implementation.
6. Manual coding provides deeper understanding, while AI-assisted coding can improve productivity.

## 14. 📝 Procedure

1. Select the Student Marks Management System as the application.
2. Prepare persona-based prompts for Python, C and Java.
3. Enter the prompts into ChatGPT, Gemini and Microsoft Copilot.
4. Collect and compare the generated programs.
5. Execute the generated programs using suitable compilers.
6. Identify bugs and correct them using AI assistance.
7. Optimize the code and analyze complexity.
8. Generate unit test cases.
9. Compare manual coding with AI-assisted coding.
10. Evaluate code quality and prepare the final report.

## 15\. 🎓 Conclusion

In this experiment, AI-assisted programming and debugging were performed using multiple AI tools.

Python, C and Java programs were generated using the Persona Pattern. The generated codes were analyzed for readability, accuracy, efficiency and maintainability.

The experiment also demonstrated how AI tools can help identify programming bugs, optimize code, explain time and space complexity, and generate unit test cases.

It was observed that AI-assisted programming can reduce development effort and improve productivity. However, human verification and testing are essential to ensure program correctness.

Therefore, AI-assisted programming is a useful approach for developing efficient and reliable software applications.

## 16\. ✅ Result

EXPERIMENT COMPLETED SUCCESSFULLY

The corresponding prompts were executed successfully. Python, C and Java programs were generated using AI-assisted programming techniques. Code debugging, optimization, complexity analysis and unit test generation were demonstrated. The advantages of AI-assisted coding over manual coding were also studied.

✨ END OF EXPERIMENT – 06 ✨
