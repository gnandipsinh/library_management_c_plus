# Library Management System – README File

## Project Title
Library Management System using C++

---

# Project Description

This project is a simple **Library Management System** developed in **C++** using **Object-Oriented Programming (OOP)** concepts.

The system manages different types of library items such as:
- Books
- DVDs
- Magazines

Users can:
- Add items
- Display library items
- Check out items
- Return items

This project demonstrates:
- Classes and Objects
- Inheritance
- Polymorphism
- Abstraction
- Exception Handling
- Dynamic Memory Allocation

Source code reference: :contentReference[oaicite:0]{index=0}

---

# Features

## 1. Add Library Items
Users can add:
- Book
- DVD
- Magazine

---

## 2. Display All Items
Shows:
- Title
- Author/Publisher
- Pages/Duration/Issue Number
- Due Date

---

## 3. Check Out Item
- Updates due date
- Shows checkout success message

---

## 4. Return Item
- Removes due date
- Shows return success message

---

## 5. Exception Handling
The system handles:
- Invalid input
- Negative values
- Wrong index values

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| C++ | Programming Language |
| OOP Concepts | Program Design |
| Console Application | User Interface |

---

# OOP Concepts Used

## 1. Inheritance
Derived classes:
- Book
- DVD
- Magazine

inherit from:
- LibraryItem

---

## 2. Polymorphism
Virtual functions are used for:
- checkOut()
- returnItem()
- displayDetails()

---

## 3. Abstraction
Abstract base class:
- LibraryItem

contains pure virtual functions.

---

## 4. Encapsulation
Data members are kept private and accessed using getter/setter functions.

---

## 5. Exception Handling
Used to handle invalid inputs and runtime errors.

---

# Class Details

## Base Class: LibraryItem

### Data Members
- title
- author
- dueDate

### Member Functions
- getTitle()
- getAuthor()
- getDueDate()
- setTitle()
- setAuthor()
- setDueDate()
- checkOut()
- returnItem()
- displayDetails()

---

## Derived Class: Book

### Additional Member
- pages

### Functions
- checkOut()
- returnItem()
- displayDetails()

---

## Derived Class: DVD

### Additional Member
- duration

### Functions
- checkOut()
- returnItem()
- displayDetails()

---

## Derived Class: Magazine

### Additional Member
- issueNumber

### Functions
- checkOut()
- returnItem()
- displayDetails()

---

# Menu Options

```text
---LIBRARY MANAGEMENT SYSTEM ---

1. Add Book
2. Add DVD
3. Add Magazine
4. Display All Items
5. Check Out Item
6. Return Item
0. Exit
