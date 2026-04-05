# 📊 Student Grade Tracker — Part 1 (Python Basics & Control Flow)

## Overview

This project explores **core Python concepts** through practical, hands-on tasks. It simulates real-world scenarios involving messy data, decision-making logic, and structured output generation — skills that form the backbone of data analytics and backend development.

---

## Learning Goals

- Cleaning and normalizing raw data
- Working with loops (`for`, `while`) effectively
- Applying conditional logic for validation and grading
- Manipulating strings for processing and formatting
- Building interactive command-line programs
- Writing clean, readable, well-structured output

---

## Project Structure

```
student-grade-tracker/
│
├── part1_task1.py   # Data parsing & cleaning
├── part1_task2.py   # Marks analysis & user input system
├── part1_task3.py   # Class performance summary
├── part1_task4.py   # String manipulation utility
└── README.md
```

---

## Task 1 — Data Parsing & Profile Cleaning

### The Problem

The raw student dataset came with several inconsistencies:
- Names had irregular spacing and mixed casing
- Roll numbers were stored as strings instead of integers
- Subject marks were packed into comma-separated strings

### How I Solved It

- Used `strip()` and `title()` to normalize names
- Cast roll numbers to `int` for proper handling
- Parsed marks with `split()` combined with list comprehension
- Validated names character-by-character using:

```python
all(word.isalpha() for word in name.split())
```

### Sample Output

```
================================
Student : Ayesha Sharma
Roll No : 101
Marks   : [88, 72, 95, 60, 78]
✓ Valid name
================================
```

---

## Task 2 — Marks Analysis & Input System

### The Problem

Two objectives here — analyzing existing marks per subject and building a smooth input flow for adding new ones.

### My Approach

**Grade Logic:**
Grades are assigned using simple conditional thresholds:
- A+ (≥ 90), A (80–89), B (70–79), C (60–69), F (< 60)

**Metrics Calculated:**
- Total using `sum()`
- Average using `round(..., 2)`
- Highest and lowest via `max()` / `min()` with index lookup

**Input System:**
- A `while` loop keeps the session running until the user exits
- A nested inner loop handles mark validation without restarting the entire subject entry — this was a deliberate UX improvement
- Catches both non-numeric inputs and out-of-range values (0–100)

**Tracking Additions:**
- New subjects are stored as a list of tuples and printed as a summary at the end

### Key Takeaway

Using nested loops to isolate validation made the input experience significantly smoother — the user never had to re-enter a subject name just because they mistyped a mark.

---

## Task 3 — Class Performance Summary

### The Problem

Generate a clean, structured report covering all students in the class.

### My Approach

- Iterated through the dataset using tuple unpacking: `for name, marks in class_data`
- Calculated each student's average and assigned Pass/Fail (threshold: ≥ 60)
- Aggregated class-level stats: pass/fail count, class topper, overall average

### Sample Output

```
Name              | Average | Status
----------------------------------------
Ayesha Sharma     |  78.60  | Pass
Rohit Verma       |  61.00  | Pass
Priya Nair        |  87.40  | Pass
Karan Mehta       |  49.00  | Fail
Sneha Pillai      |  75.60  | Pass
```

---

## Task 4 — String Manipulation Utility

### The Problem

Process and transform a raw essay string into a clean, readable format.

### Operations Performed

1. Stripped leading/trailing whitespace with `strip()`
2. Applied Title Case using `title()`
3. Counted occurrences of the word `"python"`
4. Replaced `"python"` with `"Python 🐍"`
5. Split the essay into sentences via `.split(". ")`
6. Printed numbered sentences with consistent formatting

### Enhancement

Made sure every sentence ends with a `.` and is displayed in Title Case for a more polished finish.

---

## How to Run

Run each `.py` file directly from the terminal. If using Jupyter Notebook, note that `input()` prompts appear at the top of the interface — it's easier to run these scripts as `.py` files.

---

## Challenges & How I Handled Them

| Challenge | Solution |
|---|---|
| `input()` behaving oddly in Jupyter | Switched to running as `.py` files |
| Invalid mark input restarting the whole loop | Added a nested validation loop |
| Inconsistent raw data formats | Applied string cleaning and type conversion |
| Misaligned output columns | Used f-string formatting for consistent spacing |

---

## Author

**Sankalp Kandare**

---

## Final Note

This project shows how foundational Python — loops, conditionals, and string methods — can handle real data problems. These aren't just academic exercises; they mirror what actually happens in data pipelines, analytics tools, and backend systems.
