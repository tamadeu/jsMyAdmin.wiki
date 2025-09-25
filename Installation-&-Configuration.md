### Environment Variables

Create a `.env` file in the root directory:

```env
# Basic Configuration
PORT=3001
MYSQL_SYSTEM_USER=jsMyAdmin_user
MYSQL_SYSTEM_PASSWORD=your_secure_password
SESSION_SECRET_KEY=your_64_character_secret_key
DEFAULT_LANGUAGE=en

# HTTPS Configuration (Optional)
HTTPS_PORT=3443
SSL_KEY_PATH=/path/to/private.key
SSL_CERT_PATH=/path/to/certificate.crt
SSL_CA_PATH=/path/to/ca-bundle.crt
```

### Frontend API Configuration

Create a `.env.local` file for frontend configuration:

```env
# Development
VITE_API_URL=http://localhost:3001/api

# Production with HTTPS
VITE_API_URL=https://yourdomain.com/api
```

**Auto-Detection**: If `VITE_API_URL` is not set, the frontend automatically detects the API endpoint based on the current page URL.

### Database Configuration

The system uses `database-config.json` for connection settings:

```json
{
  "database": {
    "host": "localhost",
    "port": 3306,
    "username": "jsMyAdmin_user",
    "password": "encrypted_password",
    "charset": "utf8mb4",
    "collation": "utf8mb4_unicode_ci",
    "connectionTimeout": 10000,
    "maxConnections": 10,
    "ssl": false
  },
  "application": {
    "name": "jsMyAdmin",
    "version": "1.0.0",
    "language": "en",
    "theme": "system"
  },
  "security": {
    "allowMultipleStatements": false,
    "allowLocalInfile": false,
    "requireSSL": false
  }
}
```