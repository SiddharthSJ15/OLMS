# OLMS

An online learning platform with separate dashboards for teachers and students. I built it as my main MCA project.

## What it does

**Teachers** can:

- Create courses with video chapters and study materials
- See who has enrolled
- Give assignments and quizzes, and view quiz results

**Students** can:

- Browse, search and enrol in courses
- Save favourites, and rate and review courses
- Do assignments, take quizzes and get notifications

## Built with

- **Frontend:** React, React Router, Axios, Bootstrap
- **Backend:** Django 5, Django REST Framework
- **Database:** SQLite by default, with a MySQL option commented out in the settings

## Running it

You need Python 3.10 or newer, and Node.js.

Backend, from the project root:

```bash
pip install "django==5.0.*" djangorestframework django-cors-headers pillow
cd lms_api
python manage.py migrate
python manage.py runserver
```

Frontend, in a second terminal:

```bash
cd lms_frontend/lms_frontend
npm install
npm start
```

The site opens at http://localhost:3000 and expects the API at http://127.0.0.1:8000.

The database starts empty. To add course categories, create an admin with `python manage.py createsuperuser` and use http://127.0.0.1:8000/admin.

Set `DJANGO_SECRET_KEY` to keep a fixed secret key. Without it, a new one is made each time the server starts.

## Known limits

This is a student project and isn't ready for production. Passwords are stored as plain text, and the API doesn't check who is making a request.
