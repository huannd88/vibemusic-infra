# 🧪 VibeMusic Infrastructure — Test Plan

> Test Docker services (PostgreSQL + Redis) trước khi test API

---

## Phase 0: Infrastructure Verification — ✅ ALL PASS

> Tested: 2026-05-11 20:12 (UTC+7)

### 0.1 Docker Services (5 tests)

| # | Test | Command | Expected | Result |
|---|------|---------|----------|--------|
| 0.1.1 | Docker running | `docker info` | Docker daemon info | ✅ Docker 29.2.1 |
| 0.1.2 | Start services | `docker-compose up -d` | Creating containers | ✅ postgres + redis started |
| 0.1.3 | Services healthy | `docker-compose ps` | postgres + redis = Up (healthy) | ✅ Both healthy |
| 0.1.4 | PostgreSQL ready | `docker exec vibemusic-postgres pg_isready -U vibemusic` | accepting connections | ✅ accepting connections |
| 0.1.5 | Redis ready | `docker exec vibemusic-redis redis-cli ping` | PONG | ✅ PONG |

### 0.2 PostgreSQL (6 tests)

| # | Test | Command | Expected | Result |
|---|------|---------|----------|--------|
| 0.2.1 | Connect psql | `docker exec vibemusic-postgres psql -U vibemusic -d vibemusic -c 'SELECT 1'` | `1` | ✅ Returned 1 |
| 0.2.2 | Database exists | `docker exec vibemusic-postgres psql -U vibemusic -c '\l'` | `vibemusic` in list | ✅ Found |
| 0.2.3 | User permissions | `CREATE TABLE _test; DROP TABLE _test;` | Success | ✅ CREATE + DROP OK |
| 0.2.4 | Port accessible | `nc -z localhost 5432` | Connection OK | ✅ succeeded |
| 0.2.5 | Volume persists | Restart → check data | Data intact | ✅ Data survives restart |
| 0.2.6 | Connection string | `postgresql://vibemusic:vibemusic_dev_2026@localhost:5432/vibemusic` | Connects OK | ✅ connection_ok |

### 0.3 Redis (5 tests)

| # | Test | Command | Expected | Result |
|---|------|---------|----------|--------|
| 0.3.1 | Set/Get | `SET test "hello"` → `GET test` | `hello` | ✅ hello |
| 0.3.2 | Port accessible | `nc -z localhost 6379` | Connection OK | ✅ succeeded |
| 0.3.3 | Memory info | `redis-cli info memory` | Memory stats | ✅ 1.04M used |
| 0.3.4 | Volume persists | Restart → `GET test` | `hello` | ✅ Data survives restart |
| 0.3.5 | Cleanup | `DEL test` | `1` | ✅ Deleted |

### 0.4 Network & Integration (3 tests)

| # | Test | Command | Expected | Result |
|---|------|---------|----------|--------|
| 0.4.1 | Both services up | `docker-compose ps` | 2 services running | ✅ Both healthy |
| 0.4.2 | No port conflicts | `lsof -i :5432 && lsof -i :6379` | Only Docker processes | ✅ Only Docker |
| 0.4.3 | Logs clean | `docker-compose logs --tail=20` | No errors | ✅ No errors |

---

**Tổng: 19/19 tests ✅ PASS**

> Infrastructure sẵn sàng → chuyển sang test `vibemusic-api` Phase 1.
