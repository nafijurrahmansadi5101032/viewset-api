# Django REST Framework Task API (ModelViewSet)

A clean, scalable RESTful API built with **Django** and **Django REST Framework (DRF)** using `ModelViewSet` and `DefaultRouter`. Designed to seamlessly integrate with modern frontend frameworks like **Next.js** and **React**.

## Features

- **Full CRUD Operations:** Create, Read, Update (Full & Partial), and Delete tasks via REST endpoints.
- **ViewSet & Router Architecture:** Concise and maintainable codebase utilizing `ModelViewSet` and `DefaultRouter`.
- **CORS Enabled:** Pre-configured with `django-cors-headers` for smooth cross-origin requests from `http://localhost:3000`.
- **Browsable API:** Interactive web interface provided by DRF for testing endpoints directly in the browser.

## Tech Stack

- **Backend:** Python 3, Django, Django REST Framework (DRF)
- **Database:** SQLite3 (Default development database)
- **CORS Handling:** `django-cors-headers`

## Project Structure

```text
django-viewset-api/
├── api/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py          # Task database model
│   ├── serializers.py     # TaskSerializer for JSON conversion
│   ├── urls.py            # DefaultRouter endpoint configuration
│   └── views.py           # TaskViewSet (ModelViewSet)
├── backend/
│   ├── settings.py        # Project & CORS settings
│   ├── urls.py            # Root URL routing
│   └── wsgi.py
├── manage.py
└── requirements.txt