# College CMS

A College Content Management System built using Flask and PostgreSQL. The project helps colleges manage faculty details, subjects, teaching workloads, faculty assignments and class timetables.

The application supports three user roles: Admin, Faculty and Student. It also supports importing data from Excel and CSV files.

## Tech Stack

**Frontend**
- HTML, CSS and JavaScript
- Bootstrap 5
- Jinja2
- Chart.js
- Font Awesome

**Backend**
- Python and Flask
- Flask-SQLAlchemy
- Flask-Login
- Flask-WTF

**Database**
- PostgreSQL
- SQLAlchemy ORM

## Project Structure

```text
├── app.py              # Flask application setup
├── main.py             # Application entry point
├── models.py           # Database models
├── forms.py            # Form definitions and validation
├── routes.py           # Application routes
├── utils.py            # Helper functions
├── templates/          # Jinja2 HTML templates
├── static/             # CSS and JavaScript files
└── uploads/            # Uploaded files
```

## Features

### User Management
- Login and logout with password hashing.
- Role-based access for Admin, Faculty and Student.
- Faculty profiles with department and designation details.

### Faculty Management
- Add, view, update and delete faculty records.
- Manage employee IDs and departments.
- Track teaching workloads based on faculty designation.

| Designation | Workload Limit |
|---|---:|
| Assistant Professor | 18 hours |
| Associate Professor | 16 hours |
| Professor | 14 hours |

### Subject Management
- Add and manage subjects by department and semester.
- Configure lecture, tutorial and practical hours.
- Classify subjects as regular or elective.

### Faculty Assignment
- Assign subjects to faculty members.
- Manage division-wise assignments.
- Validate workload limits before creating assignments.
- Track assigned teaching hours.

### Timetable Management
- Create and manage class schedules.
- Check faculty availability.
- Detect scheduling conflicts.
- Filter timetables by semester and division.

### Excel Import
- Import data from XLSX, XLS and CSV files.
- Preview data and map columns before importing.
- Validate records and handle import errors.
- Track previous imports.

## Environment Variables

Configure the following environment variables before running the application.

| Variable | Description |
|---|---|
| `SESSION_SECRET` | Secret key used for Flask sessions |
| `DATABASE_URL` | PostgreSQL connection string |
| `UPLOAD_FOLDER` | Directory for uploaded files |
| `MAX_CONTENT_LENGTH` | Maximum allowed upload size (16 MB) |

Do not commit database credentials or secret keys to the repository.

## Requirements

- Python 3.8 or later
- PostgreSQL
- Access to a PostgreSQL database
- Write permissions for the uploads directory

## Running the Project

1. Clone the repository.
2. Install the required Python packages.
3. Configure the environment variables.
4. Start the Flask application using the project entry point.

## How It Works

**Faculty assignment:** The admin selects a faculty member, subject and division. The system checks the faculty member's workload before saving the assignment.

**Timetable creation:** The admin selects the subject, faculty member, day and time slot. The system checks for conflicts before saving the schedule.

**Data import:** The user uploads a file, maps the columns and previews the records. Valid records are then imported into the database.

## Deployment Notes

- Configure PostgreSQL before starting the application.
- Use environment variables for database credentials and session secrets.
- Configure `ProxyFix` appropriately when running behind a trusted reverse proxy.
- Uploaded filenames are sanitized and file size limits are applied.

## Changelog

### June 28, 2025
- Initial project setup.
