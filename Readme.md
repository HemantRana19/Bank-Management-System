# Java Banking System Application
# Overview

This is a simple Bank Management System implemented in Java. It allows users to perform basic banking operations such as creating accounts, depositing money, withdrawing money, displaying account details, and searching for accounts. The application uses object-oriented programming concepts, including inheritance, abstraction, and method overriding.

# Features

Open Account – Users can create a new bank account by entering their account number, name, and initial balance.

Display Account Details – Displays account number, name, and current balance for all accounts.

Deposit Money – Allows users to deposit money into their account. The system records the transaction date and time.

Withdraw Money – Allows users to withdraw money from their account, with a check to ensure sufficient balance. Transaction date and time are recorded.

Search Account – Users can search for an account by entering the account number.

Interactive Menu – A simple menu-driven interface that allows users to perform the above operations.

# Technologies Used

Java (Core)

Scanner for input handling

SimpleDateFormat for formatting transaction date and time

Object-Oriented Programming Concepts:

Abstraction (abstract class data)

Inheritance (Bank extends data)

Method Overriding (openAccount method)

# Class Structure
1. data (Abstract Class)

Abstract base class for bank accounts.

Contains an abstract method openAccount() which is overridden in the Bank class.

2. Bank (Subclass of data)

Attributes:

accno – Account number

name – Account holder name

balance – Current account balance

sdf – SimpleDateFormat for transaction timestamps

date – Current date object

Methods:

openAccount() – Opens a new account.

showAccount() – Displays account details.

deposit() – Deposits money into account and displays timestamp.

withdrawal() – Withdraws money with balance check and displays timestamp.

search(String acn) – Searches for account by account number.

3. ExBank (Main Class)

Handles program execution and menu-driven interface.

Creates multiple Bank objects to manage multiple accounts.

Provides interactive menu options:

Display all accounts

Search for an account

Deposit money

Withdraw money

Exit

# How to Run the Program

Compile the program:

javac ExBank.java


Run the program:

java ExBank


Follow the on-screen prompts to create accounts and perform transactions.

# Sample Output
How Many Customer U Want to Input : 2
Enter Account No: 101
Enter Name: John
Enter Balance: 5000
Enter Account No: 102
Enter Name: Alice
Enter Balance: 7000

Main Menu
1. Display All
2. Search By Account
3. Deposit
4. Withdrawal
5. Exit
Ur Choice : 1
101, John, 5000
102, Alice, 7000

Ur Choice : 3
Enter Account No : 101
Enter Amount U Want to Deposit : 2000
available balance is 7000
Amount successfully deposited at 2025/09/22 14:25:10

Ur Choice : 5
Good Bye..

# Notes

Ensure the account number is unique for each account.

Transaction date and time are displayed using SimpleDateFormat.

The application does not persist data to a file or database; all data is stored in memory during runtime.

# Future Enhancements

Add file handling or database integration to store account data permanently.

Add user authentication for security.

Generate detailed transaction history for each account.

Implement a GUI interface for a better user experience.

This README gives a complete guide for users and developers to understand and run your banking system.
