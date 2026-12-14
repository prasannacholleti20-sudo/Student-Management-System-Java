# Student Management System (Java)

A beginner-friendly, menu-driven Java console application to manage student records.

## Features
- Add a student
- View all students
- Search for a student by ID
- Update student details
- Delete a student
- Prevent duplicate student IDs

## Technologies Used
- Java
- ArrayList
- Object-Oriented Programming (classes, objects, encapsulation)
- Scanner for console input

## Project Structure
```text
StudentManagementSystem/
├── src/
│   ├── Main.java
│   └── Student.java
├── README.md
└── .gitignore
```

## Requirements
- Java JDK 17 or later

## How to Run

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Compile the source files:

   ```bash
   javac -d out src/*.java
   ```

4. Run the application:

   ```bash
   java -cp out Main
   ```

## Note
Student records are stored in memory using an `ArrayList`. They are cleared when the application is closed.
