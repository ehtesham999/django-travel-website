Django learning project

A simple Django project used for learning. It renders a travel-themed frontend and demonstrates a basic Django app with models, views, templates, and static/media configuration.

## What this project uses

- Python 3.13 (works with Python 3.11+ as well)
- Django 5.2.5
- PostgreSQL (configured in `Project/settings.py`)
- Pillow (for `ImageField` uploads)
- Static files
  - Source: `static/`
  - Collected (STATIC_ROOT): `assets/` (via `collectstatic`)
- Media uploads: `media/`
- Templates: `templates/`
- App: `travello`
  - Model: `Destination(name, desc, price, img, offer)`
  - View: `index` rendering `templates/index.html`


1) Create and activate a virtual environment (Windows PowerShell):


2) Install dependencies:

python -m pip install -r requirements.txt

3) Ensure PostgreSQL is running and set credentials in `Project/settings.py` 

4) Run migrations and start the server:

python manage.py migrate

