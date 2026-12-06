# Deployment Readiness

## Local full-stack verification

```bash
docker compose up --build
docker compose ps
curl http://localhost:5180/health/ready
```

## Production configuration

The production compose file requires secrets from the environment:

```bash
export BOOKING_DATABASE_CONNECTION_STRING='Host=...;Port=5432;Database=appointment_booking;Username=...;Password=...'
export BOOKING_JWT_SIGNING_KEY='use-a-long-random-secret-at-least-32-characters'
docker compose -f docker-compose.production.yml up --build -d
```

Do not enable `Database__ApplyMigrations` in production until migrations are generated and reviewed. Apply migrations as a separate deployment step.

Required platform capabilities:

- A managed PostgreSQL database
- Container hosting with environment-secret support
- HTTPS termination
- Health-check routing to `/health/ready`
- Centralized application logs

The application is provider-neutral. Choose a target such as Azure Container Apps, Render, Fly.io, Railway, or AWS before adding provider-specific deployment files.
