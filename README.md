# 🏦 Bank Management System

### Smart Banking. Simple Operations. Secure Access.

A console-based **Bank Management System developed using Core Java**, demonstrating Object-Oriented Programming concepts through practical banking operations.

Create accounts, authenticate users, manage transactions, check balances, and update account details. 
All through a simple menu-driven application.

![Java](https://img.shields.io/badge/Java-Core%20Java-orange?logo=openjdk&logoColor=white)
![OOP](https://img.shields.io/badge/Concepts-Object%20Oriented%20Programming-blue)
![Application](https://img.shields.io/badge/Type-Console%20Application-success)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

## 📌 About the Project

The **Bank Management System** is a Java console application designed to simulate basic banking operations for Savings and Checking accounts.

The application allows users to create bank accounts, log in using their account number and PIN, perform financial transactions, view account information, and modify personal details.

The project is built using Core Java and focuses on applying real-world programming concepts such as abstraction, inheritance, interfaces, encapsulation, and runtime polymorphism.

It also uses Java's `HashMap` collection to manage account information during program execution.

---

## 🏠 Application Preview

### Welcome to PaisaVasool Bank!

![Welcome Menu](assets/screenshots/welcome_menu.png)

The application provides the following main menu options:

1. Create Savings Account
2. Create Checking Account
3. Login
4. Exit

---

## ✨ Key Features

### 1. 🏦 Account Management

Users can create two types of bank accounts.

**Savings Account**
- Create a savings account with personal details.
- Enter an initial account balance.
- Provide an interest rate.
- Set a four-digit PIN.
- Generate a unique-format eight-digit account number.

![Savings Account Creation](assets/screenshots/savings_account_creation.png)

**Checking Account**
- Create a checking account.
- Enter personal and account details.
- Set an initial balance.
- Specify an overdraft limit.
- Set a four-digit PIN.

![Checking Account Creation](assets/screenshots/checking_account_creation.png)

### 2. 🔐 Account Login

- Login using an account number and four-digit PIN.
- Validate account credentials.
- Display a personalized welcome message after successful login.
- Allow access to banking operations after authentication.

![Account Login](assets/screenshots/login.png)

### 3. 💰 Deposit Money

- Deposit money into an account.
- Validate that the deposit amount is greater than zero.
- Update the account balance after a successful deposit.
- Display transaction status.

![Deposit Money](assets/screenshots/deposit.png)

### 4. 💸 Withdraw Money

- Withdraw money from an account.
- Validate withdrawal amounts.
- Check available balance for Savings Accounts.
- Apply the configured overdraft limit for Checking Accounts.
- Display transaction status.

![Withdraw Money](assets/screenshots/withdraw.png)

### 5. 📊 Check Account Balance

Users can check their current account balance after logging in.

![Check Balance](assets/screenshots/check_balance.png)

### 6. 👤 View Account Details

Display the account holder's information, including:

- Account holder name.
- Mobile number.
- Address.
- Current account balance.

![Account Details](assets/screenshots/check_account_details.png)

### 7. ✏️ Edit Account Details

Users can update their personal information after logging in.

Available modifications:

- Update mobile number.
- Change address.
- Update four-digit PIN.

Mobile number and PIN inputs are validated before updating the account.

![Edit Account Details](assets/screenshots/edit_details.png)

### 8. 🚪 Logout and Exit

- Logout from the current account.
- Return to the main banking menu.
- Exit the application.

![Logout and Exit](assets/screenshots/logout_and_exit.png)

---

## 🧠 Object-Oriented Programming Concepts

One of the main objectives of this project was to understand and implement OOP concepts through a practical application.

| Concept | Implementation in Project |
|---|---|
| Abstraction | `BankAccount` abstract class |
| Interface | `BankOperations` interface |
| Inheritance | `SavingsAccount` and `CheckingAccount` extend `BankAccount` |
| Encapsulation | Protected account data and private overdraft limit, with getters and setters |
| Polymorphism | `BankAccount` reference used for different account objects |
| Method Overriding | Both account types implement deposit, withdraw, and getBalance methods |
| Constructors | Initialize account details and account-specific values |

### Project Class Structure

```text
                 BankOperations
                  (Interface)
                       |
                       |
                  BankAccount
                 (Abstract Class)
                       |
              -------------------
              |                 |
       SavingsAccount     CheckingAccount
              |                 |
              -------------------
                       |
             BankManagementSystem
                 (Main Class)
```

### Other Java Concepts Used

- HashMap for storing account objects.
- Scanner for user input.
- StringBuilder for generating account numbers.
- Random number generation using Math.random().
- Conditional statements and switch cases.
- Loops for menu navigation and input validation.
- Methods for organizing banking operations.
- Regular expressions for mobile number and PIN validation.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Core application development |
| Java OOP | Object-oriented design |
| HashMap | Account storage during execution |
| Scanner | User input handling |
| StringBuilder | Account number generation |
| Regular Expressions | Input validation |

---

## 📂 Project Structure

```text
Bank-Management-System/
│
├── assets/
│   └── screenshots/
│       ├── .gitkeep
│       ├── welcome_menu.png
│       ├── savings_account_creation.png
│       ├── checking_account_creation.png
│       ├── login.png
│       ├── deposit.png
│       ├── withdraw.png
│       ├── check_balance.png
│       ├── check_account_details.png
│       ├── edit_details.png
│       ├── logout_and_exit.png
│       └── withdraw.png
│
├── BankManagementSystem.java
└── README.md
```

---

## ⚙️ Installation and Setup

Follow these steps to run the Bank Management System locally.

### Prerequisites

- Java Development Kit (JDK 8 or above).
- Any Java IDE such as Eclipse, IntelliJ IDEA, or VS Code.
- Command Prompt or Terminal.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Pavithra-0909/Bank-Management-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Bank-Management-System
```

### Step 3: Compile the Java Program

```bash
javac BankManagementSystem.java
```

### Step 4: Run the Application

```bash
java BankManagementSystem
```

That's it! You can now interact with the banking application through the console.

---

## 📚 What I Learned

Working on this project helped me strengthen my understanding of Core Java and apply programming concepts to a practical scenario.

Key learning outcomes:

- Understanding the relationship between interfaces and abstract classes.
- Implementing inheritance and method overriding.
- Applying encapsulation through access modifiers, getters, and setters.
- Using polymorphism to handle different account types.
- Managing multiple account objects using HashMap.
- Implementing validation for user inputs.
- Designing menu-driven applications.
- Breaking complex functionality into smaller methods.

---

## 🚀 Future Enhancements

Potential improvements for future versions:

- Integrate a database using JDBC and MySQL.
- Implement permanent account storage.
- Add transaction history.
- Introduce fund transfers between accounts.
- Improve authentication and PIN security.
- Add exception handling for invalid inputs.
- Develop a graphical user interface.
- Generate account statements.

---

## 👩‍💻 Developer

**Pavithra**

Computer Science and Engineering

- GitHub: [@Pavithra-0909](https://github.com/Pavithra-0909)
- Project Repository: [Bank Management System](https://github.com/Pavithra-0909/Bank-Management-System)

---

### ❤️ Built with Java, logical thinking, and a passion for learning.

⭐ If you find this project interesting, consider giving the repository a star!
