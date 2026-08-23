# Docker Practice

A simple Flask app containerized with Docker. Built as a hands-on practice project for learning core DevOps fundamentals — Docker builds, the image-vs-container distinction, container lifecycle, and Git/GitHub workflow.

## What it does

Runs a minimal Flask web server that returns "Hello from inside a container!" on the root route.

## Run it locally

```bash
docker build -t my-flask-app .
docker run -p 5000:5000 my-flask-app
```

Then visit `http://localhost:5000`

## What I learned

- Writing a Dockerfile (base images, layer caching, WORKDIR, EXPOSE)
- Difference between an image (blueprint) and a container (running instance)
- Container lifecycle: run, stop, start, rm
- Docker cleanup: prune containers/images, reading `docker system df`
- Git basics: init, add, commit, remote, push
