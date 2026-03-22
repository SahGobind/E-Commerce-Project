# ECOMMERCE Project

Full-stack ecommerce app with:
- Backend: Django + Django REST Framework + JWT auth
- Frontend: React + Vite
- Database: PostgreSQL

## Project Structure

- backend/: Django API server
- frontend/: React client app

## Features

- User signup and login (JWT)
- Product listing and product details
- Categories API
- Cart management (add, remove, update quantity)
- Order creation from cart
- Product image/media support

## Prerequisites

Install these before running the project:
- Python 3.10+
- Node.js 18+
- npm
- PostgreSQL

## Backend Setup (Django)

1. Go to backend folder:

   cd backend

2. Create and activate virtual environment:

   Windows (PowerShell):
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1

   macOS/Linux:
   python -m venv .venv
   source .venv/bin/activate

3. Install dependencies:

   pip install django djangorestframework djangorestframework-simplejwt psycopg2-binary python-dotenv django-cors-headers pillow

4. Create backend/.env file:

   DBUSER=your_db_user
   DB_PA_NAME=your_db_name
   DB_SSWORD=your_db_password
   DB_HOST=localhost
   DB_PORT=5432

5. Run migrations:

   python manage.py migrate

6. (Optional) Create admin user:

   python manage.py createsuperuser

7. Start backend server:

   python manage.py runserver

Backend runs at:
- http://127.0.0.1:8000

## Frontend Setup (React + Vite)

1. Open a new terminal and go to frontend folder:

   cd frontend

2. Install dependencies:

   npm install

3. Create frontend/.env file:

   VITE_DJANGO_BASE_URL=http://127.0.0.1:8000

4. Start frontend dev server:

   npm run dev

Frontend runs at:
- http://127.0.0.1:5173

## API Base URL

All API routes are served under:
- /api/

Main endpoints:
- POST /api/register/
- POST /api/token/
- POST /api/token/refresh/
- GET /api/products/
- GET /api/products/<id>/
- GET /api/categories/
- GET /api/cart/ (auth required)
- POST /api/cart/add/ (auth required)
- POST /api/cart/remove/ (auth required)
- POST /api/cart/update/ (auth required)
- POST /api/orders/create/ (auth required)

## Media Files

Product images are served from Django media path:
- /media/

## Common Run Flow

1. Start PostgreSQL
2. Start Django server from backend/
3. Start Vite server from frontend/
4. Open frontend URL in browser

## Notes

- JWT access and refresh tokens are stored in browser localStorage on login.
- If frontend cannot call backend, verify VITE_DJANGO_BASE_URL and backend CORS settings.
