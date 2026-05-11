# 🐳 VibeMusic Infrastructure

> Docker services cho VibeMusic — PostgreSQL 16 + Redis 7
>
> Cung cấp database và cache layer cho `vibemusic-api`

---

## Kiến trúc

```
vibemusic-infra/
├── docker-compose.yml          # Dev services (PostgreSQL + Redis)
├── docker-compose.prod.yml     # Production overrides (optional)
└── README.md                   # Bạn đang đọc file này

Services:
┌─────────────────────────────────────────────┐
│           Docker Compose Network            │
│                                             │
│  ┌──────────────────┐  ┌────────────────┐   │
│  │ vibemusic-postgres│  │ vibemusic-redis│   │
│  │ PostgreSQL 16     │  │ Redis 7        │   │
│  │ Port: 5432        │  │ Port: 6379     │   │
│  │ Volume: pg_data   │  │ Volume: redis  │   │
│  │ Healthcheck: ✅   │  │ Healthcheck: ✅│   │
│  └──────────────────┘  └────────────────┘   │
└─────────────────────────────────────────────┘
```

---

## Services

| Service | Image | Port | Container | Healthcheck |
|---------|-------|------|-----------|-------------|
| PostgreSQL | `postgres:16-alpine` | 5432 | `vibemusic-postgres` | `pg_isready` (10s) |
| Redis | `redis:7-alpine` | 6379 | `vibemusic-redis` | `redis-cli ping` (10s) |

### Chức năng từng service

**PostgreSQL 16** — Primary Database
- Lưu trữ toàn bộ data: users, tracks, playlists, history, AI data, social
- 32 Prisma models, 4 migrations
- JSONB support cho flexible data (taste vectors, events, backup)
- Connection string: `postgresql://vibemusic:vibemusic_dev_2026@localhost:5432/vibemusic`

**Redis 7** — Cache & Real-time
- Cache layer: stream URLs (3h), search (30min), discovery (6h)
- Session storage: playback sessions, AI DJ sessions
- Pub/Sub: WebSocket room synchronization
- Rate limiting data
- Connection: `redis://localhost:6379`

---

## Build & Run

### Prerequisites

- **Docker** ≥ 20.x
- **Docker Compose** ≥ 2.x

### Development (Local)

```bash
# 1. Start tất cả services
docker-compose up -d

# 2. Verify services
docker-compose ps
docker exec vibemusic-postgres pg_isready -U vibemusic
docker exec vibemusic-redis redis-cli ping
# Expected: "PONG"

# 3. Kiểm tra logs
docker-compose logs -f
```

### Production (Docker)

```bash
# Tạo file docker-compose.prod.yml
cat > docker-compose.prod.yml << 'EOF'
services:
  postgres:
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-change_me_in_production}
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 16G
    command: >
      postgres
      -c max_connections=200
      -c shared_buffers=4GB
      -c effective_cache_size=12GB
      -c work_mem=16MB
      -c maintenance_work_mem=1GB
  redis:
    command: >
      redis-server
      --maxmemory 4gb
      --maxmemory-policy allkeys-lru
      --requirepass ${REDIS_PASSWORD:-change_me_in_production}
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
EOF

# Run production
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

---

## Credentials

### Development

| Service | User | Password | Database |
|---------|------|----------|----------|
| PostgreSQL | `vibemusic` | `vibemusic_dev_2026` | `vibemusic` |
| Redis | — | — (no auth) | — |

### Production

| Service | Config |
|---------|--------|
| PostgreSQL | Set `POSTGRES_PASSWORD` env var |
| Redis | Set `REDIS_PASSWORD` env var + `--requirepass` |

---

## Commands Reference

### Lifecycle

```bash
# Start services
docker-compose up -d

# Stop (giữ data)
docker-compose stop

# Stop & remove containers (giữ volumes)
docker-compose down

# Stop & XÓA TOÀN BỘ DATA
docker-compose down -v
```

### Monitoring

```bash
# Status
docker-compose ps

# Logs (real-time)
docker-compose logs -f
docker-compose logs -f postgres
docker-compose logs -f redis

# Resource usage
docker stats vibemusic-postgres vibemusic-redis

# Disk usage
docker system df
```

### Database Access

```bash
# Connect psql
docker exec -it vibemusic-postgres psql -U vibemusic -d vibemusic

# List tables
docker exec vibemusic-postgres psql -U vibemusic -d vibemusic -c '\dt'

# Backup database
docker exec vibemusic-postgres pg_dump -U vibemusic vibemusic > backup.sql

# Restore database
docker exec -i vibemusic-postgres psql -U vibemusic vibemusic < backup.sql
```

### Redis Access

```bash
# Connect redis-cli
docker exec -it vibemusic-redis redis-cli

# Check memory
docker exec vibemusic-redis redis-cli info memory

# List all keys
docker exec vibemusic-redis redis-cli keys '*'

# Flush all cache
docker exec vibemusic-redis redis-cli flushall
```

---

## Data Persistence

| Volume | Mục đích | Dung lượng ước tính |
|--------|----------|---------------------|
| `vibemusic_postgres_data` | PostgreSQL data files | ~100MB–2GB |
| `vibemusic_redis_data` | Redis AOF persistence | ~50MB–500MB |

- Data **tồn tại** qua restart (`docker-compose stop/start`)
- Data **tồn tại** qua `docker-compose down`
- Data **bị XÓA** khi `docker-compose down -v`

---

## Port Conflicts

```bash
# Kiểm tra port đang bị chiếm
lsof -i :5432
lsof -i :6379

# Nếu conflict, đổi port trong docker-compose.yml:
# ports: "5433:5432"  → sửa DATABASE_URL trong vibemusic-api/.env
# ports: "6380:6379"  → sửa REDIS_PORT trong vibemusic-api/.env
```

---

## Troubleshooting

| Vấn đề | Giải pháp |
|--------|-----------|
| Container không start | `docker-compose logs <service>` → check error |
| Port already in use | `lsof -i :<port>` → kill process hoặc đổi port |
| Disk space full | `docker system prune -a` (⚠️ xóa images không dùng) |
| PostgreSQL slow | Check `docker stats`, tăng memory trong prod config |
| Redis memory full | Set `maxmemory-policy allkeys-lru` |
| Permission denied | `sudo` hoặc add user vào docker group |
| Data bị mất | Chỉ khi chạy `docker-compose down -v` |
