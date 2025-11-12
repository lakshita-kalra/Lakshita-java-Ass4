📚 City Library Digital Management System
🏙️ Project Overview

The City Central Library aims to modernize its operations through digitization.
This project is a Java-based console application that efficiently manages books, members, and book transactions using File Handling and the Java Collections Framework.

The system allows users to:

Add new books and members

Issue and return books

Search and sort records dynamically

Store and retrieve data from files for persistence

💡 Problem Statement

The traditional paper-based record system of the City Library is inefficient and error-prone.
To solve this, a digital management system is required that can:

Keep track of all books and members

Handle issuing and returning of books

Preserve data even after the program exits using file storage

🎯 Project Objectives

Implement File Handling for storing and retrieving library data.

Use Java Collections Framework (List, Set, Map, Queue) for managing dynamic records.

Apply Comparable and Comparator for sorting.

Use BufferedReader, BufferedWriter, and File Streams for efficient I/O.

Demonstrate Generics and robust Object-Oriented Programming concepts.

🧠 Learning Outcomes
Code	Learning Outcome
CO4.1	Apply Java File Handling for persistent data storage.
CO4.2	Implement Java Collections for dynamic data management.
CO4.3	Demonstrate sorting and searching using Comparable and Comparator.
CO4.4	Integrate I/O with collection-based data handling in real-world scenarios.
🧩 Class Design
1. Book Class

Attributes:

bookId → Integer (unique ID)

title → String

author → String

category → String

isIssued → Boolean

Methods:

displayBookDetails()

markAsIssued()

markAsReturned()

2. Member Class

Attributes:

memberId → Integer (unique ID)

name → String

email → String

issuedBooks → List of issued book IDs

Methods:

displayMemberDetails()

addIssuedBook(int bookId)

returnIssuedBook(int bookId)

3. LibraryManager Class

Attributes:

Map<Integer, Book> books

Map<Integer, Member> members

Methods:

addBook() → Add and store book details

addMember() → Add new library member

issueBook() → Issue book and update records

returnBook() → Return book and update availability

searchBooks() → Search by title, author, or category

sortBooks() → Sort books alphabetically

loadFromFile() → Load saved data

saveToFile() → Save all records on exit

📁 File Handling

Uses FileReader/FileWriter for text files.

Uses BufferedReader/BufferedWriter for fast operations.

Supports Object Streams for binary serialization.

Automatically creates files if missing.

Files used:

books.txt — stores all book data

members.txt — stores all member data

🧮 Java Collections Framework
Collection	Purpose
List	Store issued book IDs for each member
Set	Maintain unique book categories
Map	Store and retrieve books/members by ID
Queue (Optional)	Maintain a waiting list for books
Comparable / Comparator	Sort by title, author, or category
🧱 Implementation Steps

Create Book and Member classes.

Build LibraryManager to manage operations.

Load records from files when the program starts.

Implement menu-driven user interface.

Save updated data to files after each operation.

💻 Sample Interaction
===== City Library Digital Management System =====
1. Add Book
2. Add Member
3. Issue Book
4. Return Book
5. Search Books
6. Sort Books
7. Exit

Enter your choice: 1
Enter Book Title: Java Programming Mastery
Enter Author: John Smith
Enter Category: Programming
Book added successfully with ID: 10

Enter your choice: 2
Enter Member Name: Alice
Enter Email: alice@mail.com
Member added successfully with ID: 101

Enter your choice: 3
Enter Book ID: 10
Enter Member ID: 101
Book issued successfully!

⚙️ Technologies Used

Language: Java

Concepts: File Handling, Collections, OOP, Generics

IDE: IntelliJ IDEA / VS Code / Eclipse

Files: Text and Binary

🚀 How to Run

Compile the files:

javac Book.java Member.java LibraryManager.java


Run the program:

java LibraryManager


Follow menu options to perform operations (Add/Search/Issue/Return).

Data will automatically be saved in books.txt and members.txt on exit.

🔮 Future Enhancements

Add GUI using JavaFX or Swing.

Integrate with a database using JDBC.

Add login system for admin and members.

👩‍💻 Author

Lakshita Kalra
B.Tech CSE, K.R. Mangalam University
📘 Project: City Library Digital Management System
