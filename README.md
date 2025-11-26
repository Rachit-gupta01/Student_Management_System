# Student_Management_System

A simple web application built using Java, JSP, and JDBC to manage student records. It supports full CRUD operations and uses MySQL as the backend database.

✨ Features

Add, view, update, delete students

JSP frontend with Java backend

JDBC connection to MySQL

Simple and clean UI

🛠 Technologies Used

Java, JSP

JDBC

MySQL

Apache Tomcat

📂 Project Structure
src/
 ├── model/Student.java
 ├── dao/StudentDAO.java
 ├── util/DBConnection.java
 └── servlet/StudentServlet.java

WebContent/
 ├── add.jsp
 ├── edit.jsp
 ├── list.jsp
 └── index.jsp

🗃 Database
CREATE DATABASE studentdb;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100),
  course VARCHAR(100),
  mobile VARCHAR(15)
);

🚀 How to Run

Install Tomcat & MySQL

Import project into IDE

Add MySQL JDBC driver

Update DB credentials in DBConnection.java
