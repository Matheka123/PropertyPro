# PropertyPro V1 Updated - Installation Guide

## 📋 System Requirements

### Minimum Requirements
- **Operating System**: Windows 10/11, macOS 10.14+, or Linux (Ubuntu 20.04+)
- **Python**: Version 3.8 or higher
- **RAM**: 2GB minimum
- **Storage**: 100MB for application
- **Browser**: Chrome, Firefox, Safari, or Edge (latest versions)

### Recommended Requirements
- **Python**: Version 3.10 or higher
- **RAM**: 4GB or more
- **Storage**: 500MB for application and uploads

## 🚀 Installation Steps

### Step 1: Check Python Installation

**Windows:**
```cmd
python --version
```

**macOS/Linux:**
```bash
python3 --version
```

If Python is not installed, download from: https://www.python.org/downloads/

### Step 2: Extract the ZIP File

**Windows:**
1. Right-click `PropertyPro_v1_Updated.zip`
2. Select "Extract All..."
3. Choose destination folder
4. Click "Extract"

**macOS:**
1. Double-click `PropertyPro_v1_Updated.zip`
2. The folder will be automatically extracted

**Linux:**
```bash
unzip PropertyPro_v1_Updated.zip
cd PropertyPro_v1_Updated
```

### Step 3: Navigate to Project Directory

**Windows:**
```cmd
cd PropertyPro_v1_Updated
```

**macOS/Linux:**
```bash
cd PropertyPro_v1_Updated
```

### Step 4: Create Virtual Environment (Recommended)

**Windows:**
```cmd
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` at the beginning of your command prompt.

### Step 5: Install Dependencies

**All Platforms:**
```bash
pip install -r requirements.txt
```

Wait for all packages to install. This should take 1-2 minutes.

### Step 6: Verify Installation

```bash
pip list
```

You should see:
- Flask (3.0.0)
- Werkzeug (3.0.1)
- Jinja2 (3.1.2)
- And other dependencies

### Step 7: Run the Application

**Option A: Using the startup script (Recommended)**
```bash
python run.py
```

**Option B: Direct execution**
```bash
python app.py
```

### Step 8: Access the Application

Open your web browser and navigate to:
- http://localhost:5000
- OR http://127.0.0.1:5000

You should see the PropertyPro landing page.

## 🔐 Demo Login Credentials

### Manager Account
- **Email**: admin@propertypro.com
- **Password**: admin123
- **Access**: Full system access

### Owner Account
- **Email**: owner@propertypro.com
- **Password**: owner123
- **Access**: Portfolio overview and reports

### Tenant Account
- **Email**: tenant@propertypro.com
- **Password**: tenant123
- **Access**: Payment and maintenance requests

## 🛠️ Troubleshooting

### Issue: "Python is not recognized"
**Solution**: 
1. Add Python to system PATH
2. Reinstall Python with "Add to PATH" option checked

### Issue: "pip is not recognized"
**Solution**:
```bash
python -m pip install --upgrade pip
```

### Issue: "Permission denied" (macOS/Linux)
**Solution**:
```bash
chmod +x run.py
python3 run.py
```

### Issue: "Port 5000 already in use"
**Solution**:
1. Stop other applications using port 5000
2. Or modify port in `app.py`:
```python
app.run(host='0.0.0.0', port=5001, debug=True)
```

### Issue: Virtual environment not activating
**Windows PowerShell**:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
venv\Scripts\Activate.ps1
```

### Issue: Templates not found
**Solution**: Ensure you're running the app from the project root directory where `app.py` is located.

### Issue: Static files not loading
**Solution**: 
1. Check that `static/` directory exists
2. Restart the Flask application

## 📱 Testing the Application

### 1. Test Login
1. Go to http://localhost:5000
2. Click "Login"
3. Use demo credentials
4. Verify you're redirected to dashboard

### 2. Test Navigation
1. Click each sidebar menu item
2. Verify pages load correctly
3. Test mobile menu (resize browser window)

### 3. Test Responsiveness
1. Open browser DevTools (F12)
2. Toggle device toolbar
3. Test on different screen sizes:
   - Mobile (375px)
   - Tablet (768px)
   - Desktop (1280px)

### 4. Test Charts
1. Login as Owner
2. Go to dashboard
3. Verify charts render correctly

## 🔄 Updating the Application

### To update to a newer version:

1. **Backup your data** (if you've added custom data)

2. **Deactivate virtual environment**:
```bash
deactivate
```

3. **Extract new version**:
```bash
unzip PropertyPro_v1_Updated_v2.1.zip
cd PropertyPro_v1_Updated_v2.1
```

4. **Reinstall dependencies**:
```bash
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

5. **Run the application**:
```bash
python run.py
```

## 🚀 Running in Production

### Using Gunicorn (Linux/macOS)

1. **Install Gunicorn**:
```bash
pip install gunicorn
```

2. **Run with Gunicorn**:
```bash
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

### Using Waitress (Windows)

1. **Install Waitress**:
```bash
pip install waitress
```

2. **Create production script** `prod.py`:
```python
from waitress import serve
from app import app

serve(app, host='0.0.0.0', port=5000)
```

3. **Run**:
```bash
python prod.py
```

## 🔒 Security for Production

### 1. Change Secret Key
In `app.py`, replace:
```python
app.secret_key = 'your-secret-key-change-in-production'
```

With a secure random key:
```python
import secrets
app.secret_key = secrets.token_hex(32)
```

### 2. Disable Debug Mode
In `app.py`, change:
```python
app.run(debug=True)
```
To:
```python
app.run(debug=False)
```

### 3. Use Environment Variables
Create `.env` file:
```
SECRET_KEY=your-generated-secret-key
FLASK_ENV=production
DATABASE_URL=your-database-url
```

Install python-dotenv:
```bash
pip install python-dotenv
```

Load in `app.py`:
```python
from dotenv import load_dotenv
load_dotenv()

app.secret_key = os.getenv('SECRET_KEY')
```

## 📊 Performance Optimization

### 1. Enable Caching
```bash
pip install Flask-Caching
```

### 2. Use Production Server
- Gunicorn (Linux/macOS)
- Waitress (Windows)
- uWSGI (Advanced)

### 3. Optimize Static Files
- Minify CSS/JS (for production)
- Use CDN for libraries (already implemented)
- Enable gzip compression

## 🌐 Deploying to Cloud

### Heroku
1. Install Heroku CLI
2. Create `Procfile`:
```
web: gunicorn app:app
```
3. Deploy:
```bash
heroku create propertypro-app
git push heroku main
```

### PythonAnywhere
1. Upload files to PythonAnywhere
2. Create virtual environment
3. Configure WSGI file
4. Reload web app

### DigitalOcean
1. Create droplet
2. Install Python and dependencies
3. Use Nginx + Gunicorn
4. Configure firewall

## 📞 Getting Help

### Documentation
- README.md - Overview and features
- CUSTOMIZATION_GUIDE.md - Detailed customization
- QUICK_REFERENCE.md - Quick snippets

### Online Resources
- Flask Documentation: https://flask.palletsprojects.com/
- Tailwind CSS: https://tailwindcss.com/docs
- Chart.js: https://www.chartjs.org/docs

### Common Commands

**Activate virtual environment:**
- Windows: `venv\Scripts\activate`
- macOS/Linux: `source venv/bin/activate`

**Deactivate virtual environment:**
```bash
deactivate
```

**Install new package:**
```bash
pip install package-name
```

**Update requirements.txt:**
```bash
pip freeze > requirements.txt
```

**Clear browser cache:**
- Chrome: Ctrl+Shift+Delete
- Firefox: Ctrl+Shift+Delete
- Safari: Cmd+Option+E

## ✅ Installation Checklist

- [ ] Python 3.8+ installed
- [ ] Project extracted to directory
- [ ] Virtual environment created
- [ ] Dependencies installed
- [ ] Application runs successfully
- [ ] Can access http://localhost:5000
- [ ] Can login with demo credentials
- [ ] All pages load correctly
- [ ] Mobile menu works
- [ ] Charts display properly

## 🎉 Success!

If you've completed all steps, you should now have PropertyPro V1 Updated running on your system!

**Next Steps:**
1. Explore the different user roles
2. Test all features
3. Read the customization guide
4. Start customizing for your needs

---

**Need more help?** Check the comprehensive documentation files included in the package.
