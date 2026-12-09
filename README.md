# Expense-tracker
# Expense Tracker

A simple command-line expense tracker built in Python.

## Features
- Add expenses (category and amount)
- View all expenses
- Show total spent
- Saves data to a CSV file
- Handles invalid input without crashing

## What I learned
Functions, file handling with the csv module, loops, and try/except.

## How to run
Open the notebook in Google Colab and run the cell.


## How I built it
I built this project step by step, adding one feature at a time:

1. Took user input (category and amount) with input()
2. Saved each expense to expenses.csv using the csv module (append mode)
3. Read the file back and displayed all expenses
4. Calculated the total spent using float() and a running counter
5. Combined everything into functions (add, view, total) with a menu loop
6. Added error handling with try/except for invalid input and a missing file
7. Published the notebook to GitHub with this README [Published it. I saved the Colab notebook to a GitHub repository, wrote a README, added a description and topics, and pinned it to my profile.]

## Future improvements
- Show total spending per category
- Add a delete option
- Visualize spending with Pandas and Matplotlib
