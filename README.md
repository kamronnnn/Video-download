# Video-download

A Django REST Framework video file-handling API, built as part of a Python/Django learning course.

## About this project
`Video-download` is a backend API for managing video files. It was created as a course exercise ("10-dars UV") to practice Django REST Framework (DRF) with file uploads and API documentation (Swagger/Redoc). Preserved as part of my learning journey.

This project is not intended as a production product.

## Tech stack
- Python
- Django
- Django REST Framework (DRF)
- drf-yasg (Swagger / Redoc API docs)
- SQLite (development database)

## Models
- `Video` — video record (name, video file field)

## API documentation
Swagger UI and Redoc are configured (`/swagger/`, `/redoc/`, `/swagger<format>/`).

API routes are mounted under `api/v1/`.

## Getting started
The project code lives inside the `10-dars UV/project/` folder and includes sample video files in `media/video/`.

```bash
git clone https://github.com/kamronnnn/Video-download.git
cd Video-download
cd "10-dars UV/project"

python -m venv venv
source venv/bin/activate
pip install django djangorestframework drf-yasg
python manage.py migrate
python manage.py runserver
```

> Note: single-commit course snapshot; no `requirements.txt` or `.gitignore` included. Install dependencies manually.

---
*Learning project — part of a Python/Django backend progression. Original repository name preserved.*