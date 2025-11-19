# How to Run wger Project - Step by Step Guide

## ✅ What You Already Have
- ✅ Python 3.13.7 (installed)
- ✅ Node.js v20.19.4 (installed)
- ✅ npm 10.8.2 (installed)

## ❌ What You DON'T Need
- ❌ **Docker is NOT necessary** - You can run the project without Docker!

## 📋 Step-by-Step Instructions

### Step 1: Navigate to Project Directory
```powershell
cd "D:\real projects\isometrics\wger"
```

### Step 2: Create Python Virtual Environment
```powershell
python -m venv venv
```

### Step 3: Activate Virtual Environment
```powershell
.\venv\Scripts\Activate.ps1
```

### Step 4: Install Python Dependencies
```powershell
pip install -e ".[dev]"
```

### Step 5: Install Node.js Dependencies
```powershell
npm install
```

### Step 6: Bootstrap the Project
This will:
- Create settings.py file
- Create database
- Load initial data
- Create admin user
- Build CSS files

```powershell
python -m wger bootstrap
```

### Step 7: Start the Development Server
```powershell
python -m wger start
```

Or alternatively:
```powershell
python manage.py runserver
```

### Step 8: Access the Application
- Open your browser and go to: **http://localhost:8000**
- Login with:
  - **Username:** `admin`
  - **Password:** `adminadmin`

## 🔄 For Future Runs

After the first setup, you only need:

1. Navigate to project: `cd "D:\real projects\isometrics\wger"`
2. Activate virtual environment: `.\venv\Scripts\Activate.ps1`
3. Start server: `python -m wger start` or `python manage.py runserver`

## 📝 Notes
- The database will be created as `wger/database.sqlite`
- Settings file will be created as `wger/settings.py`
- Media files will be stored in `wger/media/`
- Admin password is reset to `adminadmin` each time you run bootstrap

