# 🚀 Pre-Deployment Checklist for Lenskart AI

**Date:** November 27, 2025  
**Status:** ⚠️ CRITICAL ISSUES FOUND - DO NOT DEPLOY YET

---

## ❌ CRITICAL ISSUES (Must Fix Before Deployment)

### 1. **Hardcoded API Keys** (SECURITY RISK)
- **`backend/settings.py:17`** - Django SECRET_KEY hardcoded
- **`AI_DASHBOARD/app.py:29`** - Flask SECRET_KEY hardcoded  
- **`AI_DASHBOARD/app.py:44`** - Gemini API key exposed
- **`AI_DASHBOARD/ai_fixture_mover.py:259`** - Gemini API key exposed
- **`ai_pipeline/scripts/gemini_image_to_json.py:311`** - Gemini API key exposed
- **`ai_pipeline/scripts/gemini_25_layout_generator.py:272`** - Gemini API key exposed

### 2. **DEBUG Mode Enabled** (SECURITY RISK)
- **`backend/settings.py:20`** - `DEBUG = True`
- **`AI_DASHBOARD/app.py:2139`** - `app.run(debug=True)`
- **`.env:2`** - `DEBUG=True`

### 3. **Hardcoded Localhost URLs** (Will Break in Production)
- **`app/demo_views.py:92`** - `http://localhost:8001/api/app1/process-floorplan/`
- **`AI_DASHBOARD/templates/canvas_preview.html:241`** - `http://localhost:5000/upload-from-url`

### 4. **Missing Environment Variables**
- **`.env:24`** - `GEMINI_API_KEY=` (empty)

### 5. **Database Configuration** (✅ CONFIGURED)
- ✅ PostgreSQL is already configured and running
- ✅ `USE_SQLITE=false` - Using PostgreSQL
- ✅ `psycopg2` installed (version 2.9.10)
- ⚠️ Ensure production database credentials are secure

### 5. **Production Configuration Issues**
- ALLOWED_HOSTS needs production domain
- CORS_ALLOWED_ORIGINS needs production URLs
- No production .env file template

---

## ✅ FIXES TO APPLY

### Fix 1: Environment Variables (.env file)
```bash
# Generate new secret keys
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
python -c "import secrets; print(secrets.token_hex(32))"
```

Update `.env`:
```dotenv
# Production Settings
DEBUG=False
SECRET_KEY=<new-generated-django-key>
FLASK_SECRET_KEY=<new-generated-flask-key>
GEMINI_API_KEY=AIzaSyDYivSaB99eiXW__eYF_WprJsa8qCZGQ2M

# Production Domains
ALLOWED_HOSTS=your-domain.com,www.your-domain.com,13.201.224.32,lenskart.thinkneural.ai
CORS_ALLOWED_ORIGINS=https://your-domain.com,https://www.your-domain.com

# Server URLs
DJANGO_SERVER_URL=https://your-domain.com
FLASK_SERVER_URL=https://ai-dashboard.your-domain.com
```

### Fix 2: Update Django Settings
File: `backend/settings.py`
```python
# Line 17 - Change to:
SECRET_KEY = os.getenv('SECRET_KEY', 'django-insecure-fallback-dev-only')

# Line 20 - Change to:
DEBUG = os.getenv('DEBUG', 'False').lower() == 'true'

# Line 22 - Change to:
ALLOWED_HOSTS = os.getenv('ALLOWED_HOSTS', 'localhost').split(',')
```

### Fix 3: Update Flask App
File: `AI_DASHBOARD/app.py`
```python
# Add at top after imports:
from dotenv import load_dotenv
load_dotenv()

# Line 29 - Change to:
app.config['SECRET_KEY'] = os.getenv('FLASK_SECRET_KEY', 'dev-fallback-only')

# Line 44 - Change to:
GEMINI_API_KEY = os.getenv('GEMINI_API_KEY')
if not GEMINI_API_KEY:
    raise ValueError("GEMINI_API_KEY environment variable is required")

# Line 2139 - Change to:
debug_mode = os.getenv('DEBUG', 'False').lower() == 'true'
app.run(debug=debug_mode, host='0.0.0.0', port=5000)
```

### Fix 4: Update demo_views.py
File: `app/demo_views.py`
```python
# Add import at top:
import os

# Line 92 - Change to:
django_url = os.getenv('DJANGO_SERVER_URL', request.build_absolute_uri('/').rstrip('/'))
process_url = f"{django_url}/api/app1/process-floorplan/{file_id}/"
```

### Fix 5: Update canvas_preview.html
File: `AI_DASHBOARD/templates/canvas_preview.html`
```javascript
// Line 241 - Change to:
const isLocal = window.location.hostname === 'localhost' || window.location.hostname === '127.0.0.1';
const flaskUrl = isLocal ? 'http://localhost:5000' : window.location.origin;
const dxfFetchPromise = fetch(`${flaskUrl}/upload-from-url`, {
```

### Fix 6: Update AI Pipeline Scripts
Files: 
- `ai_pipeline/scripts/gemini_image_to_json.py`
- `ai_pipeline/scripts/gemini_25_layout_generator.py`
- `AI_DASHBOARD/ai_fixture_mover.py`

```python
# Add at top:
from dotenv import load_dotenv
load_dotenv()

# Replace hardcoded API key with:
api_key = os.getenv('GEMINI_API_KEY')
if not api_key:
    raise ValueError("GEMINI_API_KEY environment variable is required")
```

---

## 📋 Deployment Steps

### Step 1: Update Environment Variables
```bash
cd /home/rasheeque/Lenskart-Ai
nano .env
# Update all values as shown above
```

### Step 2: Apply Code Fixes
Run the fixes listed above for each file.

### Step 3: Install Production Dependencies
```bash
pip install gunicorn python-dotenv
```

### Step 4: Test Locally with Production Settings
```bash
# Set DEBUG=False in .env
python manage.py check --deploy
python manage.py collectstatic --noinput
```

### Step 5: Setup Production Server
```bash
# Django with Gunicorn
gunicorn backend.wsgi:application --bind 0.0.0.0:8001 --workers 4

# Flask with Gunicorn  
cd AI_DASHBOARD
gunicorn app:app --bind 0.0.0.0:5000 --workers 2
```

### Step 6: Configure Nginx
```nginx
server {
    listen 443 ssl;
    server_name your-domain.com;
    
    location / {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    location /static/ {
        alias /home/rasheeque/Lenskart-Ai/staticfiles/;
    }
    
    location /media/ {
        alias /home/rasheeque/Lenskart-Ai/media/;
    }
}

server {
    listen 443 ssl;
    server_name ai-dashboard.your-domain.com;
    
    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
    }
}
```

### Step 7: Setup Systemd Services
Create `/etc/systemd/system/lenskart-django.service`:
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

Create `/etc/systemd/system/lenskart-flask.service`:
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

Enable and start:
```bash
sudo systemctl enable lenskart-django lenskart-flask
sudo systemctl start lenskart-django lenskart-flask
```

---

## 🔒 Security Hardening

Add to `backend/settings.py` when DEBUG=False:
```python
# Security Settings for Production
if not DEBUG:
    SECURE_SSL_REDIRECT = True
    SESSION_COOKIE_SECURE = True
    CSRF_COOKIE_SECURE = True
    SECURE_HSTS_SECONDS = 31536000
    SECURE_BROWSER_XSS_FILTER = True
    SECURE_CONTENT_TYPE_NOSNIFF = True
    X_FRAME_OPTIONS = 'DENY'
```

---

## ✅ Pre-Flight Checklist

Before deploying, verify:

- [ ] All API keys moved to environment variables
- [ ] DEBUG=False in production .env
- [ ] New SECRET_KEYs generated
- [ ] ALLOWED_HOSTS updated with production domain
- [ ] CORS_ALLOWED_ORIGINS updated with production URLs
- [ ] All hardcoded localhost URLs fixed
- [ ] Database configured (PostgreSQL recommended)
- [ ] Static files collected (`python manage.py collectstatic`)
- [ ] Migrations applied (`python manage.py migrate`)
- [ ] Gunicorn installed
- [ ] Nginx configured
- [ ] SSL certificates installed
- [ ] Systemd services created
- [ ] Firewall configured
- [ ] Backup strategy in place

---

## 🚨 DO NOT DEPLOY UNTIL:

1. ✅ All code fixes applied
2. ✅ Environment variables configured
3. ✅ Tested locally with DEBUG=False
4. ✅ Security settings enabled
5. ✅ Production infrastructure ready

---

**Estimated Time to Fix:** 1-2 hours  
**Risk Level:** 🔴 HIGH (exposed secrets, debug mode)  
**Action Required:** IMMEDIATE

