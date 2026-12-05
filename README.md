# Skill Swap

Skill Swap is a full-stack prototype for peer-to-peer skill exchanges. The app, called **SkillSync** in the interface, lets people list what they can teach, find offers that match what they want to learn, and propose a swap session.

## What you can explore

- **Skill discovery.** Add skills to your offers and wishlist. The frontend ranks people using the overlap between their offers and your wishlist.
- **Swap requests.** Propose a session and track the request as its status changes.
- **Calendar and reviews.** See sessions in a calendar view and leave feedback after a completed swap.

This prototype is intended for local use with fictional accounts and disposable passwords. Public deployment requires password hashing and server-side authorization for account and swap actions.

## Project structure

| Directory | Stack and responsibility |
| --- | --- |
| [frontend/](frontend/) | React, JavaScript, and Vite for skill discovery and swap management |
| [backend/](backend/) | Flask API and parameterized PostgreSQL queries using psycopg2 |

The frontend calls the backend through [api.js](frontend/src/api.js). The routes in [app.py](backend/app.py) cover skills, offers, wants, requests, calendar entries, and reviews.

## Local development

Use Python 3, an up-to-date Node.js 22 release with npm, and a local PostgreSQL database. The API requires a database with the application's schema already loaded. The public source does not include schema migrations or seed data. The database tables used by the API include `users`, `skills`, `user_offers`, `user_wants`, `swap_requests`, and `reviews`.

### Start the API

From the repository root, open the backend and create a virtual environment.

```sh
cd backend
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in PowerShell. Install the dependencies.

```sh
python -m pip install -r requirements.txt
```

Set `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` in the terminal environment using the credentials for your local development database. Then start Flask.

```sh
python app.py
```

Open [the API root](http://127.0.0.1:5000/) to check that Flask is responding. Database-backed features require the schema described above.

### Start the frontend

In your local copy of [frontend/src/api.js](frontend/src/api.js), set `API_URL` to `http://127.0.0.1:5000` before trying the sign-up and swap workflows. In a second terminal at the repository root, run the following commands.

```sh
cd frontend
npm ci
npm run dev
```

Open the URL shown by Vite. The app uses the `/Skill-Swap/` base path. You can also run `npm run lint` and `npm run build` from `frontend/`.

## Next steps

- Add reproducible database migrations and demo data.
- Hash passwords and enforce authorization on the server.
- Move the API base URL to environment configuration and add a test for the swap request flow.
