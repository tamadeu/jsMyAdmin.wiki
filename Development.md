### Development Scripts

```bash
# Start full development environment
npm run dev:full

# Backend only
npm run server

# Frontend only (in another terminal)
npm run dev
```

### Available Scripts

- `npm run dev` - Start Vite development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run server` - Start backend server
- `npm run dev:full` - Start both frontend and backend
- `npm run lint` - Run ESLint



## Monitoring and Maintenance

### Health Checks

```bash
# Check service status
sudo systemctl status jsmyadmin.service

# View logs
sudo journalctl -u jsmyadmin.service -f

# Test API health
curl https://yourdomain.com/api/system/status
```

### Backup Strategy

```bash
# Backup application files
tar -czf jsmyadmin_backup_$(date +%Y%m%d).tar.gz /var/www/jsMyAdmin

# Backup system database
mysqldump -u root -p javascriptmyadmin_meta > jsmyadmin_db_backup_$(date +%Y%m%d).sql
```