
import csv
import os
from datetime import date

filename = "expenses.csv"

def add_expense():
    category = input("Enter expense category: ")
    amount = float(input("Enter amount: "))
    description = input("Enter description: ")

    file_exists = os.path.exists(filename)

    with open(filename, "a", newline="") as file:
        writer = csv.writer(file)

        if not file_exists or os.path.getsize(filename) == 0:
            writer.writerow(["Date", "Category", "Amount", "Description"])

        writer.writerow([date.today(), category, amount, description])

    print("Expense added successfully!")

def view_expenses():
    try:
        with open(filename, "r") as file:
            reader = csv.reader(file)

            for row in reader:
                print(row)

    except FileNotFoundError:
        print("No expenses found!")

def total_expenses():
    total = 0

    try:
        with open(filename, "r") as file:
            reader = csv.DictReader(file)

            for row in reader:
                total += float(row["Amount"])

        print("Total Expenses: Rs.", total)

    except FileNotFoundError:
        print("No expenses found!")

while True:
    print("\n--- Personal Expense Tracker ---")
    print("1. Add Expense")
    print("2. View Expenses")
    print("3. Total Expenses")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_expense()
    elif choice == "2":
        view_expenses()
    elif choice == "3":
        total_expenses()
    elif choice == "4":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
# personal-Expense-Tracker-with-Csv