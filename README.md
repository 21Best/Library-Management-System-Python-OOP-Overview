# Library Management System (Python OOP)

## Overview

This project is a simple Library Management System built using Object-Oriented Programming (OOP) principles in Python.

The system allows users to:

* Add books to a library
* Register library members
* Borrow books
* Return borrowed books
* Track borrowed books and registered members

The project was created as a learning exercise to practice core OOP concepts and understand how multiple classes interact within a real-world system.

---

## Features

### Book Management

* Create book records with:

  * Title
  * Author
  * Book ID
* Add books to the library collection

### User Management

* Register new library members
* Prevent duplicate registrations

### Borrowing System

* Borrow available books
* Prevent borrowing books that are already checked out
* Track books borrowed by each user

### Return System

* Return borrowed books
* Update the library's borrowing records

---

## OOP Concepts Demonstrated

This project demonstrates:

* Classes and Objects
* Constructors (`__init__`)
* Instance Attributes
* Instance Methods
* Object Interaction
* State Management
* Encapsulation of Data and Behavior
* Custom Object Representation (`__repr__`)

---

## Project Structure

### Book Class

Represents a library book.

Attributes:

* title
* author
* id_code

Responsibilities:

* Store book information
* Add books to the library collection

### User Class

Represents a library member.

Attributes:

* user_name
* lib_id
* books_borrowed

Responsibilities:

* Register members
* Borrow books
* Return books
* Maintain borrowing history

---

## Example Workflow

1. Create book objects.
2. Add books to the library.
3. Register library members.
4. Borrow available books.
5. Prevent duplicate borrowing.
6. Return borrowed books.
7. Update borrowing records.

---

## Learning Goals

This project was built to strengthen understanding of:

* Python Object-Oriented Programming
* Designing systems with multiple interacting classes
* Managing object state
* Building real-world software models

---

## Future Improvements

Potential enhancements include:

* Dedicated Library class
* Book availability tracking
* Search books by title or author
* Borrowing limits per user
* Due dates and overdue tracking
* Data persistence using files or databases
* Command-line interface (CLI)
* Graphical User Interface (GUI)

---

## Technologies Used

* Python 3
* Object-Oriented Programming (OOP)

---

## Author

Janet Obike

Aspiring AI/ML Engineer and Python Developer
