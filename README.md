# Job Board API

Django REST API for employer accounts and job listings, candidate profiles and resumes, job applications, notifications, and employer application reporting.

## Setup

Requires Python 3.12 or newer.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The default database is SQLite. Uploaded resumes are stored under `media/resumes/`. Resume uploads accept PDF, DOC, or DOCX files up to 5 MB. Configure `DJANGO_MEDIA_ROOT` and `DJANGO_DB_PATH` to change storage locations.

Set `DJANGO_SECRET_KEY` and `DJANGO_DEBUG=false` outside local development. Set `DJANGO_ALLOWED_HOSTS` to a comma-separated host list. Email notifications use Django's console email backend by default; set `DJANGO_EMAIL_BACKEND`, `DJANGO_EMAIL_HOST`, `DJANGO_EMAIL_PORT`, `DJANGO_EMAIL_HOST_USER`, `DJANGO_EMAIL_HOST_PASSWORD`, and `DJANGO_EMAIL_USE_TLS` to configure delivery.

## Authentication

Register with `POST /api/auth/register/` using `username`, `email`, `password`, and `role` (`candidate` or `employer`). Employer registration also requires `company_name`. Obtain a token with `POST /api/auth/token/` (`username` and `password`) and send it as `Authorization: Token <token>`. Django session authentication is also enabled for the browsable API.

## Endpoints

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| POST | `/api/auth/register/` | Public | Create candidate or employer account |
| POST | `/api/auth/token/` | Public | Obtain API token |
| GET | `/api/jobs/` | Public | Search active, unexpired jobs |
| POST | `/api/jobs/` | Employer | Post a job |
| GET/PATCH/PUT/DELETE | `/api/jobs/{id}/` | Public read; owner writes | View or manage a job |
| GET/POST | `/api/resumes/` | Candidate | List or upload resumes |
| GET/DELETE | `/api/resumes/{id}/` | Candidate owner | View or remove a resume |
| GET | `/api/resumes/{id}/download/` | Candidate owner or applicant's employer | Download a resume |
| GET/POST | `/api/applications/` | Authenticated / candidate | Track applications or apply |
| PATCH | `/api/applications/{id}/status/` | Owning employer | Update application status |
| GET | `/api/notifications/` | Authenticated | List the signed-in user's notifications |
| POST | `/api/notifications/{id}/read/` | Notification owner | Mark a notification read |
| GET | `/api/employer/statistics/` | Employer | Job and application counts |

Job search supports `search` (title, description, requirements, employer, category), partial `location`, `employment_type`, `is_remote`, `category`, `min_salary`, `max_salary`, `ordering`, and page-number pagination. Applications are unique per candidate/job pair. Employers can access applicant names, email addresses, locations, and attached resumes for their own jobs. Employers are notified when candidates apply; candidates are notified when employers change application status. Notifications are stored in-app and sent by email when the recipient has an email address.

The Django admin is available at `/admin/`.
