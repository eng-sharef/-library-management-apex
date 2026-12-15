# Library Management System (Oracle APEX)

A database-driven web application for managing a library's books, members, and borrowing records. Built with **Oracle APEX**, **Oracle Database**, and **SQL** as part of the Oracle APEX Application Development program at The Hope Tech.

## Features

- **Books:** browse a searchable report (title, author, category, ISBN, publication year, available copies) and add or edit books through a form.
- **Members:** keep member records (full name, email, phone, join date) with a report and a management form.
- **Borrowings:** record which member borrowed which book, with borrow date, return date, and status, and view all loans in a report.
- **Dashboard:** a page with charts that summarize library data.
- **Navigation menu:** one sidebar linking every report, form, and the dashboard.
- **Report tools:** search and the built-in APEX *Actions* menu on every report.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Application | Oracle APEX |
| Database | Oracle Database |
| Language | SQL, PL/SQL |

## Database Design

![ERD](screenshots/ERD%20%282%29.png)

The schema has five tables:

- `AUTHORS` (1) to (many) `BOOKS`
- `CATEGORIES` (1) to (many) `BOOKS`
- `BOOKS` (1) to (many) `BORROWINGS`
- `MEMBERS` (1) to (many) `BORROWINGS`
- `APP_USERS` stores application users and roles, and is independent of the other tables

## Screenshots

### Books Report
![Books Report](screenshots/Screenshot%202026-06-04%20212600.png)

### Manage Books
![Manage Books](screenshots/Screenshot%202026-06-04%20212631.png)

### Members Report
![Members Report](screenshots/Screenshot%202026-06-04%20212701.png)

### Manage Members
![Manage Members](screenshots/Screenshot%202026-06-04%20212727.png)

### Borrowings Report
![Borrowings Report](screenshots/Screenshot%202026-06-04%20212745.png)

### Manage Borrowings
![Manage Borrowings](screenshots/Screenshot%202026-06-04%20212801.png)

### Library Dashboard
![Library Dashboard](screenshots/Screenshot%202026-06-04%20212819.png)

## How to Run

1. Sign in to your Oracle APEX workspace (for example on [apex.oracle.com](https://apex.oracle.com)).
2. Go to **App Builder** and click **Import**.
3. Choose `database/project_apex.sql` and follow the import steps.
4. Install the supporting objects if prompted, then run the application.

## Author

**Sharef Saffour**, Software Engineering graduate, Middle East University
[LinkedIn](https://www.linkedin.com/in/sharef-saffour-99750b368/) · [GitHub](https://github.com/eng-sharef)
