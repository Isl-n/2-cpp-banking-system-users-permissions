# C++ Console Banking System (Users + Permissions)

A console-based banking system written in C++ that supports **user login** and **role-based permissions**.  
The program manages clients and transactions using a menu-driven interface, with data stored in text files.

---

## ✨ Features

- Login system (username + password)
- Role-based access control using permission flags (bitmask)
- Client management:
  - List, add, update, delete, find
- Transactions:
  - Deposit / Withdraw
  - Total balances report
- User management (Admin-style):
  - List, add, update, delete, find users
- File-based persistence using `Clients.txt` and `Users.txt`

---

## 🔐 Permissions

Each user has a numeric permissions value that controls access to features:
- List Clients, Add Client, Delete Client, Update Client, Find Client
- Transactions
- Manage Users  
Users with **full access** use permission value `-1`.

---

## 🗂️ Data Storage

- `Clients.txt` format per line:  
  `AccountNumber#//#PinCode#//#Name#//#Phone#//#Balance`

- `Users.txt` format per line:  
  `UserName#//#Password#//#Permissions`

---

## 📄 Sample Data Files

This project expects `Clients.txt` and `Users.txt` to exist in the **same folder as the executable**.

### Users.txt (sample)

```text
Admin#//#1234#//#-1
User1#//#1234#//#33
User2#//#1234#//#31
User3#//#1234#//#48
User4#//#1112#//#1
User5#//#2101#//#32
User6#//#0012a#//#64
```
### Clients.txt (sample)

```text
A1001#//#1111#//#Ahmad Ali#//#0591234567#//#1500.50
A1002#//#2222#//#Sara Noor#//#0597654321#//#320.00
A1003#//#3333#//#Omar Hassan#//#0521112233#//#9999.99
A1004#//#4444#//#Lina Khaled#//#0549876543#//#75.25
A1005#//#5555#//#Yousef Saleh#//#0505556677#//#12000.00
```
---

### Permission Flags

```text
Permissions are stored as a single number (bitmask):
- `1`  → List Clients  
- `2`  → Add Client  
- `4`  → Delete Client  
- `8`  → Update Client  
- `16` → Find Client  
- `32` → Transactions  
- `64` → Manage Users  
- `-1` → Full Access
```

---

## 📝 Notes
- The program will create/use `Clients.txt` and `Users.txt` in the same directory as the executable.
- This project is written in a procedural style (functions + structs).
- Uses `system("cls")` and `system("pause>0")` (Windows console behavior).

---

## 🚀 Build & Run

Compile with any C++ compiler:

```bash
g++ main.cpp -o BankSystem
./BankSystem
```
