# Employee Database App (Java JDBC)
This is a simple Java console application that connects to a MySQL database 
and performs CRUD operations (Create, Read, Update, Delete) on an Employee table.
# Features
- Add new employee
- View all employees
- Update salary of an employee
- Delete employee by ID
- Uses JDBC (Connection, PreparedStatement, ResultSet)
# Technologies Used
- Java (JDK)
- MySQL Database
- JDBC Driver (mysql-connector-j)
# Database Setup
Run the following SQL:
  CREATE DATABASE employee_db;
  USE employee_db;
  CREATE TABLE employees ( id INT PRIMARY KEY, name VARCHAR(100),salary DOUBLE);
## How to Run
1. Install MySQL and create the database.
2. Add MySQL JDBC Driver to your project.
3. Update your DB username and password in the code.
4. Compile and run:javac EmployeeDBApp.java
                   java EmployeeDBApp
## Sample Output
101 | Kavya | 50000.0
