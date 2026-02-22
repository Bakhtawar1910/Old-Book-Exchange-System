# 📘 Old Book Exchange System (C++)

A console-based C++ application that allows users to exchange used books 
through a structured request system.

This project demonstrates:
- Object-Oriented Programming (OOP)
- File handling & persistent storage
- STL usage
- Modular architecture
- Menu-driven CLI design
- Documentation using Doxygen

---

## 🚀 Project Objective

The goal of this project is to simulate a small-scale book exchange platform where users can:

- Register into the system
- Add books they want to exchange
- Browse available books
- Search books by title
- Send exchange requests

All data is stored persistently using text files.

---

## ✨ Features

### 📚 Book Management
- Add new books
- List all available books
- Search books by title

### 👤 User Management
- Register new users
- View all registered users

### 🔁 Request Management
- Create book exchange requests
- View all requests

### 💾 Data Persistence
- Automatically loads data on startup
- Saves books, users, and requests to text files
- No database required

---

## 🧱 Project Structure

Old-Book-System/
│
├── src/
│ ├── ExchangeSystem.cpp
│ ├── ExchangeSystem.h
│ ├── Book.cpp
│ ├── Book.h
│ ├── User.cpp
│ ├── User.h
│ ├── Request.cpp
│ └── Request.h
│
├── data/
│ ├── books.txt
│ ├── users.txt
│ └── requests.txt
│
└── README.md


---

## 🛠 Technologies Used

- **Language:** C++
- **Concepts:** OOP, File Handling, STL
- **Documentation:** Doxygen
- **Build:** GCC / MinGW / MSVC

---

## ▶️ How to Build & Run

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Old-Book-System.git
cd Old-Book-System

###  2. Compile the Project
g++ src/ExchangeSystem.cpp src/Book.cpp src/User.cpp src/Request.cpp -o book_exchange

###  3. Run the application
book_exchange.exe

---

## 📖 Example Workflow

- Register a new user
- Add a book
- Another user searches for the book
- Create an exchange request
- View all requests

---

## 📚 Documentation

- This project uses Doxygen for generating code documentation.
- To generate documentation: doxygen Doxyfile

---

## 🎓 Learning Outcomes

- Through this project, I strengthened my skills in:
- Designing modular systems
- Implementing persistent data storage
- Managing file I/O in C++
- Applying OOP principles
- Writing maintainable and documented code
- Structuring a real-world console application
- Working as a PM and reviewing the whole development process

---

## 👨‍💻 Author

Bakhtawar
GitHub: https://github.com/Bakhtawar1910

