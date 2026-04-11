### Notice
If you are running the project locally, you should definitely either generate your own certificates with the provided scripts (`generate-keys.sh` for Linux or `generate-keys.ps1` for Windows) or use something like [Let's encrypt](https://letsencrypt.org/). The certificates bundled with the release are for testing only! 

Additionally, the app is bundled with a pre-configured [application.yaml](https://github.com/Mr-357/Resonant/blob/main/backend/src/main/resources/application.yml), but this file should also be modified or at the very least, you should change the default credentials. 

### Environment variables

If you do not wish to provide you own `application.yaml` you should set up these environment variables:
```
DB_PASSWORD : your postgresql database password
DB_URL: your postgresql database URL in the form of jdbc:postgresql://<domain>/<database>
DB_USER: your postgresql database username
APP_ENCRYPTION_BLIND_INDEX_KEY: encryption key for the database blind index
APP_ENCRYPTION_KEY: encryption key for personal data in the database
```
### application.yaml breakdown


#### 1. Database Configuration

Resonant supports both SQLite (for simple, single-file deployments) and PostgreSQL (for production-grade scalability).

| Property | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `quarkus.datasource.db-kind` | `QUARKUS_DATASOURCE_DB_KIND` | `postgresql` | Set to `sqlite` or `postgresql`. |
| `quarkus.datasource.jdbc.url` | `DB_URL` | `jdbc:postgresql://localhost:5432/resonant` | The connection string for your database. |
| `quarkus.datasource.username` | `DB_USER` | `resonant` | Database user (PostgreSQL only). |
| `quarkus.datasource.password` | `DB_PASSWORD` | `resonant` | Database password (PostgreSQL only). |

#### 2. Networking & SSL

By default, the backend redirects insecure requests to HTTPS.

| Property | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `quarkus.http.port` | `HTTP_PORT` | `8080` | The port for standard HTTP traffic. |
| `quarkus.http.ssl-port` | `HTTPS_PORT` | `8443` | The port for secure HTTPS traffic. |
| `quarkus.http.ssl.certificate.files` | `SSL_CERT_PATH` | `certs/server.crt` | Path to your SSL certificate. |
| `quarkus.http.ssl.certificate.key-files` | `SSL_KEY_PATH` | `certs/server.key` | Path to your SSL private key. |

#### 3. Security & Authentication (JWT)

Resonant uses JSON Web Tokens (JWT) for authentication. You **must** generate your own RSA key pair for a secure deployment.

| Property | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `mp.jwt.verify.publickey.location` | `JWT_PUBLIC_KEY` | `keys/publicKey.pem` | Path to the RSA Public Key. |
| `smallrye.jwt.sign.key.location` | `JWT_PRIVATE_KEY` | `keys/privateKey.pem` | Path to the RSA Private Key. |
| `mp.jwt.verify.issuer` | N/A | `resonant-app` | The 'iss' claim expected in tokens. |
| `app.jwt.expiry-seconds` | N/A | `3600` | How long a user stays logged in (1 hour). |

#### 4. Privacy & Data Encryption

To support privacy-focused features, Resonant encrypts sensitive user data (like emails) at rest.

> [!IMPORTANT]
> **Do not lose these keys.** If you lose them, you will be unable to decrypt existing user data or allow users to log back in.

| Property | Description |
| :--- | :--- |
| `app.encryption.key` | Used to encrypt personal data in the database. |
| `app.encryption.blind-index-key` | Used to create searchable hashes of encrypted data (e.g., finding a user by email). |

#### 5. Infrastructure

| Property | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `quarkus.redis.hosts` | `REDIS_HOSTS` | `redis://localhost:6379` | Connection string for the Redis instance. |

#### 6. Rate Limiting

These settings help prevent abuse of your instance. They are currently disabled by default in `application.yml` for development ease.

| Property | Default | Description |
| :--- | :--- | :--- |
| `app.ratelimit.enabled` | `false` | Set to `true` to enable limits. |
| `app.ratelimit.messages-per-minute` | `10` | Max messages a user can send per minute. |
| `app.ratelimit.channels-per-minute` | `50` | Max channels a user can create per minute. |
| `app.ratelimit.servers-per-minute` | `100` | Max servers a user can create per minute. |

