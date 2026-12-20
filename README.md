# Django CRM (Main)

A customer relationship management (CRM) demo built with Django — project `crm1` with an `accounts` app for users/customers and order/status tracking. This is the main-line copy of the Django CRM project (see also the `djangoCRM` repo).

## Tech

Python · Django (via Pipenv) · SQLite · HTML templates + static files

## Run locally

```bash
pipenv install
pipenv shell

python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

Optional: `python manage.py createsuperuser` for `/admin/`, and `python manage.py collectstatic` before deploying static files.

## Project structure

```
crm1/        Project settings and root URLs
accounts/    User/customer accounts and status pages
static/      Static assets (CSS/images)
db.sqlite3   Local SQLite database
manage.py    Django CLI entrypoint
```

## License

Personal project — all rights reserved.
