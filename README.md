# Car Dealership Reviews

A full-stack web app where users browse car dealerships, filter them by state, read reviews and post their own. Each new review is classified as positive, neutral or negative.

Built as the capstone of the **IBM Full Stack Software Developer** Professional Certificate. It started from the course template, and I implemented and deployed the services myself.

```text
                       Kubernetes                          Docker
                ┌────────────────────────┐        ┌────────────────────────┐
  Users ──────▶ │  Django app (proxy)    │ ─────▶ │  Express API           │
                │  + React pages         │        │          │             │
                │          │             │        │          ▼             │
                │          ▼             │        │  MongoDB               │
                │  SQLite                │        │  Dealerships, Reviews  │
                │  User, CarMake,        │        └────────────────────────┘
                │  CarModel              │
                └───────────┬────────────┘
                            │                     IBM Code Engine
                            └───────────────────▶ Flask sentiment analyzer
```

| Service | Endpoints |
|---|---|
| Django | `get_cars/` · `get_dealers/` · `get_dealers/:state` · `dealer/:id` · `reviews/dealer/:id` · `add_review/` |
| Express | `GET /fetchDealers` · `GET /fetchDealer/:id` · `GET /fetchReviews` · `GET /fetchReviews/dealer/:id` · `POST /insertReview` |
| Flask | `GET /analyze/:text` |

## Features

- Sign up, log in and log out with Django session authentication
- A list of dealerships, with a filter by state
- A page for each dealer, showing its reviews and a sentiment icon for each review
- A form for logged-in users to post a review, with the car make, model and year
- A Django admin panel to manage car makes and models

## Architecture

| Service | Stack | Port | Role |
|---|---|---|---|
| Web app | Django, Gunicorn, React 18, React Router, HTML/CSS/Bootstrap | 8000 | Authentication, car models (ORM), proxy API to the other services, serves the React pages and the static Home / About / Contact pages |
| Dealers & reviews API | Node.js, Express, Mongoose | 3030 | REST API over MongoDB |
| Database | MongoDB | 27017 | Stores dealerships and reviews |
| Sentiment analyzer | Flask, NLTK VADER | 5050 | `GET /analyze/<text>` → `{"sentiment": "positive"}` |

Django calls the two other services over HTTP (`djangoapp/restapis.py`). Their addresses come from `server/djangoapp/.env`.

## Run locally

Requirements: Docker, Python 3.12, Node.js 18.

```bash
# 1. MongoDB + Express API
cd server/database
docker compose up --build -d

# 2. Sentiment analyzer
cd ../djangoapp/microservices
docker build -t sentiment .
docker run -d -p 5050:5000 sentiment

# 3. React frontend
cd ../../frontend
npm install
npm run build

# 4. Django
cd ..
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Create `server/djangoapp/.env`:

```
backend_url=http://localhost:3030
sentiment_analyzer_url=http://localhost:5050/
```

Open http://localhost:8000.

## Deployment

During the course the Django app ran on Kubernetes (image from `server/Dockerfile`, manifest `server/deployment.yaml`). The Express API and MongoDB ran in Docker, and the sentiment analyzer ran serverless on IBM Code Engine, all in an IBM Cloud lab environment. The lab environment no longer exists.
