# Assignment 2: Dockerize a Flask App with CI Check

This repository contains a containerized Python Flask application along with a GitHub Actions workflow that automatically builds the Docker image on every push.

## Files Included
* `app.py`: Flask web application exposing `/` and `/health` endpoints on port `5000`.
* `requirements.txt`: Python dependencies (`flask`).
* `Dockerfile`: Container build instructions using `python:3.12-slim`.
* `.github/workflows/build.yml`: GitHub Actions CI workflow that builds the Docker image on push.

## How to Build and Run
```bash
docker build -t myapp .
docker run -d -p 5000:5000 myapp