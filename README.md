# 📋 Django Task Management

A Django project structure configured for modular task workflows, database-backed record handling, and standard Django application architecture.

[![Python: 3.x](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Framework-Django-092E20.svg?logo=django)](https://www.djangoproject.com/)
[![Database: SQLite](https://img.shields.io/badge/Database-SQLite-003B57.svg?logo=sqlite)](https://www.sqlite.org/)

---

## Overview

This repository demonstrates the configuration and baseline setup of a modular Django project (`task_management`) with an integrated application module (`tasks`). It provides the scaffolding for building task tracking systems, database migrations, and view routing.

---

## Tech Stack

- **Backend Framework**: Python 3, Django
- **Database**: SQLite 3

---

## Project Structure

```text
django-learning/
├── task_management/     # Project configuration, settings, WSGI/ASGI handlers
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── tasks/               # Core task management app module
│   ├── models.py
│   ├── views.py
│   └── admin.py
├── db.sqlite3           # Local SQLite database
├── manage.py            # Django CLI management utility
└── README.md            # Documentation
```

---

## Installation & Local Execution

### Prerequisites
- Python 3.9+
- `pip`

### 1. Clone the Repository
```bash
git clone https://github.com/sazzadhossainsakib13/django-learning.git
cd django-learning
```

### 2. Set Up Virtual Environment
```bash
# On Linux/macOS:
python3 -m venv venv
source venv/bin/activate

# On Windows:
python -m venv venv
venv\Scripts\activate
```

### 3. Install Django
```bash
pip install django
```

### 4. Run Migrations & Start Server
```bash
python manage.py migrate
python manage.py runserver
```

---

## Author

**Sazzad Hossain Sakib**  
- GitHub: [@sazzadhossainsakib13](https://github.com/sazzadhossainsakib13)
