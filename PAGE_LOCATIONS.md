# Page Code Locations Guide

This document shows where the code for different pages is located in the wger project.

---

## 📄 **Main Public Pages**

### **1. Home Page / Landing Page**
- **URL**: `/` (root)
- **View File**: `wger/wger/core/views/misc.py` → `index()` function (line 58-65)
- **Template**: Redirects to:
  - **Features page** (if not logged in)
  - **Dashboard** (if logged in)
- **URL Pattern**: `wger/wger/core/urls.py` line 197

### **2. Features Page (Main Landing Page)**
- **URL**: `/software/features`
- **View File**: `wger/wger/software/views.py` → `features()` function (line 41-67)
- **Template**: `wger/wger/software/templates/features.html`
- **URL Pattern**: `wger/wger/software/urls.py` line 38-42
- **Description**: Main landing page with registration form, app features, screenshots

### **3. About Us / Contact Page**
- **URL**: `/software/about-us`
- **View File**: `wger/wger/software/urls.py` → TemplateView (line 49-55)
- **Template**: `wger/wger/software/templates/about_us.html`
- **URL Pattern**: `wger/wger/software/urls.py` line 49-55
- **Description**: Contact information, community links, donation info, how to contribute

### **4. Terms of Service**
- **URL**: `/software/terms-of-service`
- **View File**: `wger/wger/software/urls.py` → TemplateView (line 33-37)
- **Template**: `wger/wger/software/templates/tos.html`
- **URL Pattern**: `wger/wger/software/urls.py` line 33-37

### **5. API Documentation**
- **URL**: `/software/api`
- **View File**: `wger/wger/software/urls.py` → TemplateView (line 57-60)
- **Template**: `wger/wger/software/templates/api.html`
- **URL Pattern**: `wger/wger/software/urls.py` line 57-60

---

## 📱 **Mobile App & Donate Pages**

**Note**: These are **NOT separate pages** - they are just **links in the navigation**:

### **Mobile App Link**
- **Location**: Navigation menu in `wger/wger/software/templates/features.html` (line 56-58)
- **URL**: External link to Google Play Store
- **Code**: 
  ```html
  <a href="https://play.google.com/store/apps/details?id=de.wger.flutter">
      {% translate "Mobile app" %}
  </a>
  ```

### **Donate Link**
- **Location**: Navigation menu in `wger/wger/software/templates/features.html` (line 61-64)
- **URL**: External link to Buy Me a Coffee
- **Code**: 
  ```html
  <a href="https://www.buymeacoffee.com/wger">
      {% translate "Donate" %}
  </a>
  ```

### **Contact Link**
- **Location**: Navigation menu in `wger/wger/software/templates/features.html` (line 44-46)
- **URL**: Links to `/software/about-us` page
- **Code**: 
  ```html
  <a href="{% url 'software:about-us' %}">{% translate "Contact" %}</a>
  ```

---

## 🔐 **User Pages**

### **6. Dashboard (Logged In Home)**
- **URL**: `/dashboard`
- **View File**: `wger/wger/core/views/misc.py` → `dashboard()` function (line 100+)
- **Template**: `wger/wger/core/templates/index.html`
- **URL Pattern**: `wger/wger/core/urls.py` line 199

### **7. Login Page**
- **URL**: `/user/login`
- **View File**: `wger/wger/core/views/user.py` → `WgerLoginView`
- **Template**: `wger/wger/core/templates/user/login.html`
- **URL Pattern**: `wger/wger/core/urls.py` line 70-76

### **8. Registration Page**
- **URL**: `/user/registration`
- **View File**: `wger/wger/core/views/user.py` → `registration()` function
- **Template**: Check `wger/wger/core/views/user.py`
- **URL Pattern**: `wger/wger/core/urls.py` line 82

### **9. Feedback Page**
- **URL**: `/feedback`
- **View File**: `wger/wger/core/views/misc.py` → `FeedbackClass` (line 108+)
- **Template**: Check `wger/wger/core/views/misc.py`
- **URL Pattern**: `wger/wger/core/urls.py` line 207-209

---

## 📁 **File Structure Summary**

```
wger/
├── wger/
│   ├── core/
│   │   ├── views/
│   │   │   ├── misc.py          # Home, Dashboard, Feedback views
│   │   │   └── user.py           # Login, Registration views
│   │   ├── urls.py               # Core URL patterns
│   │   └── templates/
│   │       ├── index.html        # Dashboard template
│   │       ├── user/
│   │       │   ├── login.html
│   │       │   └── ...
│   │       └── ...
│   │
│   └── software/
│       ├── views.py               # Features page view
│       ├── urls.py                # Software pages URLs
│       └── templates/
│           ├── features.html     # Main landing page ⭐
│           ├── about_us.html     # Contact/About page
│           ├── tos.html          # Terms of Service
│           └── api.html          # API documentation
```

---

## 🎯 **Key Files to Edit**

### **To Edit the Main Landing Page:**
- **Template**: `wger/wger/software/templates/features.html`
- **View Logic**: `wger/wger/software/views.py` → `features()` function
- **Styling**: `wger/wger/core/static/css/` and `wger/wger/core/static/scss/`

### **To Edit Contact/About Page:**
- **Template**: `wger/wger/software/templates/about_us.html`
- **View**: `wger/wger/software/urls.py` (TemplateView)

### **To Edit Navigation Menu:**
- **File**: `wger/wger/software/templates/features.html` (lines 42-75)
- Contains links for: Contact, Exercises, Mobile app, Donate, Develop, Community

### **To Edit Dashboard:**
- **Template**: `wger/wger/core/templates/index.html`
- **View**: `wger/wger/core/views/misc.py` → `dashboard()` function

---

## 🔍 **How to Find a Page**

1. **Check URL patterns**: Look in `wger/wger/urls.py` (main) or app-specific `urls.py` files
2. **Find the view**: Check the view file mentioned in the URL pattern
3. **Find the template**: Check the `template_name` in the view or `render()` calls
4. **Check templates folder**: Look in `wger/[app_name]/templates/` directory

---

## 📝 **Quick Reference**

| Page | View File | Template File | URL |
|------|-----------|---------------|-----|
| Home | `core/views/misc.py` | Redirects | `/` |
| Features | `software/views.py` | `software/templates/features.html` | `/software/features` |
| About/Contact | `software/urls.py` | `software/templates/about_us.html` | `/software/about-us` |
| Dashboard | `core/views/misc.py` | `core/templates/index.html` | `/dashboard` |
| Login | `core/views/user.py` | `core/templates/user/login.html` | `/user/login` |
| Terms | `software/urls.py` | `software/templates/tos.html` | `/software/terms-of-service` |
| API Docs | `software/urls.py` | `software/templates/api.html` | `/software/api` |
| Feedback | `core/views/misc.py` | Check view | `/feedback` |

---

## ⚠️ **Important Notes**

1. **Mobile App & Donate**: These are **external links**, not pages in the codebase
2. **Contact**: Links to the "About Us" page, not a separate contact form page
3. **Home Page**: Automatically redirects based on login status
4. **Templates**: Most pages use Django templates (`.html` files)
5. **Styling**: CSS is in `wger/core/static/css/` and compiled from SCSS in `wger/core/static/scss/`

