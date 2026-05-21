# Database Join Operations Assignment

This repository contains the database schema setup, sample records, and join operation query solutions for the database assignment.

---

## 🛠️ 1. Database Schema Setup & Sample Data

   ''sql
-- Create the Departments table
CREATE TABLE Departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(50) NOT NULL
);

-- Create the Employees table
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES Departments(department_id)
);

-- Insert sample records to test the joins
INSERT INTO Departments (department_id, department_name) VALUES
(10, 'Sales'),
(20, 'Engineering'),
(30, 'HR'),
(40, 'Marketing');

INSERT INTO Employees (employee_id, name, department_id) VALUES
(101, 'Alice', 10),
(102, 'Bob', 20),
(103, 'Charlie', 10),
(104, 'David', NULL);

1:INNER JOIN

SELECT e.employee_id, e.name AS employee_name, d.department_name
FROM Employees e
INNER JOIN Departments d ON
e.department_id = d.department_id;

2:LEFT JOIN

SELECT e.name AS employee_name, d.department_name
FROM Employees e
LEFT JOIN Departments d ON 
e.department_id = d.department_id;

3:RIGHT JOIN

SELECT d.department_name, e.name AS employee_name
FROM Employees e
RIGHT JOIN Departments d ON e.department_id = d.department_id;