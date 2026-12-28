# TaskFlow

A personal task manager built with FastAPI and MySQL. Each user can organise work by priority, deadline and status.

## Try the workflow

1. Register, sign in and create a high-priority task with a deadline.
2. Change its status and filter the list from the sidebar. The dashboard shows task counts and highlights approaching and overdue deadlines.
3. Sign in with another local test account to see a separate task list.

## How it works

| Component | Implementation |
| --- | --- |
| [User accounts](app/routers/users.py) | Registration and login with bcrypt password hashing and JWT authentication. |
| [Task API](app/routers/tasks.py) | SQLAlchemy queries scope reads, updates and deletes to the signed-in user. New tasks inherit that user's ID. |
| [Web interface](app/main.py) | FastAPI serves Jinja2 templates with Bootstrap 5 and exposes a health endpoint. |
| [Local services](docker-compose.yml) | Docker Compose runs the web application and MySQL 8. |

## Run locally

With Git and Docker Compose installed, run the following in a terminal.

```sh
git clone https://github.com/Praneet57/Taskman.git
cd Taskman
docker compose up --build
```

Once MySQL and the web application are ready, open the [dashboard](http://localhost:8000/), [API documentation](http://localhost:8000/docs) or [health check](http://localhost:8000/health).

Use test data with the local configuration. To stop the services, run `docker compose down` from the project directory.
