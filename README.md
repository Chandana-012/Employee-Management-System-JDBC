# Employee Management System using JDBC

A console-based Employee Management System developed using **Java, JDBC, and H2 Database**. This application allows users to perform basic employee management operations through a menu-driven interface.

## Technologies Used
- Java
- JDBC (Java Database Connectivity)
- H2 In-Memory Database
- SQL

## Features
- Add new employees
- View all employees
- Update employee details
- Delete employee records
- Menu-driven console interface
- Database connectivity using JDBC

## CRUD Operations

| Operation | Description |
|---|---|
| Create | Add employee records |
| Read | Display employee records |
| Update | Modify employee names |
| Delete | Remove employee records |

## Database Details
- Database: H2
- Database Type: In-Memory
- Table: EMPLOYEES
- Columns: EMPLOYEE_ID, EMPLOYEE_NAME

## Project Structure

```text
Employee-Management-System-JDBC/
├── src/
│   └── com/
│       └── jdbc/
│           └── EmployeeOperationApp.java
├── lib/
│   └── h2-2.3.232.jar
├── .gitignore
└── README.md
```

## How It Works
1. Establishes a connection with the H2 database.
2. Creates the EMPLOYEES table.
3. Displays a menu of employee operations.
4. Executes the selected operation using JDBC and SQL.
5. Closes the database connection when the user exits.

**Note:** This application uses an in-memory H2 database. Employee records are temporary and are lost when the application terminates.
