# ATM Simulator in C++

## Project Overview
This is a console-based ATM simulator built in C++. The project allows users to log in with an account number and PIN, and perform typical ATM operations such as withdrawing money, depositing funds, and checking account balance. All data is stored persistently in a text file (`Clients.txt`), simulating a simple banking system.

---

## Features

- **User Authentication:** Login system using account number and PIN.
- **Quick Withdraw:** Predefined withdrawal amounts for convenience.
- **Normal Withdraw:** Custom withdrawal amounts with validation.
- **Deposit:** Add money to the account securely.
- **Balance Checking:** View current account balance.
- **Persistent Storage:** Client data is read from and saved to a file.
- **Menu-driven Interface:** Simple console menus guide the user through operations.

---

## Concepts Applied

- **File Handling:** Reading and writing client data to a text file to maintain persistence.
- **Structures (structs):** Organizing client data efficiently.
- **Enums:** Representing menu options and operations clearly.
- **Functions:** Modular code to handle different operations and screens.
- **Vectors:** Storing multiple client records dynamically.
- **Input Validation:** Ensuring user inputs are correct and consistent.

---

## How to Run

1. Make sure `Clients.txt` exists with some client data in the format:
AccountNumber#//#PinCode#//#Name#//#Phone#//#Balance
