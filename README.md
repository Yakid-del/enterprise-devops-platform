# Enterprise DevOps Platform

A containerized Flask application demonstrating production-oriented Docker deployment, container security, health monitoring, service recovery, and Docker Compose orchestration.

## Project Overview

This project demonstrates how to package and deploy a web application using Docker and Docker Compose.

The deployment follows practical container engineering principles, including:

- Lightweight Python base image.
- Non-root container execution.
- Gunicorn production application server.
- Docker Compose service orchestration.
- Automated container health checks.
- Restart policies and recovery testing.
- Application endpoint verification.

## Architecture

```text
                 Client
                   |
                   | HTTP :5000
                   |
             Docker Host
                   |
             Port Mapping
              5000:5000
                   |
             Docker Compose
                   |
          Enterprise Application
                   |
             Gunicorn Server
               2 Workers
                   |
               Flask App
              /       \
             /         \
          Home        Health
           /            \
       HTTP 200        HTTP 200
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu 24.04 / WSL2 | Development environment |
| Docker | Application containerization |
| Docker Compose | Container orchestration |
| Python 3.12 | Application runtime |
| Flask | Web application framework |
| Gunicorn | Production WSGI server |
| Pytest | Application testing |
| Git / GitHub | Version control |

## Project Structure

```text
enterprise-devops-platform/
├── app/
│   └── app.py
├── tests/
│   └── test_app.py
├── .dockerignore
├── .gitignore
├── Dockerfile
├── compose.yaml
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

## Container Security

The Docker image incorporates several security practices:

- Runs the application as a dedicated non-root user (`app`).
- Uses a slim Python base image.
- Installs only production dependencies in the runtime image.
- Excludes unnecessary development files through `.dockerignore`.
- Uses Gunicorn instead of Flask's development server.

## Deployment

### Prerequisites

- Docker Engine or Docker Desktop.
- Docker Compose.
- Git.

### Clone the repository

```bash
git clone git@github.com:Yakid-del/enterprise-devops-platform.git
cd enterprise-devops-platform
```

### Build and deploy

```bash
docker compose up -d --build
```

### Check container status

```bash
docker compose ps
```

### View application logs

```bash
docker compose logs -f app
```

## Application Endpoints

| Endpoint | Description | Expected response |
|---|---|---|
| `/` | Application status | HTTP 200 |
| `/health` | Application health | HTTP 200 |

Test the application:

```bash
curl -i http://localhost:5000/
curl -i http://localhost:5000/health
```

## Health Monitoring

Docker Compose configures an automated health check against:

```text
http://127.0.0.1:5000/health
```

The health check uses Python's `urllib` module and checks the application at regular intervals.

Configuration:

- Interval: 30 seconds.
- Timeout: 5 seconds.
- Retries: 3.
- Start period: 10 seconds.

Inspect health status:

```bash
docker inspect enterprise-platform \
  --format '{{.State.Health.Status}}'
```

## Failure Recovery Testing

The container uses this restart policy:

```yaml
restart: unless-stopped
```

To simulate an unexpected application process failure:

```bash
docker exec enterprise-platform sh -c 'kill 1'
```

Check whether Docker restarted the container:

```bash
docker compose ps
```

Inspect the restart count:

```bash
docker inspect enterprise-platform \
  --format '{{.RestartCount}}'
```

Verify that the application recovered:

```bash
curl http://localhost:5000/health
```

### Recovery Test Results

The failure simulation was successful.

- Main Gunicorn process terminated.
- Docker detected the container exit.
- Restart policy initiated container recovery.
- Gunicorn started again with two workers.
- Container returned to healthy status.
- Health endpoint returned a successful response.

## Running Application Tests

Install development dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

Run the test suite:

```bash
python -m pytest -v
```

## Useful Docker Commands

```bash
# List running containers
docker ps

# View application logs
docker compose logs app

# Restart application
docker compose restart app

# Stop deployment
docker compose down

# Rebuild and redeploy
docker compose up -d --build

# Inspect image
docker image inspect enterprise-devops-platform:v1
```

## Engineering Skills Demonstrated

- Containerization of a Python web application.
- Docker image creation and management.
- Production application serving with Gunicorn.
- Non-root container security.
- Docker Compose deployment.
- Container health monitoring.
- Restart policies and failure recovery.
- Application testing and troubleshooting.
- Git-based project management.

## Future Improvements

- GitHub Actions CI/CD automation.
- Container vulnerability scanning.
- Image tagging and release management.
- Infrastructure provisioning with Terraform.
- Prometheus and Grafana monitoring.
- Kubernetes deployment.

## Project Status

**Completed:** Initial containerization, Docker Compose deployment, health monitoring, security configuration, and automatic recovery testing.

**Repository:** https://github.com/Yakid-del/enterprise-devops-platform
