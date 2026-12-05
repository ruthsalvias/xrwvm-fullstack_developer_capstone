# Repository name: xrwvm-fullstack_developer_capstone

# Project name: Best Cars Dealership Review Portal

A full stack web application for **Best Cars Dealership**, a national car
retailer in the United States. The portal lets visitors browse every
dealership branch, filter branches by state, read customer reviews, and lets
signed-in users post their own review of a dealership.

## What the application does

- Lists all dealership branches and filters them by state.
- Shows the details of a single dealer together with its reviews.
- Classifies each review as positive, neutral or negative with a sentiment
  analyzer microservice.
- Lets a registered user sign up, sign in, post a review and sign out.
- Stores the car makes and models used in the review form in a Django model
  that is managed from the Django admin site.

## Architecture

| Component | Technology | Port |
|---|---|---|
| Web application and user authentication | Django | 8000 |
| User interface | React (single page app) | served by Django |
| Dealership and review data service | Node.js, Express, Mongoose | 3030 |
| Database | MongoDB | 27017 |
| Sentiment analyzer | Flask, NLTK VADER | 5050 |

The Django application is the front door. It serves the React bundle and the
static pages, keeps the user accounts in SQLite, and calls the Node service
for dealership and review data and the Flask service for sentiment.

## Repository layout

```
server/
  djangoapp/            Django application: models, views, REST clients
    microservices/      Flask sentiment analyzer
  djangoproj/           Django project settings and root URLs
  frontend/             React single page application
    static/             Home, About Us and Contact Us static pages
  database/             Node.js and MongoDB dealership service
.github/workflows/      GitHub Actions lint workflow
```

## Running it locally

```bash
# dealership service and database
cd server/database
docker compose up -d

# sentiment analyzer
cd server/djangoapp/microservices
pip install -r requirements.txt
flask run --host=0.0.0.0 --port=5050

# web application
cd server
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

The site is then available at `http://localhost:8000/`.

## Author

Ruth Angelica Manurung
