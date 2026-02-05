🎬 Online Movie Ticket Booking System
📌 About the Project

The Online Movie Ticket Booking System is a Java-based web application designed to simulate a real-world movie ticket booking platform.
The goal of this project is to demonstrate how core Java Web Technologies can be used to build a complete, functional, and user-driven application.

This system allows users to browse movies, select shows, book seats, and manage bookings through a simple and interactive interface. It also includes basic administrative control for managing movie-related data.

The project focuses on:

Understanding Servlet–JSP architecture

Implementing CRUD operations

Connecting a Java web app with a MySQL database

Deploying applications using Apache Tomcat

This project is suitable for students, freshers, and entry-level developers who want hands-on experience with Java web development.

✨ Key Features
👤 User Features

User registration and login

Browse available movies

View movie show details

Book movie tickets

View booking information

🛠 Admin Features

Add and manage movies

Manage shows

View booking records

🧰 Tech Stack Used

Backend: Java (Servlets, JSP)

Frontend: HTML, CSS, JSP

Server: Apache Tomcat (8.5 / 9)

Database: MySQL

IDE: NetBeans

Build Tool: Apache Ant (build.xml)

🧠 Project Architecture (High Level)
Client (Browser)
   ↓
JSP Pages (UI Layer)
   ↓
Servlets (Controller Layer)
   ↓
Java Classes (Business Logic)
   ↓
MySQL Database


JSP handles the view

Servlets act as the controller

Java classes manage business logic

MySQL stores persistent data

🚀 How to Run the Project (Step-by-Step)
1️⃣ Prerequisites

Make sure the following are installed:

Java JDK 8 or 11

Apache Tomcat 8.5 or 9 (Do NOT use Tomcat 10)

NetBeans IDE (with Java EE support)

MySQL Database (XAMPP/WAMP is fine)

2️⃣ Open the Project

Extract the project ZIP file

Open NetBeans

Go to:

File → Open Project


Select the folder:

Online-Movie-Ticket-Booking-master


Click Open Project

3️⃣ Configure Apache Tomcat

Open Services tab in NetBeans

Right-click Servers → Add Server

Choose Apache Tomcat

Select Tomcat installation directory

Finish setup

4️⃣ Database Setup

Start MySQL

Create database:

CREATE DATABASE movie_ticket_booking;


Import SQL tables (if provided)
OR manually create tables based on project structure

Update database credentials in the project:

jdbc:mysql://localhost:3306/movie_ticket_booking
username: root
password: your_password

5️⃣ Add MySQL Connector

Download MySQL Connector/J

In NetBeans:

Right-click Project → Properties

Go to Libraries

Add JAR/Folder

Select MySQL connector JAR

6️⃣ Build & Run

Right-click project

Click Clean and Build

Then click Run

The application will open in the browser at:

http://localhost:8080/Online-Movie-Ticket-Booking-master/

✅ How to Verify the Project

Home page loads correctly

Login & registration work

Movie list is visible

Ticket booking flow works

Database entries update correctly

🧑‍💻 Author

Pallavi Rani
Shivansh Kumar Singh
Aspiring Software Engineer | Java & Web Development Enthusiast

🎯 Why This Project Matters

This project demonstrates:

Practical Java web development skills

Understanding of MVC concepts

Real-world application logic

Deployment and database integration experience

It is a strong foundational project for placements, internships, and interviews.
