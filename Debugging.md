### Debug Commands

```bash
# Test backend directly
curl http://localhost:3001/api/system/status

# Test through proxy
curl https://yourdomain.com/api/system/status

# Check MySQL connection
mysql -u jsMyAdmin_user -p -e "SELECT 1;"

# Verify SSL certificate
openssl x509 -in /path/to/certificate.crt -text -noout

# Check Apache configuration
sudo apache2ctl configtest

# View detailed logs
sudo journalctl -u jsmyadmin.service -n 100
```

