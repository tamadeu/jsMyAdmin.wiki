# jsMyAdmin

jsMyAdmin is a modern, web-based MySQL administration tool built with Vue 3, TypeScript, and Node.js. It provides an intuitive interface for managing MySQL databases, similar to phpMyAdmin but with a more modern approach.

## Features

- 🔐 **Secure Authentication**: Session-based authentication with encrypted password storage
- 🗄️ **Database Management**: Create, modify, and delete databases
- 📊 **Table Management**: Full CRUD operations on tables and their structures
- 📝 **SQL Editor**: Execute custom SQL queries with syntax highlighting
- 👥 **User Management**: Manage MySQL users and their privileges
- 📈 **Server Status**: Monitor server performance and statistics
- 🔍 **Query History**: Track and review previously executed queries
- 🎨 **Modern UI**: Responsive design with dark/light theme support
- 🚀 **Fast Performance**: Optimized for speed with connection pooling

## Tech Stack

- **Frontend**: Vue 3, TypeScript, Vite, Tailwind CSS
- **Backend**: Node.js, Express, MySQL2
- **Database**: MySQL 5.7+
- **Security**: Encrypted sessions, SQL injection protection

## Prerequisites

- Node.js 16+ 
- MySQL 5.7+ or MariaDB 10.3+
- A MySQL user with administrative privileges for initial setup

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/jsMyAdmin.git
cd jsMyAdmin
npm install
```

### 2. Build the Frontend
```bash
npm run build
```

### 3. Initial Setup
The application includes a setup wizard that will guide you through the initial configuration:

```bash
npm start
```

Navigate to `http://localhost:3001` and follow the setup wizard to:
- Configure database connection settings
- Create system tables for jsMyAdmin
- Set up the system user account
- Generate security keys

### 4. Production Configuration

For production deployment, you may want to:

#### Environment Variables
Create a `.env` file with the following variables:
```env
PORT=3001
MYSQL_SYSTEM_USER=your_system_user
MYSQL_SYSTEM_PASSWORD=your_system_password
SESSION_SECRET_KEY=your_secure_secret_key
```

#### HTTPS Configuration (Optional)
To enable HTTPS support, add SSL certificate paths to your `.env` file:
```env
SSL_KEY_PATH=/path/to/your/private.key
SSL_CERT_PATH=/path/to/your/certificate.crt
SSL_CA_PATH=/path/to/your/ca-bundle.crt  # Optional, for intermediate certificates
HTTPS_PORT=3443  # Or 443 for production
```

The server will automatically start both HTTP and HTTPS servers when SSL certificates are configured.

#### Apache Proxy Configuration
For production deployments with Apache, configure a reverse proxy to handle HTTPS and serve static files:

```apache
<VirtualHost *:443>
    ServerName yourdomain.com
    
    # Enable required modules
    LoadModule proxy_module modules/mod_proxy.so
    LoadModule proxy_http_module modules/mod_proxy_http.so
    LoadModule rewrite_module modules/mod_rewrite.so
    
    # Proxy API requests to Node.js
    ProxyPreserveHost On
    ProxyPass /api/ http://localhost:3001/api/
    ProxyPassReverse /api/ http://localhost:3001/api/
    
    # Serve frontend static files
    DocumentRoot /path/to/jsMyAdmin/dist
    <Directory /path/to/jsMyAdmin/dist>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
        
        # SPA routing support
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteCond %{REQUEST_URI} !^/api/
        RewriteRule . /index.html [L]
    </Directory>
    
    # SSL Configuration
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/yourdomain.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/yourdomain.com/privkey.pem
</VirtualHost>
```

#### Systemd Service (Linux)
Create a systemd service for automatic startup:

```ini
# /etc/systemd/system/jsmyadmin.service
[Unit]
Description=jsMyAdmin Node.js Server
After=network.target mysql.service

[Service]
Type=simple
User=www-data
WorkingDirectory=/path/to/jsMyAdmin
ExecStart=/usr/bin/node server/index.cjs
Restart=always
RestartSec=10
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

Enable and start the service:
```bash
sudo systemctl enable jsmyadmin.service
sudo systemctl start jsmyadmin.service
```

## Configuration

### Frontend API Configuration
You can configure the API endpoint for the frontend using environment variables:

```bash
# .env.local (for development)
VITE_API_URL=http://localhost:3001/api

# or for production
VITE_API_URL=https://yourdomain.com/api
```

If not set, the frontend will auto-detect the API URL based on the current page location.

### Database Configuration
The `database-config.json` file contains database connection settings:

```json
{
  "database": {
    "host": "localhost",
    "port": 3306,
    "charset": "utf8mb4",
    "connectionTimeout": 10000,
    "maxConnections": 10,
    "ssl": false
  },
  "security": {
    "allowMultipleStatements": false
  },
  "application": {
    "name": "jsMyAdmin",
    "version": "1.0.0"
  }
}
```

## Development

### Development Mode
```bash
# Start backend server
npm run dev:server

# Start frontend development server (in another terminal)
npm run dev:client
```

### Scripts
- `npm start` - Start production server
- `npm run build` - Build frontend for production
- `npm run dev:client` - Start Vite development server
- `npm run dev:server` - Start backend with nodemon
- `npm run preview` - Preview production build

## Security Features

- **Session-based authentication** with encrypted password storage
- **SQL injection protection** through parameterized queries
- **CSRF protection** via proper headers validation
- **Secure session management** with configurable expiration
- **Connection pooling** to prevent connection exhaustion
- **Input sanitization** for all user inputs

## Troubleshooting

### Common Issues

1. **Connection refused errors**: Ensure MySQL is running and credentials are correct
2. **Permission denied errors**: Make sure the system user has appropriate privileges
3. **HTTPS certificate errors**: Verify certificate paths and permissions
4. **404 errors on API calls**: Check Apache proxy configuration

### Debug Mode
Enable debug logging by setting:
```env
DEBUG=true
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

If you encounter any issues or have questions, please open an issue on GitHub.