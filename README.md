# Gym Management System 

A desktop-based application built using **Java Swing** and **MySQL** to manage daily gym operations.

I developed this project during my **2nd Semester** to apply core Computer Science concepts like **Object-Oriented Programming (OOP)**, **Database Connectivity (JDBC)**, and **GUI Design**. It replaces manual file-keeping with a digital database system.

## Project Overview
The system allows the gym admin to manage member records, track fee payments, and send automated email reminders. It is built with a user-friendly interface using Java Swing components.

## ⚙️ Key Features
- **Admin Authentication:** Secure Login and Sign-up system for administrators.
- **Member Management:**
  - **Add Member:** Register new members with details (Name, CNIC, Mobile, Gym Timing, etc.).
  - **Update/Delete:** Modify member details or remove records from the database.
  - **Search:** Find members instantly using their CNIC.
  - **List View:** View all active members in a structured table.
- **Fee Management:** Track monthly fee status (Paid/Pending) and update records.
- **Email Integration:** A unique feature that allows the admin to send payment receipts or reminders directly from the app (uses `javax.mail`).
- **Dashboard:** A central hub to navigate between different modules easily.

## Tech Stack
- **Language:** Java (JDK 8 or later)
- **Frontend (GUI):** Java Swing (JFrame, JPanel, JTable)
- **Backend (Database):** MySQL
- **Connectivity:** JDBC (MySQL Connector)
- **External Libraries:**
  - `mysql-connector-java` (For Database Connection)
  - `javax.mail` (For Sending Emails)
  - `jcalendar` (For Date Picker)

---

## Database Setup (Crucial Step)
Before running the project, you need to set up the database. Open **MySQL Workbench** or your command line and run the following SQL commands:

```sql
-- Step 1: Create Database
CREATE DATABASE gym_management_system;
USE gym_management_system;

-- Step 2: Create Admin Table
CREATE TABLE admin_account (
    User_name VARCHAR(50),
    User_Password VARCHAR(50),
    User_Email VARCHAR(100)
);

-- Step 3: Create Customer Data Table
CREATE TABLE customers_data (
    CNIC VARCHAR(20) PRIMARY KEY,
    Name VARCHAR(50),
    Age INT,
    Gender VARCHAR(10),
    Address VARCHAR(100),
    Date DATE,
    Gym_Time VARCHAR(20),
    Mobile_No VARCHAR(20),
    Email VARCHAR(50),
    Amount DOUBLE,
    Fee_Status VARCHAR(20)
);
 How to Run
Clone or Download this repository.

Open the project in NetBeans IDE (Recommended) or IntelliJ IDEA.

Add JAR Files: Ensure the JAR files in the dist/lib folder are added to your project libraries.

Configure Database:

Go to src/Customer_Data.java and src/User_Info.java.

Update the database connection line with your MySQL password:

Java
// Change "root" and "password" to your local MySQL credentials
DriverManager.getConnection("jdbc:mysql://localhost:3306/gym_management_system", "root", "YOUR_PASSWORD");
Run the App: Right-click on GymManagementSystem01.java (or the Login Page) and select Run File.

 Screenshots
![GMS (15)](https://github.com/user-attachments/assets/c486589f-798c-4c65-9ece-8a12c09aafff)
![GMS (1)](https://github.com/user-attachments/assets/07416e7a-c0fd-4ada-ae0d-80f2896efa4e)
![GMS (2)](https://github.com/user-attachments/assets/5e70f9b2-c8c0-49ac-8527-af4449628457)


 Developer
Ahmad Shehroz Raza
Software Engineering Student | University of Gujrat
