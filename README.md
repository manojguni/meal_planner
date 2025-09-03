# Recipe Discovery & Meal Planner

Recipe discovery platform with meal planning, nutritional tracking, and social features. Built with Django, PostgreSQL, and Nuxt 3 TypeScript.

## Features
- Recipe database with search and filtering
- Meal planning and calendar integration
- Nutritional information and dietary restrictions
- User recipe collections and favorites
- Social features and recipe sharing
- Responsive Nuxt 3 TypeScript frontend
- Comprehensive Django backend
- PostgreSQL database with recipe data

## Tech Stack
- Backend: Django 4.2, PostgreSQL, Celery
- Frontend: Nuxt 3, TypeScript, Tailwind CSS
- Database: PostgreSQL with recipe models
- Background Jobs: Celery for meal planning
- Containerization: Docker, docker-compose

## Getting Started

### Prerequisites
- Docker and Docker Compose installed

### Setup
1. Copy environment template and edit values:
   ```bash
   cp .env.example .env
   ```
2. Build and start all services:
   ```bash
   docker compose up --build
   ```
3. Open the frontend at `http://localhost:3000` and API at `http://localhost:8000`.

### Local Development (without Docker)
- Backend:
  ```bash
  cd backend
  pip install -r requirements.txt
  python manage.py migrate
  python manage.py runserver
  ```
- Frontend:
  ```bash
  cd frontend
  npm install
  npm run dev
  ```

### Testing
```bash
cd backend
pytest
```

### Environment Variables
- `SECRET_KEY` - Django secret key
- `DEBUG` - Django debug mode
- `DATABASE_URL` - PostgreSQL connection string

### API Endpoints
- `GET /api/recipes/` - List recipes with filters
- `GET /api/recipes/{id}/` - Get recipe details
- `POST /api/recipes/` - Create new recipe
- `GET /api/meal-plans/` - User meal plans
- `POST /api/meal-plans/` - Create meal plan
- `GET /api/collections/` - User recipe collections
- `POST /api/collections/` - Create collection

### Recipe Features
- Search by ingredients, cuisine, dietary restrictions
- Nutritional information and serving sizes
- Step-by-step cooking instructions
- User ratings and reviews
- Recipe sharing and social features

### Meal Planning
- Weekly and monthly meal planning
- Shopping list generation
- Nutritional goal tracking
- Recipe recommendations based on preferences

## License
MIT
