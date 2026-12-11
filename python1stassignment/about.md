# 🐍 Python Programming – Assignment 1

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Programming](https://img.shields.io/badge/Topic-Python%20Fundamentals-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

This repository contains my Python Programming Assignment, covering fundamental Python concepts and practical coding exercises.

The assignment consists of **15 questions and solutions** designed to develop a strong understanding of Python data structures, conditional statements, and user-defined functions.

Each question includes Python code and its corresponding output.

## 🎯 Learning Objectives

- Understand Python lists and tuples.
- Perform list operations and manipulation.
- Count and search elements in a list.
- Understand Python dictionaries.
- Access, update, add, and remove dictionary elements.
- Implement conditional statements using `if`, `else`, and `elif`.
- Create and execute user-defined functions.
- Solve basic programming problems using Python.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Programming Language |
| Jupyter Notebook | Code Execution |
| Python Data Structures | Lists, Tuples and Dictionaries |

---

# 📝 Assignment Questions & Solutions

## 1. Access the First and Last Elements of a List

```python
Employees = ["Jhon", "David", "Smith", "Ravi", "David", "Kiran"]

# Access first element
Employees[0]

# Access last element
Employees[5]
```

**Output:**
- First Element: `Jhon`
- Last Element: `Kiran`

## 2. Count the Occurrences of an Element in a List

```python
Employees = ["Jhon", "David", "Smith", "Ravi", "David", "Kiran"]

Employees.count("David")
```

**Output:**
```text
2
```

## 3. Find the Index Position of an Element

```python
Employees = ["Jhon", "David", "Smith", "Ravi", "David", "Kiran"]

Employees.index("Smith")
```

**Output:**
```text
2
```

## 4. Convert a List into a Tuple

```python
Employees = ["Jhon", "David", "Smith", "Ravi", "David", "Kiran"]

Employees = tuple(Employees)

print(Employees)
```

**Output:**
```text
('Jhon', 'David', 'Smith', 'Ravi', 'David', 'Kiran')
```

## 5. Convert a List and Append a New Element

```python
Employees = ["Jhon", "David", "Smith", "Ravi", "David", "Kiran"]

Employees = list(Employees)

Employees.append("Arun")

print(Employees)
```

**Output:**
```text
['Jhon', 'David', 'Smith', 'Ravi', 'David', 'Kiran', 'Arun']
```

## 6. Create a Dictionary and Display Dictionary Items

```python
employee = {
    "EmpID": 101,
    "Name": "Jhon",
    "Department": "IT",
    "Salary": 45000,
    "Location": "Hyderabad"
}

employee.items()
```

**Output:**
```text
dict_items([
    ('EmpID', 101),
    ('Name', 'Jhon'),
    ('Department', 'IT'),
    ('Salary', 45000),
    ('Location', 'Hyderabad')
])
```

## 7. Access a Specific Value from a Dictionary

```python
print(employee["Name"])
```

**Output:**
```text
Jhon
```

## 8. Add a New Key-Value Pair to a Dictionary

```python
employee["Experience"] = "5 Years"

print(employee)
```

**Output:**
```python
{
    'EmpID': 101,
    'Name': 'Jhon',
    'Department': 'IT',
    'Salary': 45000,
    'Location': 'Hyderabad',
    'Experience': '5 Years'
}
```

## 9. Update an Existing Dictionary Value

```python
employee.update({"Salary": 55000})

print(employee)
```

**Output:**
```python
{
    'EmpID': 101,
    'Name': 'Jhon',
    'Department': 'IT',
    'Salary': 55000,
    'Location': 'Hyderabad',
    'Experience': '5 Years'
}
```

## 10. Remove an Element from a Dictionary Using pop()

```python
employee.pop("Location", ["Hyderabad"])

print(employee)
```

**Output:**
```python
{
    'EmpID': 101,
    'Name': 'Jhon',
    'Department': 'IT',
    'Salary': 55000,
    'Experience': '5 Years'
}
```

## 11. Check Whether a Number is Positive

```python
number = int(input("Enter a number: "))

if number > 0:
    print("Positive")
```

**Sample Output:**
```text
Enter a number: 10
Positive
```

## 12. Check Whether a Number is Positive or Negative

```python
number = int(input("Enter a number: "))

if number > 0:
    print("Positive")
else:
    print("negative")
```

**Sample Output:**
```text
Enter a number: -5
negative
```

## 13. Check Whether a Number is Positive, Negative, or Zero

```python
number = int(input("Enter a number: "))

if number > 0:
    print("Positive")
elif number < 0:
    print("Negative")
else:
    print("Zero")
```

**Sample Outputs:**

| Input | Output |
|---|---|
| 10 | Positive |
| -5 | Negative |
| 0 | Zero |

## 14. Check Whether a Number is Even or Odd Using a Function

```python
def number_even_odd(num):
    if num % 2 == 0:
        print("Number is Even")
    else:
        print("Number is Odd")

number_even_odd(11)
number_even_odd(12)
```

**Output:**
```text
Number is Odd
Number is Even
```

## 15. Check Whether a Number is Positive or Negative Using a Function

```python
def number(num):
    if num > 0:
        print("Number is Positive")
    else:
        print("Number is Negative")

number(2)
number(-2)
```

**Output:**
```text
Number is Positive
Number is Negative
```

---

# 📚 Key Concepts Covered

| Python Concept | Functions / Methods |
|---|---|
| Lists | `list()`, `append()`, `count()`, `index()` |
| Tuples | `tuple()` |
| Dictionaries | `items()`, `update()`, `pop()` |
| Conditional Statements | `if`, `else`, `elif` |
| Functions | `def` |
| Arithmetic Operators | `%`, `>` , `<` |
| User Input | `input()`, `int()` |
| Output | `print()` |

## 💡 Key Learnings

Through this assignment, I gained practical experience in:

- Working with Python data structures.
- Understanding indexing and list manipulation.
- Converting data types between lists and tuples.
- Managing dictionary records.
- Implementing decision-making logic.
- Writing reusable functions.
- Applying programming fundamentals to practical problems.

## 🚀 Conclusion

This assignment helped strengthen my foundation in Python programming through hands-on exercises.

By completing these 15 questions, I gained practical knowledge of Python data structures, conditional statements, and functions.

These concepts provide a strong foundation for moving towards advanced Python programming, Data Analysis, and automation.

---

## 👨‍💻 Author

**Pratik Bhatt**

*Aspiring Data Analyst | Python | SQL | Data Analytics*

---

⭐ If you find this repository useful, feel free to explore the code and share your feedback.
