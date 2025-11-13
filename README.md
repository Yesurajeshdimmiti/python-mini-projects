import pandas as pd
import matplotlib.pyplot as plt
import os

FILE_NAME = "expenses.csv"

if not os.path.exists(FILE_NAME):
    df = pd.DataFrame(columns=["Date", "Category", "Amount", "Description"])
    df.to_csv(FILE_NAME, index=False)

def add_expense(date, category, amount, description):
    new_data = pd.DataFrame([[date, category, amount, description]],
                            columns=["Date", "Category", "Amount", "Description"])
    new_data.to_csv(FILE_NAME, mode='a', header=False, index=False)
    print("✅ Expense added successfully!\n")

def view_expenses():
    df = pd.read_csv(FILE_NAME)
    if df.empty:
        print("No expenses recorded yet!\n")
    else:
        print("\n📜 Expense List:\n", df, "\n")

def view_summary():
    df = pd.read_csv(FILE_NAME)
    if df.empty:
        print("No expenses to summarize!\n")
    else:
        summary = df.groupby("Category")["Amount"].sum()
        print("\n💰 Expense Summary:\n", summary, "\n")

        summary.plot.pie(autopct="%1.1f%%", startangle=90)
        plt.title("Expenses by Category")
        plt.ylabel("")
        plt.show()

while True:
    print("========== Expense Tracker ==========")
    print("1. Add Expense")
    print("2. View All Expenses")
    print("3. View Summary")
    print("4. Exit")

    choice = input("Enter your choice (1-4): ")

    if choice == '1':
        date = input("Enter date (YYYY-MM-DD): ")
        category = input("Enter category (Food, Travel, Shopping, etc.): ")
        amount = float(input("Enter amount: "))
        description = input("Enter description: ")
        add_expense(date, category, amount, description)

    elif choice == '2':
        view_expenses()

    elif choice == '3':
        view_summary()

    elif choice == '4':
        print("👋 Exiting Expense Tracker. Goodbye!")
        break

    else:
        print("Invalid choice! Try again.\n")
