For a production-grade on-premise installation, you'll need to set up the infrastructure components manually.

### Prerequisites

- **Java 25** (to run the backend, unless you're using the native image executable)
- **Node.js 18+** (to build the frontend)
- **PostgreSQL** (Relational Database)
- **Redis** (For rate limiting and WebSocket pub/sub)
- **Nginx** (As a reverse proxy and static file server)

### 1. Build the Application

**Backend:**
Generate the optimized Quarkus JAR:
```bash
cd backend
./mvnw clean package -DskipTests
# The output will be in backend/target/quarkus-app/
```
... Or you can build the native executable:
```bash
cd backend
./mvnw clean package -DskipTests -Dnative -Dquarkus.native.container-build=true -Dquarkus.container-image.build=true
```
**Frontend:**
Build the production static assets:
```bash
cd frontend
npm install
echo "VITE_API_URL=https://<your-domain>" > .env.production
npm run build
# The static files will be in frontend/dist/
```

### 2. Configuration

Update your `backend/src/main/resources/application.yml` or set environment variables for:
- `DB_URL`, `DB_USER`, `DB_PASSWORD`
- `REDIS_HOSTS`
- `SSL_CERT_PATH` and `SSL_KEY_PATH`
- `JWT_PRIVATE_KEY` and `JWT_PUBLIC_KEY` paths

You can also check the wiki for configuration options.



### 3. Nginx Configuration

Create an Nginx server block to serve the frontend and proxy API/WebSocket requests to the backend:

```nginx
server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

    # Serve Frontend Static Files
    location / {
        root /var/www/resonant/frontend;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # Proxy Backend API & WebSockets
    location ~ ^/(api|q|ws) {
        proxy_pass https://localhost:8443;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 4. Running as a System Service

To ensure the backend starts automatically on boot, create a systemd service file at `/etc/systemd/system/resonant.service`:

```ini
[Unit]
Description=Resonant Backend
After=network.target postgresql.service redis.service

[Service]
User=resonant
WorkingDirectory=/opt/resonant/backend
ExecStart=/usr/bin/java -jar target/quarkus-app/quarkus-run.jar
# Or if you're using the native executable: target/resonant-backend-<version>-runner
Restart=on-failure
RestartSec=5


SuccessExitStatus=143
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start the service:
```bash
sudo systemctl enable resonant
sudo systemctl start resonant
```