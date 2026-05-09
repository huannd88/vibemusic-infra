# VibeMusic Infrastructure

> Docker services cho VibeMusic development & production.

## Services

| Service | Image | Port | Container |
|---------|-------|------|-----------|
| PostgreSQL | `postgres:16-alpine` | 5432 | `vibemusic-postgres` |
| Redis | `redis:7-alpine` | 6379 | `vibemusic-redis` |

## Quick Start

```bash
# Start all services
docker-compose up -d

# Verify
docker-compose ps
docker exec vibemusic-postgres pg_isready -U vibemusic
docker exec vibemusic-redis redis-cli ping
```

## Credentials (Dev)

| Service | User | Password | Database |
|---------|------|----------|----------|
| PostgreSQL | `vibemusic` | `vibemusic_dev_2026` | `vibemusic` |
| Redis | — | — | — |

**Connection strings:**
```
PostgreSQL: postgresql://vibemusic:vibemusic_dev_2026@localhost:5432/vibemusic
Redis:      redis://localhost:6379
```

## Commands

```bash
# Start
docker-compose up -d

# Stop (keep data)
docker-compose stop

# Stop & remove containers (keep volumes)
docker-compose down

# Stop & delete ALL data
docker-compose down -v

# View logs
docker-compose logs -f postgres
docker-compose logs -f redis

# Connect to PostgreSQL
docker exec -it vibemusic-postgres psql -U vibemusic -d vibemusic

# Connect to Redis
docker exec -it vibemusic-redis redis-cli

# Check disk usage
docker system df
```

## Data Persistence

| Volume | Mục đích |
|--------|----------|
| `vibemusic_postgres_data` | PostgreSQL data |
| `vibemusic_redis_data` | Redis persistence (AOF) |

Data tồn tại qua restart. Chỉ mất khi chạy `docker-compose down -v`.

## Port Conflicts

Nếu port 5432 hoặc 6379 đã bị chiếm:

```bash
# Check
lsof -i :5432
lsof -i :6379

# Đổi port trong docker-compose.yml
# ports: "5433:5432" → sửa DATABASE_URL trong vibemusic-api/.env
```

## Production

Tạo `docker-compose.prod.yml` override:
```yaml
services:
  postgres:
    environment:
      POSTGRES_PASSWORD: <strong-password>
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 16G
  redis:
    command: redis-server --maxmemory 4gb --maxmemory-policy allkeys-lru
```

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```
