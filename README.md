# Hardware Checkout System

A full-stack web app for sharing a limited pool of hardware across project teams. Create a project, add your team, and check units out or in. The app tracks what is on the shelf and what each project holds.

**Stack:** React 18, Vite, FastAPI, MongoDB, pytest

## Features

- **Accounts:** Sign up and log in with a user ID and password.
- **Projects:** Create a project, share its ID, and let teammates join.
- **Roles:** Owners remove members and delete projects. Members leave when they want.
- **Hardware:** Check units out and in per project, with availability shown for each set.
- **Dashboard:** See your projects and the shared inventory on one page.

## Architecture

<img width="1243" alt="Project architecture diagram" src="https://github.com/user-attachments/assets/176456af-e321-40f8-ace6-5ce3850c3915" />

The backend splits each request across four layers:

| Layer | Role |
|---|---|
| `controllers/` | HTTP endpoints and error responses |
| `services/` | Validation, permissions, and business rules |
| `dataservices/` | MongoDB reads and writes |
| `entities/` | Pydantic models |

Users, projects, and hardware live in three separate databases. Each has its own connection, so you move one to a different cluster by changing its URI.

**Concurrent checkouts:** Each checkout lowers availability with a conditional MongoDB update. The update only succeeds if enough units remain. Two people checking out at the same time never push the count below zero.

## Quick start

You need Python 3.10+, Node.js 20+, and a MongoDB instance (local or Atlas).

### 1. Clone the repo

```bash
git clone https://github.com/andrewchoi1110/hardware-checkout-system.git
cd hardware-checkout-system/hardware-checkout
```

### 2. Start the backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # Windows: copy .env.example .env
```

Set `MONGODB_URI` in `.env`, then run:

```bash
uvicorn main:app --reload
```

The API runs at http://localhost:8000. Swagger docs are at http://localhost:8000/docs.

### 3. Start the frontend

Open a second terminal in `hardware-checkout/`:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 and create an account.

## Configuration

Set these in `backend/.env`. Only `MONGODB_URI` is required.

| Variable | Default | Purpose |
|---|---|---|
| `MONGODB_URI` | none | Connection used by all three databases |
| `MONGODB_USERS_URI` | `MONGODB_URI` | Separate cluster for users |
| `MONGODB_PROJECTS_URI` | `MONGODB_URI` | Separate cluster for projects |
| `MONGODB_HARDWARE_URI` | `MONGODB_URI` | Separate cluster for hardware |
| `MONGODB_DB_NAME` | `hardware_checkout` | Users database name |
| `MONGODB_PROJECTS_DB_NAME` | `hardware_checkout_projects` | Projects database name |
| `MONGODB_HARDWARE_DB_NAME` | `hardware_checkout_hardware` | Hardware database name |
| `HWSET1_CAPACITY` | `100` | Units in HWSet1, read when the set is first created |
| `HWSET2_CAPACITY` | `100` | Units in HWSet2, read when the set is first created |

For the frontend, set `VITE_API_URL` if the backend is not at `http://localhost:8000`. The backend accepts browser requests from `http://localhost:5173` only. To use another origin, edit `allow_origins` in `backend/main.py`.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/users/signup` | Create an account |
| `POST` | `/users/login` | Log in |
| `POST` | `/projects` | Create a project |
| `POST` | `/projects/join` | Join a project by ID |
| `GET` | `/projects?userId=` | List your projects |
| `GET` | `/projects/{projectId}?userId=` | Get project details (members only) |
| `POST` | `/projects/{projectId}/leave` | Leave a project |
| `DELETE` | `/projects/{projectId}/members/{memberId}?userId=` | Remove a member (owner only) |
| `DELETE` | `/projects/{projectId}?userId=` | Delete a project (owner only) |
| `GET` | `/hardware` | List capacity and availability |
| `GET` | `/hardware/projects/{projectId}?userId=` | List units held by a project (members only) |
| `POST` | `/hardware/checkout` | Check units out (members only) |
| `POST` | `/hardware/checkin` | Check units in (members only) |

A project with hardware still checked out cannot be deleted.

## Tests

```bash
cd hardware-checkout/backend
pytest
```

The tests use an in-memory fake database, so you do not need MongoDB running.

## Project structure

```
hardware-checkout/
├── backend/
│   ├── controllers/
│   ├── services/
│   ├── dataservices/
│   ├── entities/
│   ├── utils/          # Password cipher
│   ├── tests/
│   ├── db.py           # MongoDB connections
│   └── main.py         # FastAPI entry point
└── frontend/
    └── src/
        ├── components/ # Pages and shared UI
        ├── api.js      # API client
        └── App.jsx     # Routes
```
