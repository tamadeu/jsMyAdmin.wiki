### SSL Certificates with Let's Encrypt

```bash
# Install certbot
sudo apt install certbot python3-certbot-apache

# Generate certificate
sudo certbot --apache -d yourdomain.com

# Verify auto-renewal
sudo certbot renew --dry-run
```

### Systemd Service

Create `/etc/systemd/system/jsmyadmin.service`:

```ini
[Unit]
Description=jsMyAdmin Node.js Server
After=network.target mysql.service
Wants=mysql.service

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/jsMyAdmin
ExecStart=/usr/bin/node server/index.cjs
Restart=always
RestartSec=10
Environment=NODE_ENV=production

# Security settings
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/www/jsMyAdmin

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable jsmyadmin.service
sudo systemctl start jsmyadmin.service
```