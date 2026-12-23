# CampusDesk — Student Management ERP System

A PHP + MySQL ERP-style mini project for BCA 5th Semester. It provides student, subject, attendance and fee management, search, dashboard statistics and printable summaries.

## Requirements
- XAMPP (Apache + PHP 8.0 or newer + MySQL/MariaDB)
- A modern browser

## Installation (Windows / XAMPP)
1. Extract the `student_management_erp` folder into `C:\xampp\htdocs\`.
2. Start **Apache** and **MySQL** from XAMPP Control Panel.
3. Open `http://localhost/phpmyadmin`.
4. Select **Import**, choose `student_management_erp/sql/database.sql`, then click **Import**. This creates the `student_erp` database and sample records.
5. If your MySQL root account has a password, update `$user` and `$pass` in `config/database.php`. Default XAMPP settings are root with a blank password.
6. Open `http://localhost/student_management_erp/`.
7. Sign in with demo credentials: **admin** / **admin123**.

## Modules
- **Dashboard:** totals and recently added students.
- **Students:** create, view, search, edit and delete student records.
- **Subjects:** create, view, edit and delete subject records.
- **Attendance:** record attendance by student, subject and date; duplicate date entries update the existing status.
- **Fees:** add and delete fee transactions with paid/pending/partial status.
- **Reports:** course, semester, attendance and fee summaries; browser print support.

## Database tables
`students`, `subjects`, `attendance`, `fees`. Primary keys are auto-incrementing. Attendance and fees reference students; attendance also references subjects. Related records are removed when their parent student/subject is deleted.

## Notes
- This is an academic demonstration project. The demo login is hard-coded and is **not suitable for production**. For a real deployment, implement database-backed users, password hashing, role-based access and HTTPS.
- The system uses PDO prepared statements, HTML output escaping, basic server-side validation and session CSRF tokens for POST actions.
- Change sample records through the application or edit the SQL seed statements before importing.

## Suggested viva demo
1. Sign in and explain dashboard counts.
2. Add a student, search by name/enrollment, edit the mobile number, then delete a test record.
3. Add a subject and show the subject list.
4. Mark attendance and show the saved row.
5. Add a fee entry and explain the paid/pending summary.
6. Open Reports and use Print report.

## Project structure
```text
student_management_erp/
├── assets/              # CSS and JavaScript
├── config/database.php  # PDO database connection
├── docs/                # Project report and diagrams
├── includes/            # Shared layout and helper functions
├── sql/database.sql     # Database schema and sample data
├── attendance.php
├── dashboard.php
├── fees.php
├── index.php
├── login.php
├── logout.php
├── reports.php
├── students.php
└── subjects.php
```
