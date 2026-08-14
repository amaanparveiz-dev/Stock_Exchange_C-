# Stock Exchange

A console based Stock Exchange simulation built with C++ as one of my first major Computer Science projects.

The project simulates a simple stock trading environment where users can manage their account balance, buy and sell shares, track their holdings, and monitor simulated stock price changes.

This project was developed during my **1st semester in 2022** while learning the fundamentals of C++ programming.

## 📌 Project Overview

The idea behind this stock exchange was to create a simple stock exchange simulation that allows users to interact with different stocks through a console based interface.

Users can deposit money into their account, purchase shares, sell shares they already own, and view changing stock prices.

The project uses simulated stock prices rather than real market data.

## 📈 Available Stocks

The application includes simulated stocks for:

- Apple
- Tesla
- Nike
- Boeing
- Starbucks

> **Note:** The stock prices used in this project are simulated and are not connected to real financial markets or live stock market data.

## ✨ Features

### 💰 Account Management

- Deposit money
- Withdraw money
- View current balance
- Validate available balance before withdrawals
- Prevent purchases when the user does not have enough money

### 📊 Stock Trading

- View available stocks
- View current stock prices
- Buy shares
- Sell shares
- Track owned shares
- Calculate transaction amounts
- Validate the number of shares available before selling

### 📉 Stock Price Simulation

- Simulated stock price changes
- Randomized price movements
- Updated stock prices
- Live stock price update mode

### 🖥️ Console Interface

The application uses a menu driven console interface that allows users to select different operations.

## 🧩 C++ Concepts Implemented

This project helped me practice several fundamental C++ concepts:

- Variables and data types
- Functions
- Function parameters
- Pass by reference
- Conditional statements
- Loops
- Switch statements
- Arrays
- User input and output
- Random number generation
- Input validation
- Basic error handling
- Application state management
- Console application design

## 🔄 Application Flow

```text
                Stock Exchange
                      |
                      v
                 Main Menu
                      |
        +-------------+-------------+
        |             |             |
        v             v             v
   Deposit Money   Buy Stocks   Sell Stocks
        |             |             |
        |             v             |
        |        Check Balance      |
        |             |             |
        |             v             |
        |        Buy Shares         |
        |                           |
        |                      Check Holdings
        |                           |
        |                           v
        |                       Sell Shares
        |             |
        +-------------+-------------+
                      |
                      v
                View Stock Prices
                      |
                      v
              Live Price Updates
                      |
                      v
                    Exit
```

## 💵 Trading Flow

A typical trading session can follow this process:

```text
Start
  |
  v
Deposit Money
  |
  v
View Stock Prices
  |
  v
Select Stock
  |
  v
Enter Number of Shares
  |
  v
Check Available Balance
  |
  +---- Insufficient Balance
  |           |
  |           v
  |       Cancel Purchase
  |
  +---- Sufficient Balance
              |
              v
          Buy Shares
              |
              v
       Update Balance
              |
              v
       Track Ownership
              |
              v
         Sell Shares
              |
              v
       Update Balance
              |
              v
             Exit
```

## 🛠️ Technologies

| Technology | Usage |
|---|---|
| C++ | Application development |
| Standard C++ Libraries | Input, output, calculations and utilities |
| Console | User interface |

## 🚀 Getting Started

### Prerequisites

To run this project, you need a C++ compiler.

You can use:

- GCC
- MinGW
- Visual Studio
- Code::Blocks
- VS Code with a configured C++ compiler

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/FHA-Brokers-Stock-Exchange.git
```

Navigate to the project directory:

```bash
cd FHA-Brokers-Stock-Exchange
```

### Compile

Using `g++`:

```bash
g++ main.cpp -o stock_exchange
```

### Run on Linux or macOS

```bash
./stock_exchange
```

### Run on Windows

If you are using MinGW:

```bash
stock_exchange.exe
```

## 📂 Project Structure

```text
FHA-Brokers-Stock-Exchange/
│
├── main.cpp
├── README.md
├── LICENSE
└── .gitignore
```

## 📚 What I Learned

This project was an important part of my early programming journey.

At the time, I was still learning the fundamentals of C++, so building a complete application helped me understand how individual programming concepts could work together.

Through this project, I learned how to:

- Break a larger problem into smaller functions
- Manage changing values throughout a program
- Handle user input
- Validate user actions
- Work with calculations
- Use loops and conditions to control program flow
- Manage application state
- Build a menu driven console application
- Think about different user scenarios and edge cases

The project also taught me that writing code that works is only the first step. As I continued developing my skills, I learned better ways to structure, organize, and maintain software.

## 🔮 Future Improvements

If I were to rebuild this project today, I would consider adding:

- Object Oriented Programming
- File based data storage
- Database integration
- User authentication
- Transaction history
- Portfolio management
- Profit and loss tracking
- Graphical User Interface
- Real time market data through an API
- More realistic stock price simulation
- Better error handling
- Improved project architecture

## 🎓 Project Information

| Detail | Information |
|---|---|
| Project Name |Stock Exchange |
| Language | C++ |
| Type | Console Application |
| Year | 2022 |
| Semester | 1st Semester |
| Project Type | Academic Project |

## 📄 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for more information.

## 👨‍💻 Author

**Amaan Parveiz**

Computer Science Student  
AI/ML & Data Science

This project represents one of the early steps in my journey from learning programming fundamentals to building full stack applications and AI/ML projects.
