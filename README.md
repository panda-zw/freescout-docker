# FreeScout Docker Setup

This repository contains a complete Docker setup for [FreeScout](https://freescout.net/), an open-source help desk and shared inbox built with Laravel.

## Quick Start

1. **Clone this repository:**
   ```bash
   git clone https://github.com/panda-zw/freescout-docker.git
   cd freescout-docker
   ```

2. **Start the application:**
   ```bash
   docker compose up -d
   ```

3. **Access FreeScout:**
   - Open your browser and go to: http://localhost:8080
   - Login with the default credentials:
     - **Email:** admin@example.com
     - **Password:** password

## What's Included

- **FreeScout Application** - Latest version via tiredofit/freescout Docker image
- **MariaDB Database** - Version 10.11 for data persistence
- **Persistent Storage** - Data is stored in local `data/` directory
- **Automatic Setup** - Database and admin user are created automatically

## Configuration

### Default Credentials
The application comes with default credentials configured in `.env.docker`:
- Admin Email: admin@example.com
- Admin Password: password
- Database Password: freescout123

### Changing Credentials (Recommended)
For production use, update the credentials in `.env.docker`:

```bash
# Edit the environment file
nano .env.docker

# Update these values:
ADMIN_EMAIL=your-email@domain.com
ADMIN_PASS=your-secure-password
DB_PASS=your-secure-db-password
```

After making changes, restart the containers:
```bash
docker compose down
docker compose up -d
```

## Data Persistence

All application data is stored in the `data/` directory:
- `data/mariadb/` - Database files
- `data/freescout/` - Application data (uploads, cache, etc.)
- `logs/` - Application logs

This ensures your data persists between container restarts and updates.

## Useful Commands

```bash
# View running containers
docker compose ps

# View application logs
docker compose logs freescout-app

# View database logs
docker compose logs freescout-db

# Stop the application
docker compose down

# Update to latest images
docker compose pull
docker compose up -d
```

## Ports

- **8080** - FreeScout web interface (http://localhost:8080)
- **3306** - MariaDB (internal only, not exposed to host)

## Requirements

- Docker
- Docker Compose v2.0+

## Troubleshooting

1. **Port 8080 already in use:**
   - Change the port in `docker-compose.yml`: `"8081:80"`

2. **Database connection issues:**
   - Ensure both containers are running: `docker compose ps`
   - Check logs: `docker compose logs`

3. **Permission issues:**
   - Ensure Docker has permission to create files in the current directory

## Support

For FreeScout-specific issues, visit:
- [FreeScout Documentation](https://freescout.net/docs/)
- [FreeScout GitHub](https://github.com/freescout-helpdesk/freescout)

For Docker image issues:
- [tiredofit/freescout Docker Hub](https://hub.docker.com/r/tiredofit/freescout)
