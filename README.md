
# Qanoony System

A web-based Power of Attorney (POA) management system built using **Flask**.  
The system helps legal offices manage clients, power of attorney records, users, reports, and activity logs in an organized and secure way.

---

## Features

- User authentication and role-based access
- Manage Power of Attorney records
- Client management
- Activity tracking and system logs
- Reports and statistics dashboard
- File uploads for documents
- Session management
- Notifications system
- User management (create, edit, change password)

---

## Tech Stack

- Python
- Flask
- Flask-SQLAlchemy
- Flask-Login
- SQLite (for development)
- HTML / CSS / Jinja2 Templates
- Bootstrap

---

## Project Structure

```

qanoony-system
│
├── app
│   ├── routes
│   ├── templates
│   ├── static
│   ├── models.py
│   └── utils.py
│
├── instance
│   └── qanoony.db
│
├── backups
├── run.py
├── config.py
├── seed_data.py
├── migrate_v2.py
├── backup.py
└── requirements.txt

```

---

## Installation

Clone the repository

```

git clone [https://github.com/yourusername/qanoony-system.git](https://github.com/yourusername/qanoony-system.git)

```

Navigate to the project folder

```

cd qanoony-system

```

Create virtual environment

```

python -m venv .venv

```

Activate environment

Windows:

```

.venv\Scripts\activate

```

Install dependencies

```

pip install -r requirements.txt

```

---

## Running the Application

Run the Flask server

```

python run.py

```

The application will be available at

```

[http://127.0.0.1:5000](http://127.0.0.1:5000)

```

---

## Default Admin Account

For testing purposes:

```

username: admin
password: Admin@2024

```

Make sure to change the password in production.

---

## Deployment

The application can be deployed using platforms such as:

- Render
- Railway
- VPS server

Example start command for production:

```

gunicorn run:app

```

---

## Notes

- SQLite is used for development.
- For production environments, it is recommended to use **PostgreSQL or MySQL**.
- Uploaded files are stored in the `app/static/uploads` directory.

---

## Author

Developed by **Hagar Amr**
Computer and Data Science Student
```

