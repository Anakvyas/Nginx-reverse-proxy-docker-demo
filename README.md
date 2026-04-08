# NGINX Reverse Proxy Demo

This project shows a simple NGINX setup in front of two Node.js backend apps using Docker Compose.

## Project Structure

- `compose.yaml` starts all containers
- `nginx.config` contains the NGINX reverse proxy and load-balancing config
- `backend1/` is the first Node.js app
- `backend2/` is the second Node.js app

## How It Works

- NGINX listens on port `80` inside the container
- Docker maps it to `localhost:8080`
- Requests to `http://localhost:8080` are forwarded to:
  - `app1:3000`
  - `app2:3001`
- NGINX uses the `upstream backend` block to balance requests between both apps

## Run The Project

```bash
docker compose up --build
```

Then open:

```bash
http://localhost:8080
```

Refresh a few times to see responses from both backend servers.

## Notes

- `app1` runs on port `3000`
- `app2` runs on port `3001`
- Service names in `compose.yaml` are used by NGINX as hostnames
- `.gitignore` helps avoid pushing `node_modules` and other local files to GitHub

