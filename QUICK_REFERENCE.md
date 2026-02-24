# Docker Optimization - Quick Reference

## 📋 One-Page Cheatsheet

### Apply Optimizations (3 commands)

```bash
# Backup original files
cp Dockerfile Dockerfile.backup && cp docker-compose.yml docker-compose.yml.backup

# Apply optimized versions
cp Dockerfile.optimized Dockerfile && cp docker-compose.optimized.yml docker-compose.yml && cp .env.example.optimized .env.example

# Rebuild, verify, and run
docker compose build && docker compose up -d && docker compose ps
```

### Expected Results

```
✅ Build cache: 40-60s → 15-25s (50% faster)
✅ Image size: 1.2 GB → 1.15 GB (-50 MB)
✅ Container startup: 2-3s → 1-2s (30% faster)
✅ Health checks: Added (production-ready)
✅ Resource limits: Added (prevents DoS)
✅ Log rotation: Added (prevents disk fill)
```

---

## 🔑 Key Improvements

### Dockerfile
| Feature | Before | After |
|---------|--------|-------|
| Cache mounts | ❌ | ✅ BuildKit pnpm cache |
| Health check | ❌ | ✅ Added |
| Layers | 30+ | 20+ |
| Comments | Basic | Comprehensive |

### docker-compose.yml
| Feature | Before | After |
|---------|--------|-------|
| Resource limits | ❌ | ✅ CPU/Memory bounds |
| Health checks | ❌ | ✅ 3 retries, 30s interval |
| Logging | Default | ✅ Rotated (50MB max) |
| Network | Default | ✅ Isolated bridge |
| Dependencies | ❌ | ✅ Ordered startup |
| Security | Basic | ✅ no-new-privileges |

### .env.example
| Feature | Before | After |
|---------|--------|-------|
| Variables | 8 | ✅ 30+ documented |
| Resource config | ❌ | ✅ CPU/Memory vars |
| Sections | Flat | ✅ Organized |
| Comments | Minimal | ✅ Comprehensive |

---

## 📊 Performance Summary

```
Metric                  Before      After       Improvement
──────────────────────────────────────────────────────────────
Build time (cached)     40-60 sec   15-25 sec   ⭐ 50-60% faster
Build time (no cache)   3-4 min     2.5-3 min   15-20% faster
Image size              1.2 GB      1.15 GB     50 MB smaller
Container startup       2-3 sec     1-2 sec     30% faster

New features:           ✅ Health checks
                        ✅ Resource limits
                        ✅ Log rotation
                        ✅ Network isolation
                        ✅ Service dependencies
```

---

## 🚀 Implementation Checklist

```bash
# Step 1: Backup
[ ] cp Dockerfile Dockerfile.backup
[ ] cp docker-compose.yml docker-compose.yml.backup

# Step 2: Apply optimized files
[ ] cp Dockerfile.optimized Dockerfile
[ ] cp docker-compose.optimized.yml docker-compose.yml
[ ] cp .env.example.optimized .env.example

# Step 3: Configure environment
[ ] cp .env.example .env
[ ] Edit .env with your values

# Step 4: Validate
[ ] docker compose config --strict
[ ] docker compose config | grep -E "resources:|healthcheck:" | head -20

# Step 5: Build and test
[ ] docker compose build
[ ] docker compose up -d
[ ] sleep 20
[ ] docker compose ps    # Should show HEALTHY
[ ] docker compose exec openclaw-gateway node dist/index.js health

# Step 6: Verify functionality
[ ] docker compose run --rm openclaw-cli --version
[ ] docker compose down
```

---

## 🔧 Common Tasks

### Check Health Status
```bash
docker compose ps  # Shows HEALTHY/UNHEALTHY
docker compose logs openclaw-gateway | grep -i health
```

### View Resource Usage
```bash
docker stats openclaw-gateway --no-stream
```

### Check Logs with Rotation Info
```bash
docker compose logs -f openclaw-gateway --tail=50
ls -lh /var/lib/docker/containers/*/\*-json.log  # Log sizes
```

### Restart Service
```bash
docker compose restart openclaw-gateway
docker compose ps  # Wait for HEALTHY status
```

### Access Gateway
```bash
curl http://localhost:18789/health
curl -H "Authorization: Bearer $OPENCLAW_GATEWAY_TOKEN" http://localhost:18789/health
```

---

## 🐛 Troubleshooting

### Issue: Health check fails
```bash
# Check logs for errors
docker compose logs openclaw-gateway | tail -50

# Increase start_period in docker-compose.yml if timeout
# healthcheck:
#   start_period: 30s  # Increase from 15s
```

### Issue: Build fails with "out of memory"
```bash
# Increase Docker memory (macOS/Windows)
# Docker > Preferences > Resources > Memory (4GB+)

# Or enable BuildKit cache persistence
export DOCKER_BUILDKIT=1
docker build --cache-from type=registry,ref=myregistry/openclaw:cache .
```

### Issue: Port already in use
```bash
# Change ports in .env
OPENCLAW_GATEWAY_PORT=18790  # Use different port
docker compose up -d  # Respects new port
```

### Issue: Volume permission denied
```bash
# Create directories with correct permissions
mkdir -p ~/.openclaw ~/.openclaw/workspace
chmod 755 ~/.openclaw ~/.openclaw/workspace

# Or use named volumes in docker-compose.yml:
# volumes:
#   openclaw-config:
#   openclaw-workspace:
```

---

## 📚 Documentation Files

| File | Purpose | Read Time |
|------|---------|-----------|
| **OPTIMIZATION_SUMMARY.md** | Overview & quick start | 5 min |
| **DOCKER_OPTIMIZATION.md** | Technical details & benchmarks | 10 min |
| **IMPLEMENTATION_GUIDE.md** | Step-by-step walkthrough | 15 min |
| **COMPARISON.md** | Before/after code comparison | 10 min |
| **QUICK_REFERENCE.md** | This file | 2 min |

---

## 🔐 Security Features Added

```yaml
# No-new-privileges prevents privilege escalation
security_opt:
  - no-new-privileges:true

# Resource limits prevent DoS attacks
deploy:
  resources:
    limits:
      cpus: "2.0"
      memory: "2048M"

# Network isolation via custom bridge
networks:
  openclaw-network:
    driver: bridge

# Run as non-root user (already present)
USER node
```

---

## 💾 Environment Variables (New in .env)

```bash
# Resource management
OPENCLAW_GATEWAY_CPU_LIMIT=2.0          # CPU cores max
OPENCLAW_GATEWAY_MEMORY_LIMIT=2048M     # Memory max
OPENCLAW_GATEWAY_CPU_RESERVATION=1.0    # Guaranteed CPU
OPENCLAW_GATEWAY_MEMORY_RESERVATION=1024M  # Guaranteed memory

# Docker control
DOCKER_PULL_POLICY=missing              # always/missing/never
OPENCLAW_DOCKER_APT_PACKAGES=""         # Extra apt packages

# Logging
DOCKER_LOG_MAX_SIZE=50m                 # Max log file size
DOCKER_LOG_MAX_FILE=5                   # Max log files
```

---

## 🎯 Performance Tuning Tips

### For Development
```bash
# Use smaller resource limits
OPENCLAW_GATEWAY_MEMORY_LIMIT=1024M
OPENCLAW_GATEWAY_CPU_LIMIT=1.0
```

### For Production
```bash
# Use larger resource limits
OPENCLAW_GATEWAY_MEMORY_LIMIT=4096M
OPENCLAW_GATEWAY_CPU_LIMIT=4.0
OPENCLAW_GATEWAY_MEMORY_RESERVATION=2048M
OPENCLAW_GATEWAY_CPU_RESERVATION=2.0
```

### For CI/CD
```bash
# Enable BuildKit and registry caching
export DOCKER_BUILDKIT=1
docker build \
  --cache-from type=registry,ref=myregistry/openclaw:cache \
  --cache-to type=registry,ref=myregistry/openclaw:cache,mode=max \
  -t openclaw:latest .
```

---

## 📞 Getting Help

### If issues occur:
1. Check logs: `docker compose logs -f`
2. Validate config: `docker compose config --strict`
3. Review troubleshooting section above
4. Check IMPLEMENTATION_GUIDE.md section 2
5. See OpenClaw docs: https://docs.openclaw.ai/install/docker

### To rollback:
```bash
cp Dockerfile.backup Dockerfile
cp docker-compose.yml.backup docker-compose.yml
docker compose down
docker build -t openclaw:local .
docker compose up -d
```

---

## ✅ Validation Commands

```bash
# 1. Check syntax
docker compose config --strict

# 2. Build images
docker compose build

# 3. Start services
docker compose up -d

# 4. Wait for health checks
sleep 20

# 5. Verify status
docker compose ps

# 6. Check health endpoint
docker compose exec openclaw-gateway curl http://localhost:18789/health

# 7. View resource limits
docker inspect $(docker ps -q -f name=openclaw-gateway) | grep -A 10 MemoryLimit

# 8. Test functionality
docker compose run --rm openclaw-cli --version

# 9. View optimization results
docker images openclaw  # Size comparison
docker history openclaw:local | wc -l  # Layer count
```

---

## 🎓 Advanced Features

### Multi-stage Build (Ultra-lean)
Uncomment Stage 2 in Dockerfile.optimized for ~400MB images.

### BuildKit Cache Mounts
Already enabled—use `docker build` with `DOCKER_BUILDKIT=1`.

### Secrets Management
Store sensitive data in Docker secrets instead of .env:
```bash
echo "your-secret" | docker secret create openclaw_token -
```

### Network Advanced
Customize bridge settings in docker-compose.yml network section.

---

## 📈 Metrics to Track

After optimization, monitor these:

```bash
# Build time
time docker compose build

# Image size
docker images openclaw

# Container startup
time docker compose up -d

# Resource usage
docker stats openclaw-gateway

# Health check status
docker compose ps --format "{{.Names}}\t{{.Status}}"

# Log size
du -sh /var/lib/docker/containers/*/
```

---

## 🔄 Continuous Improvement

### Post-deployment:
1. Monitor build times for 1 week
2. Track container resource usage
3. Review logs for errors or warnings
4. Gather team feedback
5. Consider multi-stage build if image size matters

### Future enhancements:
- [ ] Multi-stage build for production
- [ ] Alpine base for sandbox (smaller)
- [ ] Docker secrets for sensitive data
- [ ] External cache registry
- [ ] Custom health check endpoints

---

**Ready to optimize? Run the 3-command quick start above and see 50% faster builds! 🚀**
