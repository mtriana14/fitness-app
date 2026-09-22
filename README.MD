# HeraHealth - Backend API

HeraHealth is a coaching platform that connects fitness coaches with clients. This repository is the REST + WebSocket API powering it, built with **Python Flask**, **SQLAlchemy**, and **MySQL**. It handles authentication, coach discovery and onboarding, coach-client relationships, workout and meal planning, activity and progress tracking, billing, real-time chat, notifications, reviews, and admin/coach analytics.

The frontend client for this API lives in a separate repo — see [Related Repo](#related-repo).

---

## Tech Stack

- **Language:** Python 3.11
- **Framework:** Flask, with Flask-SocketIO for real-time WebSocket chat
- **ORM:** SQLAlchemy + Flask-Migrate (Alembic)
- **Database:** MySQL (via PyMySQL)
- **Authentication:** JWT (Flask-JWT-Extended) + Google OAuth (google-auth)
- **Password Hashing:** Bcrypt
- **API Docs:** Swagger UI via Flasgger
- **Testing:** pytest
- **Deployment:** Railway (gunicorn + eventlet)

---

## Features

- **Auth & Account** — register/login, Google OAuth sign-in, password reset (forgot + change), account deactivation/reactivation, profile photo upload
- **Coach Discovery & Onboarding** — search coaches by name/specialty, coach application flow with admin approval/rejection
- **Coach-Client Relationships** — client coaching requests, accept/decline, admin suspend/reactivate/disable coaches, client-initiated dismissal
- **Workout Planning** — full CRUD for workout plans, weekly calendar assignment, exercise database
- **Meal Planning** — full CRUD for meal plans with per-food macro tracking (calories, protein, carbs, fat)
- **Activity Logging** — strength, cardio, steps, and calorie logs with aggregated weekly/monthly/yearly stats
- **Progress Tracking** — daily progress entries (weight, workouts, goals), computed streaks and summaries, progress photo uploads
- **Fitness Goals** — CRUD for client goals with targets, units, deadlines, and status
- **Billing & Subscriptions** — subscribe to a coach, saved payment methods, billing history
- **Notifications** — per-user notification feed, read/unread state
- **Reviews** — client ratings and comments for coaches
- **Real-Time Chat** — WebSocket-based coach-client messaging via Flask-SocketIO
- **Daily Check-ins** — mood, energy, sleep, and soreness tracking
- **Coach Dashboard Analytics** — active clients, revenue trends, recent activity
- **Admin Reports** — active user metrics, signup tracking, role/status breakdowns, payment summaries
- **Public Endpoints** — platform stats, top-rated coaches, public exercise library

Full endpoint-level documentation is available via Swagger UI at `/apidocs` once the server is running.

---

## Project Structure

```
NEW-WORKOUT-APP-BACK-END-CS490-/
├── app/
│   ├── config/
│   │   └── db.py               # SQLAlchemy + Flask-Migrate setup
│   ├── middleware/
│   │   └── auth_middleware.py  # login_required, admin_required, coach_required, etc.
│   ├── controllers/            # Business logic (37 files)
│   ├── models/                 # SQLAlchemy models (22 files)
│   ├── routes/                 # Blueprint route definitions (33 files)
│   ├── seeders/                # Seed data scripts
│   └── __init__.py             # App factory: CORS, JWT, DB, Swagger, blueprints
├── tests/                      # pytest suite (21 files)
├── migrations/                 # Alembic migrations
├── static/uploads/             # Profile & progress photo uploads
├── .env
├── requirements.txt
├── Procfile                    # Railway deployment (gunicorn + eventlet)
└── run.py                      # Entry point
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- MySQL Server (local install, Docker, or any hosted instance)
- pip

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd NEW-WORKOUT-APP-BACK-END-CS490-
```

2. Create and activate virtual environment:
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create the `.env` file:
```env
FLASK_ENV=development
SECRET_KEY=your_secret_key
JWT_SECRET_KEY=your_jwt_secret_key
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=fitness_app
```

5. Create the database using the MySQL client of your choice:
```bash
mysql -u root -p -e "CREATE DATABASE fitness_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

6. Run migrations:
```bash
python -m flask db upgrade
```

7. Start the server:
```bash
python run.py
```

The API will be running at `http://localhost:5000`

---

## Database Models

22 SQLAlchemy models back the features above, including `User`, `Coach`, `CoachAvailability`, `ClientRequest`, `CoachRegistration`, `Exercise`, `WorkoutPlan`, `WorkoutExercise`, `WorkoutCalendar`, `MealPlan`, `MealPlanFood`, `ActivityLog`, `ProgressEntry`, `ProgressPhoto`, `FitnessGoal`, `Checkin`, `Payment`, `Subscription`, `SavedBilling`, `Hire`, `Review`, `Notification`, `Message`, and `MessageList`. See `app/models/` for the full schema.

---

## Seeder Data

The following test accounts are seeded automatically on first run:

| Name | Email | Password | Role |
|------|-------|----------|------|
| Admin User | admin@fitnessapp.com | password123 | admin |
| John Smith | john.coach@fitnessapp.com | password123 | coach |
| Sarah Johnson | sarah.coach@fitnessapp.com | password123 | coach |
| Mike Davis | mike.client@fitnessapp.com | password123 | client |
| Emily Brown | emily.client@fitnessapp.com | password123 | client |

---

## Testing

The test suite uses `pytest` against a dedicated `test_db` MySQL database, with fixtures and automatic cleanup between tests. It covers admin operations (exercises, coach registrations, coach management, payments/refunds), client operations (plans, progress, requests), coach operations (availability, management, registration), and core features (users, exercises, fitness goals, meal plans, notifications).

```bash
pytest
```

---

## Team

| Name | Contribution |
|------|--------------|
| Melani Triana | General full-stack backend contributor across most feature areas |
| Kevin Guzman | Backend infrastructure, coach/admin management, payments |
| Justin Santiago | Coach availability, client requests, admin exercises/registrations/management, payment dashboard, notifications |

---

## Related Repo

The frontend client for this API: [HeraHealth Frontend](https://github.com/mtriana14/workout-webapp-frontend)

---

## License

Built as a team capstone project.