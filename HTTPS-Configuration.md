jsMyAdmin supports HTTPS in two ways:

### Option 1: Built-in HTTPS Server

Configure SSL directly in Node.js:

```env
HTTPS_PORT=443
SSL_KEY_PATH=/etc/letsencrypt/live/yourdomain.com/privkey.pem
SSL_CERT_PATH=/etc/letsencrypt/live/yourdomain.com/fullchain.pem
```

The server will run both HTTP and HTTPS simultaneously when SSL certificates are configured.

### Option 2: Reverse Proxy (Recommended for Production)

Use Apache or Nginx as a reverse proxy to handle SSL and serve static files.

#### Apache Configuration

Enable required modules:
```bash
sudo a2enmod proxy proxy_http rewrite ssl
```

Create virtual host `/etc/apache2/sites-available/jsmyadmin-le-ssl.conf`:

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName yourdomain.com
    
    # Proxy API requests to Node.js
    ProxyPreserveHost On
    ProxyPass /api/ http://localhost:3001/api/
    ProxyPassReverse /api/ http://localhost:3001/api/
    
    # Serve frontend static files
    DocumentRoot /var/www/jsMyAdmin/dist
    <Directory /var/www/jsMyAdmin/dist>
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
    Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>

# HTTP to HTTPS Redirect
<VirtualHost *:80>
    ServerName yourdomain.com
    Redirect permanent / https://yourdomain.com/
</VirtualHost>
```

#### Nginx Configuration

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com;
    
    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    
    # API Proxy
    location /api/ {
        proxy_pass http://localhost:3001/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # Static Files
    root /var/www/jsMyAdmin/dist;
    index index.html;
    
    # SPA Fallback
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```