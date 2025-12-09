# Smart-Library
A samart Library APP for Limkokwing University
# **SmartLibrary System - README**

Project Overview
martLibrary is a comprehensive desktop application designed to modernize library management at LINKAKING University's central library. The system provides an integrated solution for managing books, authors, members, book clubs, and loans through an intuitive graphical interface.

Team Members: [Your Names Here]

Key Features
Core Functionality
User Authentication with role-based access (Librarian vs. Member)
Complete Book Management (CRUD operations for books and authors)
Member Management with borrowing limits and history tracking
Loan System with automatic due dates (7-day period)
Book Club Management for organizing reading groups
Advanced Search & Filter across library catalog
Dashboard with key metrics and insights

Security & Validation
- Password hashing for secure authentication
- SQL injection prevention via parameterized queries
- Business rule enforcement (max 3 loans per member)
- Role-based permissions throughout application

Technology Stack
| Component | Technology |
|-----------|------------|
| Backend   | Python 3.9+ (OOP) |
| Database  | PostgreSQL 13+ |
| GUI       | PyQt5 |
| Connector | psycopg2 |
|Patter     | Repository/DAO Pattern |

Project Structure
LIBRARY/
├── src/
│   ├── models/              # OOP Classes
│   │   ├── user.py          # User, Librarian, Member
│   │   ├── book.py          # Book, Author
│   │   ├── loan.py          # Loan system
│   │   └── book_club.py     # Book club management
│   ├── database/
│   │   ├── connection.py    # DB connection handler
│   │   ├── repositories/    # CRUD operations
│   │   └── schema.sql       # Database schema
│   ├── gui/
│   │   ├── main_window.py   # Main application window
│   │   ├── login_window.py  # Login screen
│   │   ├── catalog_window.py # Book catalog
│   │   ├── loan_window.py   # Borrow/return interface
│   │   ├── club_window.py   # Book club management
│   │   └── dashboard.py     # Statistics dashboard
│   └── utils/
│       ├── validators.py    # Input validation
│       └── helpers.py       # Utility functions
├── requirements.txt         # Python dependencies
├── config.py               # Configuration settings
├── main.py                 # Application entry point
└── README.md               # This file
```

Installation & Setup
Prerequisites
1. Python 3.9+installed
2. PostgreSQL 13+installed and running
3. pip package manager

Step 1: Clone Repository
```bash
git clone [repository-url]
cd smartlibrary

Step 2: Install Python Dependencies
```bash
pip install -r requirements.txt

Contents of requirements.txt
```
PyQt5==5.15.9
psycopg2-binary==2.9.7
python-dotenv==1.0.0

Step 3: Database Configuration**
1. Create a PostgreSQL database:
```sql
CREATE DATABASE smartlibrary;
```

2. Update database credentials in `config.py`:
```python
DB_CONFIG = {
    'host': 'localhost',
    'database': 'smartlibrary',
    'user': 'your_username',
    'password': 'your_password',
    'port': 5432
}
```

### **Step 4: Initialize Database**
Run the schema script:
```bash
python src/database/init_db.py
```
Or execute `schema.sql` directly in PostgreSQL.

### **Step 5: Run Application**
```bash
python main.py
```

User Roles & Permissions

Librarian (Admin)
- Full CRUD operations on all entities
- Manage book clubs
- Override loan restrictions
- View system dashboard
- Generate reports

Member (Student/Staff)
- Borrow books (max 3 concurrently)
- Return books
- Search and filter catalog
- View personal loan history
- Join/create book clubs
- Update personal profile

 Database Schema
Key Tables:
- `users` (id, username, password_hash, role, email, created_at)
- `books` (id, isbn, title, author_id, genre, year, quantity)
- `authors` (id, name, bio, nationality, birth_date)
- `members` (id, user_id, full_name, membership_date, status)
- `loans` (id, book_id, member_id, loan_date, due_date, return_date)
- `book_clubs` (id, name, description, meeting_schedule, created_by)
- `club_memberships` (club_id, member_id, joined_date)

GUI Screenshots


1. Login Screen - Role-based authentication
2. Book Catalog - Search, filter, and browse books
3. Loan Management- Borrow/return interface
4. Book Club Dashboard - Manage reading groups
5. System Dashboard** - Analytics and overview

Business Rules
1. Loan Limit:** Maximum 3 active loans per member
2. Loan Duration:** Fixed 7-day period
3. Availability:** Book must be in stock to borrow
4. Authentication:** Role-based access control
5. Data Integrity:** Referential integrity enforced at DB level

---


Documentation
Requirements Specification
Database Design


Development Team Responsibilities
Team Member 1: [KANJA SESAY]
- Database design and implementation
- Backend models and business logic
- Repository/DAO pattern implementation

Team Member 2: [MUSA BOCKARIE LAPPIA]
- GUI design and development
- PyQt5 interface implementation
- User experience optimization

Team Member 3: [HAROUN BANGURA]
- Authentication system
- Loan workflow implementation
- Testing and validation
- Documentation

-




