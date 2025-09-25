
```bash
cd /var/www/jsMyAdmin

# Stop service
sudo systemctl stop jsmyadmin.service

# Backup current version
sudo cp -r /var/www/jsMyAdmin /var/www/jsMyAdmin.backup.$(date +%Y%m%d)

# Pull updates
git pull origin main
npm install
npm run build

# Restart service
sudo systemctl start jsmyadmin.service
```