🌟 Student Result Management System — Java Assignment 3

📌 Exception Handling • Custom Exceptions • OOP • Arrays • Menu-Driven Program

📝 Overview

This project is developed as part of Java Programming – Assignment 3 for the B.Tech CSE program.
It demonstrates exception handling, custom exceptions, and object-oriented programming concepts while implementing a simple Student Result Management System.

The system allows adding students, validating marks, calculating results, and displaying student details with proper error handling.

🚀 Key Features
✅ Exception Handling

Uses try–catch blocks

Implements throw and throws

Demonstrates checked & unchecked exceptions

Includes a finally block for resource cleanup

✅ Custom Exception

InvalidMarksException to validate mark ranges (0–100)

✅ Student Operations

Add Student

Validate Marks

Calculate Average

Display Result (Pass/Fail)

Search student by roll number

✅ Good Coding Practices

Clean modular classes

Proper method naming

Java conventions followed

Fully documented code

📂 Project Structure
Student-Result-Management/
│
├── InvalidMarksException.java
├── Student.java
└── ResultManager.java

🧑‍💻 Tech Stack
Component	Technology
Language	Java
Concepts Used	OOP, Arrays, Custom Exceptions, Exception Handling
Tools	GitHub, Java Compiler
📘 Class Diagram
+--------------------------+
|  InvalidMarksException   |
+--------------------------+
|  + InvalidMarksException |
+--------------------------+

+--------------------------+
|         Student          |
+--------------------------+
| - rollNumber: int        |
| - studentName: String    |
| - marks: int[]           |
+--------------------------+
| + validateMarks()        |
| + calculateAverage()     |
| + displayResult()        |
| + getRollNumber()        |
+--------------------------+

+--------------------------+
|      ResultManager       |
+--------------------------+
| - students: Student[]    |
| - count: int             |
| - sc: Scanner            |
+--------------------------+
| + addStudent()           |
| + showStudentDetails()   |
| + mainMenu()             |
+--------------------------+

🖼 Sample Output (Screenshot Placeholder)

(Add your real output screenshot here)

===== Student Result Management System =====
1. Add Student
2. Show Student Details
3. Exit
Enter your choice: 1
Enter Roll Number: 101
Enter Student Name: Alice
Enter marks for subject 1: 85
Enter marks for subject 2: 92
Enter marks for subject 3: 88
Student added successfully.

🔧 How to Run
1️⃣ Compile the files
javac *.java

2️⃣ Run the program
java ResultManager

🎯 Learning Outcomes

✔ Understand Java exception handling
✔ Implement custom exception classes
✔ Distinguish checked vs. unchecked exceptions
✔ Use try-catch-finally effectively
✔ Build modular OOP-based applications
✔ Handle invalid input and runtime errors gracefully

🛡 Validations Implemented
Validation	Description
Marks validation	Must be between 0–100
Null input handling	Prevents missing data
InputMismatch	Catches invalid numeric input
Custom error messages	Specific error for each subject
🏁 Sample Interaction (Detailed)
===== Student Result Management System =====
1. Add Student
2. Show Student Details
3. Exit
Enter your choice: 1
Enter Roll Number: 102
Enter Student Name: Bob
Enter marks for subject 1: -10
Error: Invalid marks for subject 1: -10
Returning to main menu...

📜 Author

Rahul Kumar
B.Tech CSE — Semester III
Java Programming (Assignment 3)

⭐ If you like this project

Feel free to ⭐ the repository and improve it further!
Pull requests are welcome 😊
