# Laravel Docker Project

A Laravel application running with Docker.

## Setup

1. **Start the application:**
   ```bash
   docker-compose up -d --build
   ```

2. **Open in browser:**
   ```
   http://localhost:8000
   ```

## What's Running

- **Laravel App** - PHP application
- **Nginx** - Web server (port 8000)
- **MySQL** - Database (port 3306)

## Basic Commands

```bash
# Start containers
docker-compose up -d

# Stop containers
docker-compose down

# View logs
docker-compose logs

# Run Laravel commands
docker-compose exec app php artisan migrate
docker-compose exec app php artisan tinker
```

## Database Info

- Host: `db`
- Database: `laravel`
- Username: `laravel`
- Password: `password`

## Files

- `docker-compose.yml` - Docker services
- `Dockerfile` - Laravel container setup
- `.env` - Environment settings

That's it! Simple Laravel with Docker setup.
