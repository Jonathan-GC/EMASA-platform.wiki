Docker logs can be visualized either through the Docker Engine container information using the docker logs <container name> command, by Checking container information on Docker Desktop
```sh
docker logs –-follow <docker container name>
```
or by accessing the log files directly on the host system. On Linux Ubuntu, logs are located at
```sh
/var/lib/docker/containers/<container_id>/<container_id>-json.log
```

ℹ️ For further support please use contact table described in [Project Stakeholders](https://github.com/Jonathan-GC/IOT_EMASA/wiki/02.-Introduction#technical-project-stakeholders)

## Commom Errors

This section covers common errors and their solutions across all platform services.

## Contents

- [General Docker Issues](#general-docker-issues)
- [Service 1 - MongoDB Issues](#service-1---mongodb-issues)
- [Service 2 - Redis Issues](#service-2---redis-issues)
- [Service 3 - FastAPI Issues](#service-3---fastapi-issues)
- [Monitor Atlas (Django Backend) Issues](#monitor-atlas-django-backend-issues)
- [Monitor Venus (Frontend/Native App) Issues](#monitor-venus-frontendnative-app-issues)
- [Network & Connectivity Issues](#network--connectivity-issues)
- [Authentication & CSRF Issues](#authentication--csrf-issues)

---

## General Docker Issues

### Container not starting
**Symptom:** Container exits immediately or stays in "Restarting" state.

**Check logs:**
```bash
docker-compose -f docker-compose.yml logs -f <service-name>
docker logs <container-name>
```

**Possible causes & solutions:**

| Cause | Solution |
|-------|----------|
| Missing `.env` file | Ensure `.env` exists and is referenced in `docker-compose.yml` |
| Port already in use | Change port mapping or stop conflicting service: `netstat -ano \| findstr :<port>` |
| Volume permission issues | Reset volumes: `docker-compose down -v` then `docker-compose up -d` |
| Missing Docker network | Create network: `docker network create chirp-django-net` |

### Network not found
**Error:** `network chirp-django-net declared as external, but could not be found`

**Solution:**
```bash
docker network create chirp-django-net
```

### Container health check failing
**Check health status:**
```bash
docker inspect --format='{{json .State.Health}}' <container-name>
```

**Solution:** Review healthcheck command in docker-compose.yml and ensure the endpoint exists.

---

## Service 1 - MongoDB Issues

### Authentication failed
**Error:** `Error: Authentication failed`

**Possible causes:**
- Wrong username/password
- Wrong `--authenticationDatabase`
- User doesn't exist

**Solution:**
```bash
# Verify user exists
docker exec -it mongo_db mongosh --eval "db.getSiblingDB('admin').getUsers()"

# Test connection with correct auth DB (usually 'admin' for root user)
docker exec -it mongo_db mongosh -u <db-user> -p '<db-password>' --authenticationDatabase <db-name>
```

### Connection refused
**Error:** `couldn't connect to server localhost:<port>`

**Check container is running:**
```bash
docker ps --filter "name=mongo_db"
docker-compose -f docker-compose.yml ps mongo
```

**Check logs:**
```bash
docker logs mongo_db
```

### Database not found
**Symptom:** `show dbs` doesn't list your application database.

**Solution:** Database is created on first write. Run your app migrations/seeders or manually create:
```bash
docker exec -it mongo_db mongosh -u <db-user> -p '<db-password>' --authenticationDatabase <db-name> --eval "db.getSiblingDB('monitor_hermes_db').createCollection('init')"
```

---

## Service 2 - Redis Issues

### NOAUTH Authentication required
**Error:** `NOAUTH Authentication required`

**Solution:** Include password in redis-cli command:
```bash
docker exec -it redis_cache redis-cli -a '<redis-password>' PING
```

### WRONGPASS invalid username-password pair
**Error:** `WRONGPASS invalid username-password pair`

**Solution:** 
1. Check password in `.env` file (REDIS_PASSWORD)
2. Escape special characters properly
3. Restart container after password change:
```bash
docker-compose -f docker-compose.yml restart redis-hermes
```

### Connection refused to Redis
**Check container:**
```bash
docker ps --filter "name=redis_cache"
docker logs redis_cache
```

**Test connectivity:**
```bash
docker exec -it redis_cache redis-cli -a '<redis-password>' PING
# Expected: PONG
```

---

## Service 3 - FastAPI Issues

### WebSocket connection failed
**Error:** `WebSocket connection to 'ws://...' failed`

**Possible causes & solutions:**

| Cause | Solution |
|-------|----------|
| Wrong URL/port | Verify `VITE_WEBSOCKET_URL` in `.env` matches FastAPI host |
| Container not running | `docker-compose -f docker-compose.yml ps fastapi` |
| Nginx not proxying WS | Check `nginx.conf` has proper `Upgrade` headers |
| CORS blocking | Add origin to allowed origins in FastAPI |

**Test WebSocket:**
```bash
# Install websocat or wscat
websocat ws://localhost:5000/ws
# or
wscat -c ws://localhost:5000/ws
```

use docs endpoint:
```bash
curl -I http://localhost:5000/docs
```

### Internal Server Error (500)
**Check logs:**
```bash
docker logs fastapi_app --tail 100
docker-compose -f docker-compose.prod.yml logs -f fastapi
```

**Common causes:**
- MongoDB/Redis connection failed
- Missing environment variables
- Python dependency issues

---

## Monitor Atlas (Django Backend) Issues

### 403 Forbidden on login
**Error:** `Error Forbidden (403) Forbidden -token/`

**Cause:** CSRF protection blocking native app requests.

**Solution:** The `conditional_csrf_protect` decorator should be applied to token views. Verify in `users/views.py`:
```python
@method_decorator(conditional_csrf_protect, name='dispatch')
class CookieTokenObtainPairView(TokenObtainPairView):
    ...
```

### CORS errors
**Error:** `Access to XMLHttpRequest blocked by CORS policy`

**Solution:** Add origins to `.env`:
```bash
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://localhost:4173,http://mtr-online.com,capacitor://localhost,ionic://localhost
```

**Restart Django:**
```bash
docker-compose -f docker-compose.yml restart web
```

### Database migration errors
**Check migrations:**
```bash
docker exec -it django-backend python manage.py showmigrations --plan
docker exec -it django-backend python manage.py migrate --check
```

**Run migrations:**
```bash
docker exec -it django-backend python manage.py migrate
```

### Static files not loading
**Collect static files:**
```bash
docker exec -it django-backend python manage.py collectstatic --noinput
```

---

## Monitor Venus (Frontend/Native App) Issues

### App connecting to localhost instead of server
**Cause:** Wrong or missing environment variables in build.

**Solution:**
1. Verify `.env` has production URLs:
```bash
VITE_API_URL=http://mtr-online.com/api/
VITE_WEBSOCKET_URL=ws://mtr-online.com/ws
VITE_WS_NOTIFY_URL=ws://mtr-online.com/ws/notifications
```

2. Rebuild and sync:
```bash
npm run build:android
npx cap sync android
```

### Android app crashes on startup
**Check Android Studio Logcat** for errors.

**Common causes:**

| Cause | Solution |
|-------|----------|
| Missing network permissions | Verify `AndroidManifest.xml` has INTERNET permission |
| Cleartext HTTP blocked | Ensure `network_security_config.xml` allows your domain |
| Capacitor not synced | Run `npx cap sync android` |

### HTTP cleartext traffic blocked (Android 9+)
**Error:** `CLEARTEXT communication not permitted`

**Solution:** Verify `android/app/src/main/res/xml/network_security_config.xml`:
```xml
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">mtr-online.com</domain>
    </domain-config>
</network-security-config>
```

And reference in `AndroidManifest.xml`:
```xml
<application android:networkSecurityConfig="@xml/network_security_config" ...>
```

### WebSocket not connecting in native app
**Symptoms:** App works in browser but not on device.

**Checklist:**
1. ✅ Device has internet connectivity
2. ✅ Server is accessible from device network (not localhost)
3. ✅ `capacitor.config.json` has correct server settings
4. ✅ Network security config allows the domain
5. ✅ No firewall blocking the connection

**Debug using Chrome DevTools:**
```
chrome://inspect
```
Select your device and inspect the WebView console.

---

## Network & Connectivity Issues

### Cannot reach server from device
**Test server accessibility:**
```bash
# From host
curl -I http://mtr-online.com/api/

# From device (use browser or terminal app)
# Navigate to http://mtr-online.com/api/
```

**Check DNS resolution:**
```bash
nslookup mtr-online.com
ping mtr-online.com
```

### Nginx 502 Bad Gateway
**Cause:** Upstream service (Django/FastAPI) not responding.

**Check upstream containers:**
```bash
docker-compose -f docker-compose.yml ps
docker logs django-backend
docker logs fastapi_app
```

**Verify nginx upstream config:**
```nginx
upstream django {
    server django-backend:8000;
}
```

### Nginx 504 Gateway Timeout
**Cause:** Upstream service taking too long to respond.

**Solutions:**
1. Increase nginx timeout:
```nginx
proxy_read_timeout 300;
proxy_connect_timeout 300;
proxy_send_timeout 300;
```

2. Check if upstream service is overloaded or has slow database queries.

---

## Authentication & CSRF Issues

### Token refresh failing
**Error:** `401 Unauthorized` on token refresh

**Possible causes:**
- Refresh token expired
- Cookie not being sent (SameSite issues)
- Wrong endpoint URL

**Solution:** Verify cookie settings in Django:
```python
CSRF_COOKIE_SAMESITE = 'Lax'
SESSION_COOKIE_SAMESITE = 'Lax'
CSRF_COOKIE_SECURE = False  # True if using HTTPS
```

### Native app login not working
**Error:** `403 Forbidden` from native app only.

**Verify `conditional_csrf_protect` is detecting native app.** Check Django logs for:
```
🔓 Native app detected - CSRF exempt
```

If not appearing, verify User-Agent or headers being sent by Capacitor.

### JWT token invalid
**Error:** `Token is invalid or expired`

**Check:**
1. Token not expired (check `exp` claim)
2. Secret key matches between services
3. Clock sync between server and client

**Decode JWT to debug:**
```bash
# Online: jwt.io
# Or Python:
python -c "import jwt; print(jwt.decode('YOUR_TOKEN', options={'verify_signature': False}))"
```

---

## Quick Diagnostic Commands

### Check all containers status
```bash
docker-compose -f docker-compose.yml ps
```

### View all logs
```bash
docker-compose -f docker-compose.yml logs -f
```

### Restart all services
```bash
docker-compose -f docker-compose.yml restart
```

### Full rebuild
```bash
docker-compose -f docker-compose.yml down
docker-compose -f docker-compose.yml up -d --build
```

### Check network connectivity between containers
```bash
# From inside a container, ping another service
docker exec -it fastapi_app ping mongo_db
docker exec -it django-backend ping redis_cache
```

### List Docker networks
```bash
docker network ls
docker network inspect chirp-django-net

---

## Still Having Issues?

1. **Collect logs** from all services
2. **Check environment variables** are correctly set
3. **Verify network connectivity** between containers and from external clients
4. **Review recent changes** to configuration or code
5. **Check disk space** - Docker can fail silently when disk is full:
   ```bash
   docker system df
   df -h
   ```
6. **Prune unused Docker resources** if disk is low:
   ```bash
   docker system prune -a
   ```
