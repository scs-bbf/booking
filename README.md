# BioCyTiH instrument booking (starter)

## Run it on your computer (Python 3.10+)
    pip install -r requirements.txt
    export DEBUG=1          # Windows PowerShell: $env:DEBUG="1"
    python manage.py migrate
    python manage.py setup_labs
    python manage.py createsuperuser
    python manage.py runserver

Open http://127.0.0.1:8000. Add users, instruments and rates under /admin/.
Give operators and incharges "Staff status" and the "Lab staff" group.

## Put it on GitHub
Create an empty **private** repository. Then, in this folder:

    git init
    git add .
    git commit -m "Starter booking system"
    git branch -M main
    git remote add origin https://github.com/YOUR-NAME/biocytih-booking.git
    git push -u origin main

## Not built yet
Email alerts, GST and invoices, online payment, self sign-up, file upload for results, reports.

## Before real use
Needs a server with HTTPS, a WSGI server (e.g. gunicorn), static file serving,
secure cookie settings, SECRET_KEY, ALLOWED_HOSTS, DEBUG off and daily backups.
Move to PostgreSQL if usage grows. Overlap checks are done in the application.
Never commit the database or secrets.
