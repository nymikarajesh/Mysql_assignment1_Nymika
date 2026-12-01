# Mysql_assignment1_Nymika
MySQL Assignment 1 – DDL Commands &amp; Constraints
-- 1. Table Creation (CREATE)
CREATE DATABASE employee;
USE employee;

CREATE TABLE Departments (
    department_id   INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE Location (
    location_id INT PRIMARY KEY,
    location    VARCHAR(30)
);

CREATE TABLE Employees (
    employee_id   INT PRIMARY KEY,
    employee_name VARCHAR(50),
    gender        ENUM('M', 'F'),
    age           INT,
    hire_date     DATE,
    designation   VARCHAR(100),
    department_id INT,
    location_id   INT,
    salary        DECIMAL(10,2),
    FOREIGN KEY (department_id) REFERENCES Departments(department_id),
    FOREIGN KEY (location_id)   REFERENCES Location(location_id)
);

-- 2. Table Alteration (ALTER)

-- Add an email column
ALTER TABLE Employees ADD COLUMN email VARCHAR(100);

-- Widen the designation column
ALTER TABLE Employees MODIFY COLUMN designation VARCHAR(255);

-- Drop the age column
ALTER TABLE Employees DROP COLUMN age;

-- Rename hire_date to date_of_joining
ALTER TABLE Employees CHANGE COLUMN hire_date date_of_joining DATE;

-- 3. Table Renaming (RENAME)
RENAME TABLE Departments TO Departments_Info;
RENAME TABLE Location TO Locations;

-- 4. Table Truncation (TRUNCATE)
TRUNCATE TABLE Employees;

-- 5. Database & Table Dropping (DROP)
DROP TABLE Employees;
DROP DATABASE employee;

-- PART B CONSTRAINTS
-- 1. Database Recreation
DROP DATABASE IF EXISTS employee;
CREATE DATABASE employee;
USE employee;

-- 2. Departments Table
CREATE TABLE Departments (
    department_id   INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE
);

-- 3. Location Table
CREATE TABLE Location (
    location_id INT AUTO_INCREMENT PRIMARY KEY,
    location    VARCHAR(30) NOT NULL UNIQUE
);

-- 4. Employees Table
CREATE TABLE Employees (
    employee_id   INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    gender        ENUM('M', 'F'),
    age           INT CHECK (age >= 18),
    hire_date     DATE,
    designation   VARCHAR(100),
    department_id INT,
    location_id   INT,
    salary        DECIMAL(10,2),
    FOREIGN KEY (department_id) REFERENCES Departments(department_id),
    FOREIGN KEY (location_id)   REFERENCES Location(location_id)
);
