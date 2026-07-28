# 🏢 Staff Leave Management System (SLMS)

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-Framework-darkgreen?style=for-the-badge&logo=django)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple?style=for-the-badge&logo=bootstrap)
![SQLite](https://img.shields.io/badge/Database-SQLite-blue?style=for-the-badge&logo=sqlite)
![Git](https://img.shields.io/badge/Git-Version_Control-orange?style=for-the-badge&logo=git)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A web-based **Staff Leave Management System** developed using **Python** and **Django** that automates employee leave requests, approval workflows, and leave tracking while reducing manual administrative work.

</div>

---

# 📖 Overview

The **Staff Leave Management System (SLMS)** is designed to simplify and digitize leave management within an organization.

Traditional leave management involves paperwork, manual approvals, and maintaining physical records, which often leads to delays and errors. This project provides an automated solution where employees can apply for leave online, while administrators can efficiently review, approve, or reject requests.

The application provides secure authentication, employee management, leave history tracking, and dashboard analytics through a simple and user-friendly interface.

---

# 🚀 Features

## 👨‍💼 Employee Management

- Add new employees
- Update employee information
- Delete employee records
- View employee details
- Centralized employee database

---

## 📝 Leave Application

Employees can submit leave requests with:

- Leave Type
- Start Date
- End Date
- Number of Days
- Leave Reason

Supported Leave Types:

- Casual Leave
- Sick Leave
- Earned Leave

---

## ✅ Leave Approval Workflow

Administrator can:

- View all leave requests
- Approve requests
- Reject requests
- Track pending requests

Leave Status:

- Pending
- Approved
- Rejected

---

## 📊 Dashboard

The dashboard provides an overview of:

- Total Employees
- Total Leave Requests
- Pending Leaves
- Approved Leaves
- Rejected Leaves

---

## 📜 Leave History

Employees can view

- Previous leave applications
- Current leave requests
- Leave status
- Approval history

---

## 🔒 Authentication & Authorization

Secure login system using Django Authentication.

Supports different user roles:

### Employee

- Login
- Apply Leave
- View Leave History
- Check Leave Status

### Administrator

- Manage Employees
- Review Leave Requests
- Approve Leave
- Reject Leave
- View Dashboard

---

# 🛠 Technology Stack

## Backend

- Python
- Django

## Frontend

- HTML5
- CSS3
- Bootstrap
- JavaScript

## Database

- SQLite

*(Can be configured for MySQL with minimal changes.)*

## Development Tools

- VS Code
- Git
- GitHub

---

# 🏗 System Architecture

```
                 Employee
                    │
                    │ Login
                    ▼
         +-----------------------+
         | Django Authentication |
         +-----------+-----------+
                     │
                     ▼
          Apply Leave Request
                     │
                     ▼
         +-----------------------+
         |    Django Backend     |
         +-----------+-----------+
                     │
                     ▼
              SQLite Database
                     │
                     ▼
          Admin Reviews Request
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
      Approve               Reject
          │                     │
          └──────────┬──────────┘
                     ▼
          Employee Views Status
```

---

# 📂 Project Structure

```
SLMSS_project/
│
├── accounts/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   └── tests.py
│
├── leave/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   └── tests.py
│
├── SLMS_Project/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── manage.py
├── db.sqlite3
├── requirements.txt
└── README.md
```

---

# ⚙ Installation

## 1. Clone the repository

```bash
git clone https://github.com/yourusername/staff-leave-management.git
```

---

## 2. Navigate to the project

```bash
cd staff-leave-management
```

---

## 3. Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 5. Apply Database Migrations

```bash
python manage.py makemigrations

python manage.py migrate
```

---

## 6. Create Admin User

```bash
python manage.py createsuperuser
```

Enter

- Username
- Email
- Password

---

## 7. Start Development Server

```bash
python manage.py runserver
```

---

## 8. Open the Browser

Home

```
http://127.0.0.1:8000/
```

Admin Panel

```
http://127.0.0.1:8000/admin/
```

---

# 🗄 Database

The application currently uses **SQLite** as the default database.

Database file:

```
db.sqlite3
```

To use MySQL, update the `DATABASES` configuration in `settings.py`.

---

# 👥 User Roles

## Employee

✔ Login

✔ Apply Leave

✔ View Leave History

✔ Check Leave Status

---

## Administrator

✔ Login

✔ Manage Employees

✔ Approve Leave Requests

✔ Reject Leave Requests

✔ Dashboard Access

✔ View Employee Details

---

# 🔄 Application Workflow

```
Employee Login
      │
      ▼
Apply Leave
      │
      ▼
Leave Request Saved
      │
      ▼
Admin Reviews Request
      │
 ┌────┴─────┐
 ▼          ▼
Approve   Reject
 │          │
 └────┬─────┘
      ▼
Employee Checks Status
```

---

# 📸 Screenshots

Add your project screenshots here.

Example folder:

```
screenshots/

login.png

dashboard.png

employee-list.png

apply-leave.png

leave-history.png

admin-panel.png
```

Then include them like:

```markdown
## Dashboard

![Dashboard](screenshots/dashboard.png)

## Apply Leave

![Apply Leave](screenshots/apply-leave.png)
```

---

# 🌟 Advantages

- Eliminates manual paperwork
- Faster leave approval process
- Reduces administrative workload
- Secure authentication
- Easy leave tracking
- Improved transparency
- Better employee record management
- User-friendly interface
- Centralized leave database
- Reduced human errors

---

# 🎯 Project Objectives

- Automate leave management
- Improve approval efficiency
- Maintain centralized records
- Reduce paperwork
- Increase transparency
- Improve organizational productivity

---

# 📚 Learning Outcomes

This project helped in understanding:

- Django Framework
- Python Programming
- Django ORM
- CRUD Operations
- Authentication & Authorization
- URL Routing
- Django Templates
- Bootstrap Integration
- Form Validation
- Database Design
- Model-View-Template (MVT)
- Git Version Control

---

# 🚀 Future Enhancements

- Email Notifications
- SMS Alerts
- Leave Balance Calculation
- Public Holiday Management
- Department Management
- Attendance Integration
- Multi-Level Leave Approval
- PDF Leave Reports
- REST API
- Mobile Responsive Dashboard
- Calendar Integration
- Employee Profile Photos

---

# 🤝 Contributing

Contributions are welcome!

### Steps

1. Fork this repository

2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Added new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Create a Pull Request

---

# 📝 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.

---

# 👨‍💻 Author

## Vinay Kumar

**Frontend Developer | Python & Django Developer**

- 🌐 GitHub: https://github.com/yourusername
- 💼 LinkedIn: https://linkedin.com/in/yourprofile
- 📧 Email: your-email@example.com

---

# ❤️ Acknowledgements

Special thanks to the Django community and open-source contributors whose documentation and tools made this project possible.

---

# 📌 Resume Description

**Developed a Staff Leave Management System using Python and Django that automates employee leave applications, approval workflows, employee management, secure authentication, and dashboard analytics, improving organizational efficiency while reducing manual administrative work.**

---

# ⭐ Show Your Support

If you found this project useful,

⭐ Star this repository

🍴 Fork it

🛠 Contribute to it

Share it with others!

---

<div align="center">

## Thank You for Visiting!

Made with ❤️ using **Python**, **Django**, and **Bootstrap**

</div>
