# Personal Expense Tracker — Python Project

## Project Description

Create a command-line **Personal Expense Tracker** using Python. The program should allow users to record, view, edit, delete, and analyze their personal expenses.

The main goal of this project is to practice Python programming concepts, file handling, exception handling, JSON, object-oriented programming, and basic project organization.

## Requirements

### 1. Add an Expense

The user should be able to add a new expense with:

* Amount
* Category
* Description
* Date

Example:

```text
Amount: 25.50
Category: Food
Description: Pizza
Date: 2026-08-17
```

Each expense should have a unique ID.

### 2. View Expenses

The program should display all saved expenses.

The user should also be able to filter expenses by:

* Category
* Date

### 3. Edit an Expense

The user should be able to select an expense using its ID and modify its information.

### 4. Delete an Expense

The user should be able to delete an expense by entering its ID.

### 5. Statistics

The program should calculate and display:

* Total expenses
* Total spending for each category
* Average expense
* Highest expense
* Lowest expense

### 6. Data Storage

Expenses must be saved permanently in a JSON file.

The program should:

* Load existing expenses when it starts.
* Save changes whenever expenses are added, edited, or deleted.

### 7. Input Validation

The program should handle invalid user input.

For example:

* The amount cannot be negative.
* The amount must be a valid number.
* The date must have a valid format.
* The selected expense ID must exist.
* Invalid menu choices should not crash the program.

Use `try/except` where appropriate.

### 8. Main Menu

The program should provide a menu similar to:

```text
===== Personal Expense Tracker =====

1. Add Expense
2. View Expenses
3. Edit Expense
4. Delete Expense
5. View Statistics
6. Exit

Choose an option:
```

The program should continue running until the user chooses **Exit**.

## Python Concepts to Practice

The project should make use of:

* Variables and data types
* Conditional statements
* Loops
* Functions
* Lists and dictionaries
* String methods
* Exception handling
* File handling
* JSON
* `datetime`
* Classes and objects
* Modules
* Basic project structure

## Git and GitHub

Create a Git repository for the project and use Git throughout the development process.

Make separate commits for major features, for example:

```text
Initial project setup
Add expense functionality
Add expense listing
Add edit functionality
Add delete functionality
Add JSON storage
Add statistics
Add input validation
Improve project structure
Update README
```

The final project should be uploaded to GitHub with a clear `README.md` explaining:

* What the project does
* How to run it
* Available features
* Example usage
* Python concepts used
