# Interview Notes

Short notes in my own words: what I built, why, and how I would explain it.

## M1.2 - FastAPI app and health endpoint

**What I built:**
I built a small FastAPI application with a `/health` endpoint that returns `{"status": "ok"}`. The endpoint lives in its own router file, `main.py` creates the app and connects it, and an automated test checks that it works.

**What happens when a request reaches /health:**
The browser sends a GET request to /health. Uvicorn receives it and passes it to the FastAPI app. The app finds the Router that has this path, runs the function health(), and the result is sent back as JSON. The router is connected to the app by `app.include_router(...)` in `main.py`; without that line the app would not know the path and would return 404.

**Why an app factory (create_app) and a separate router file:**
`create_app()` is a function that builds a new app each time it is called. This lets every test get a clean app, and later lets me build the app with different settings, for example a test database. The router lives in its own file so that `main.py` stays small as I add more endpoints.

**How I tested it, and why I broke the test on purpose:**
I wrote a test that sends a request to `/health` and checks the status code and the response body. To make sure the test really works, I changed the expected status code to 201 and the test failed. This proved that the test can actually detect a problem.

**A limitation or trade-off:**
Right now `/health` only returns `ok`. It does not check the database, so it would say `ok` even if the database is down. I plan to add this after the schema is set up, and to add `last_collection_at` once data collection runs.