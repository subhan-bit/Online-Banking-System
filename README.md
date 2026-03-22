# Online Banking System

A web-based banking system built with Python (Flask) and SQLite, featuring a clean frontend interface.

## Features

- Create regular and savings accounts
- Check account balance (with authentication)
- Deposit money
- Withdraw money (regular accounts only)
- Calculate savings interest
- Take and repay loans

## Tech Stack

- **Backend:** Python, Flask, Flask-CORS
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript

## Installation

1. Clone the repository:
```bash
   git clone https://github.com/subhan-bit/Online-Banking-System.git
   cd Online-Banking-System
```

2. Install dependencies:
```bash
   pip3 install flask flask-cors
```

3. Run the app:
```bash
   python3 frontend.py
```

4. Open your browser and go to:
```
   http://localhost:5001
```

## Project Structure
```
Online-Banking-System/
├── frontend/
│   ├── index.html
│   ├── app.js
│   └── styles.css
├── Banking_System_SQLite.py
├── frontend.py
├── main.py
└── README.md
```

## Usage

1. **Create Account** — Enter an account number, name, password and choose regular or savings
2. **Check Balance** — Enter account number and password to view balance
3. **Deposit** — Add money to any account
4. **Withdraw** — Withdraw from regular accounts only
5. **Savings Interest** — Calculate projected balance over time
6. **Loans** — Take and repay loans

## Notes

- Savings accounts earn 5% interest
- Loans are charged at 3% interest rate
- Withdrawals are not permitted on savings accounts
