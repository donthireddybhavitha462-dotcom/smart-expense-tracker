import csv
import os
from datetime import datetime

FILE_NAME = "expenses.csv"

def create_file():
    if not os.path.exists(FILE_NAME):
        with open(FILE_NAME, "w", newline="") as file:
            writer = csv.writer(file)
            writer.writerow(["Date", "Category", "Amount", "Description"])

def add_expense():
    date = input("Enter Date (YYYY-MM-DD): ")
    category = input("Category: ")
    amount = float(input("Amount: "))
    description = input("Description: ")

    with open(FILE_NAME, "a", newline="") as file:
        writer = csv.writer(file)
        writer.writerow([date, category, amount, description])

    print("Expense added successfully!")

def view_expenses():
    with open(FILE_NAME, "r") as file:
        reader = csv.reader(file)
        for row in reader:
            print("{:<15} {:<15} {:<10} {}".format(*row))

def total_expenses():
    total = 0

    with open(FILE_NAME, "r") as file:
        reader = csv.DictReader(file)
        for row in reader:
            total += float(row["Amount"])

    print(f"\nTotal Expenses: ₹{total:.2f}")

def monthly_report():
    month = input("Enter Month (YYYY-MM): ")
    total = 0

    with open(FILE_NAME, "r") as file:
        reader = csv.DictReader(file)
        print("\nExpenses for", month)
        print("-" * 40)

        for row in reader:
            if row["Date"].startswith(month):
                print(row["Date"], row["Category"], row["Amount"], row["Description"])
                total += float(row["Amount"])

    print("-" * 40)
    print(f"Monthly Total: ₹{total:.2f}")

def menu():
    create_file()

    while True:
        print("\n========== SMART EXPENSE TRACKER ==========")
        print("1. Add Expense")
        print("2. View Expenses")
        print("3. Total Expenses")
        print("4. Monthly Report")
        print("5. Exit")

        choice = input("Enter Choice: ")

        if choice == "1":
            add_expense()
        elif choice == "2":
            view_expenses()
        elif choice == "3":
            total_expenses()
        elif choice == "4":
            monthly_report()
        elif choice == "5":
            print("Thank you for using Smart Expense Tracker!")
            break
        else:
            print("Invalid choice!")

if __name__ == "__main__":
    menu()
