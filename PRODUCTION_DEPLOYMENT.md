# 🚀 Quick Production Deployment Guide

**Status:** Ready for deployment after following these steps

---

## ⚡ Quick Steps (5 minutes)

### Step 1: Generate Production Secret Keys
```bash
# Generate Django SECRET_KEY
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"

# Generate Flask SECRET_KEY
python -c "import secrets; print(secrets.token_hex(32))"
```

### Step 2: Update `.env` File
```bash
nano .env
```

**Change these values:**
```dotenv
# Set to False for production
DEBUG=False

# Replace with generated Django key
SECRET_KEY=<your-generated-django-key>

# Replace with generated Flask key
FLASK_SECRET_KEY=<your-generated-flask-key>

# Update with your production domain
ALLOWED_HOSTS=your-domain.com,www.your-domain.com,13.201.224.32,lenskart.thinkneural.ai

# Update server URLs
DJANGO_SERVER_URL=https://your-domain.com
FLASK_SERVER_URL=https://ai-dashboard.your-domain.com

# Update CORS origins
CORS_ALLOWED_ORIGINS=https://your-domain.com,https://www.your-domain.com
```

### Step 3: Verify Database Connection
```bash
# Check PostgreSQL is running
pg_isready

# Verify database settings
python manage.py check --database default

# Check current database
python -c "from django.conf import settings; print(f'Database: {settings.DATABASES[\"default\"][\"ENGINE\"]}')"
```

**Expected output:** PostgreSQL accepting connections, no issues.

### Step 4: Verify Deployment Readiness
```bash
python manage.py check --deploy
```

**Expected output:** System check identified no issues (0 silenced).

### Step 4: Prepare Database & Static Files
```bash
# Run migrations
python manage.py migrate

# Collect static files
python manage.py collectstatic --noinput

# Create superuser (if needed)
python manage.py createsuperuser
```

### Step 5: Install Production Server
```bash
pip install gunicorn
```

### Step 6: Test Production Mode Locally
```bash
# Test Django
gunicorn backend.wsgi:application --bind 127.0.0.1:8001

# Test Flask (new terminal)
cd AI_DASHBOARD
gunicorn app:app --bind 127.0.0.1:5000
```

---

## 🔒 Security Checklist

All security settings are now automatically enabled when `DEBUG=False`:

- ✅ SECURE_SSL_REDIRECT = True
- ✅ SECURE_HSTS_SECONDS = 31536000 (1 year)
- ✅ SESSION_COOKIE_SECURE = True
- ✅ CSRF_COOKIE_SECURE = True
- ✅ SECURE_BROWSER_XSS_FILTER = True
- ✅ SECURE_CONTENT_TYPE_NOSNIFF = True
- ✅ X_FRAME_OPTIONS = 'DENY'

---

## 🌐 Production Server Setup

### Option 1: Using Systemd Services (Recommended)

**Create Django service:** `/etc/systemd/system/lenskart-django.service`
```ini
[Unit]
Description=Lenskart Django Application
After=network.target

[Service]
User=rasheeque
WorkingDirectory=/home/rasheeque/Lenskart-Ai
Environment="PATH=/home/rasheeque/Lenskart-Ai/env_django/bin"
ExecStart=/home/rasheeque/Lenskart-Ai/env_django/bin/gunicorn backend.wsgi:application --bind 0.0.0.0:8001 --workers 4
Restart=always

[Install]
WantedBy=multi-user.target
```

**Create Flask service:** `/etc/systemd/system/lenskart-flask.service`
```ini
[Unit]
Description=Lenskart Flask AI Dashboard
After=network.target

[Service]
User=rasheeque
WorkingDirectory=/home/rasheeque/Lenskart-Ai/AI_DASHBOARD
Environment="PATH=/home/rasheeque/Lenskart-Ai/env_django/bin"
ExecStart=/home/rasheeque/Lenskart-Ai/env_django/bin/gunicorn app:app --bind 0.0.0.0:5000 --workers 2
Restart=always

[Install]
WantedBy=multi-user.target
```

**Enable and start services:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable lenskart-django lenskart-flask
sudo systemctl start lenskart-django lenskart-flask

# Check status
sudo systemctl status lenskart-django
sudo systemctl status lenskart-flask
```

### Option 2: Using Screen (Quick Testing)

```bash
# Django
screen -S django
cd /home/rasheeque/Lenskart-Ai
gunicorn backend.wsgi:application --bind 0.0.0.0:8001 --workers 4
# Press Ctrl+A then D to detach

# Flask
screen -S flask
cd /home/rasheeque/Lenskart-Ai/AI_DASHBOARD
gunicorn app:app --bind 0.0.0.0:5000 --workers 2
# Press Ctrl+A then D to detach
```

---

## 🔧 Nginx Configuration

**Create:** `/etc/nginx/sites-available/lenskart`

```nginx
# Django Application
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com www.your-domain.com;
    
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    
    client_max_body_size 50M;
    
    location / {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    location /static/ {
        alias /home/rasheeque/Lenskart-Ai/staticfiles/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
    
    location /media/ {
        alias /home/rasheeque/Lenskart-Ai/media/;
        expires 7d;
    }
}

# Flask AI Dashboard
server {
    listen 80;
    server_name ai-dashboard.your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name ai-dashboard.your-domain.com;
    
    ssl_certificate /etc/letsencrypt/live/ai-dashboard.your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ai-dashboard.your-domain.com/privkey.pem;
    
    client_max_body_size 50M;
    
    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Enable and test:**
```bash
sudo ln -s /etc/nginx/sites-available/lenskart /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## 🔐 SSL Certificate (Let's Encrypt)

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificates
sudo certbot --nginx -d your-domain.com -d www.your-domain.com
sudo certbot --nginx -d ai-dashboard.your-domain.com

# Auto-renewal (certbot sets this up automatically)
sudo certbot renew --dry-run
```

---

## 📊 Monitoring

### Check Logs
```bash
# Django logs
tail -f /home/rasheeque/Lenskart-Ai/logs/django_errors.log

# Nginx access logs
sudo tail -f /var/log/nginx/access.log

# Nginx error logs
sudo tail -f /var/log/nginx/error.log

# Systemd service logs
sudo journalctl -u lenskart-django -f
sudo journalctl -u lenskart-flask -f
```

### Health Checks
```bash
# Check if services are running
curl http://localhost:8001/admin/
curl http://localhost:5000/

# Check from outside
curl https://your-domain.com
curl https://ai-dashboard.your-domain.com
```

---

## ✅ Post-Deployment Verification

1. ✅ Django admin accessible at `https://your-domain.com/admin/`
2. ✅ Demo page works at `https://your-domain.com/demo/`
3. ✅ Flask AI Dashboard at `https://ai-dashboard.your-domain.com/`
4. ✅ Canvas editor loads DXF files
5. ✅ File uploads work
6. ✅ AI processing works
7. ✅ HTTPS enabled (check for lock icon)
8. ✅ No console errors in browser
9. ✅ Database connections working
10. ✅ Static files serving correctly

---

## 🆘 Troubleshooting

### Issue: 502 Bad Gateway
```bash
# Check if services are running
sudo systemctl status lenskart-django
sudo systemctl status lenskart-flask

# Restart services
sudo systemctl restart lenskart-django lenskart-flask
```

### Issue: Static files not loading
```bash
python manage.py collectstatic --noinput
sudo systemctl restart nginx
```

### Issue: Permission denied
```bash
sudo chown -R rasheeque:rasheeque /home/rasheeque/Lenskart-Ai
chmod -R 755 /home/rasheeque/Lenskart-Ai/static
chmod -R 755 /home/rasheeque/Lenskart-Ai/media
```

### Issue: Database connection error
```bash
# Check PostgreSQL is running
sudo systemctl status postgresql

# Check database exists
sudo -u postgres psql -l | grep lenskart_db
```

---

## 📝 Summary

**Time to deploy:** ~30 minutes  
**Difficulty:** Medium  
**Prerequisites:** 
- VPS/Server with Ubuntu/Debian
- Domain name configured
- PostgreSQL installed
- Python 3.8+ installed

**You're now ready to deploy! 🚀**

For detailed troubleshooting, see `PRE_DEPLOYMENT_CHECKLIST.md`
