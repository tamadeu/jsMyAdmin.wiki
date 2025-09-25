```bash
# Create application directory
sudo mkdir -p /var/www/jsMyAdmin
cd /var/www/jsMyAdmin

# Clone and build
git clone https://github.com/tamadeu/jsMyAdmin.git .
npm install
npm run build

# Set permissions
sudo chown -R www-data:www-data /var/www/jsMyAdmin
sudo find /var/www/jsMyAdmin -type f -exec chmod 644 {} \;
sudo find /var/www/jsMyAdmin -type d -exec chmod 755 {} \;
sudo chmod 600 /var/www/jsMyAdmin/.env
```