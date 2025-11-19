# Frontend Technologies Used in wger Project

## 🎨 **Frontend Stack Overview**

This project uses a **hybrid approach** combining traditional server-side rendering with modern JavaScript libraries and React components.

---

## 📦 **Core Technologies**

### **Backend Template Engine**
- **Django Templates** - Server-side rendering with Jinja2-like syntax
- **Django Compressor** - Minifies and compresses CSS/JS files

### **CSS Framework & Styling**
- **Bootstrap 5.3.8** - Main CSS framework
- **Sass/SCSS** - CSS preprocessor for custom styling
- **Custom SCSS** - Located in `wger/core/static/scss/main.scss`
- **Font Awesome** - Icon library (`fontawesomefree`)

### **JavaScript Libraries**

#### **Core Libraries:**
1. **jQuery 3.7.1** - DOM manipulation and AJAX
2. **Bootstrap JS 5.3.8** - Bootstrap JavaScript components
3. **Popper.js 2.11.8** - Tooltip and popover positioning
4. **HTMX 2.0.8** - Modern HTML interactions (AJAX without writing JS)

#### **UI Enhancement Libraries:**
5. **DataTables.net BS5 2.3.5** - Advanced tables with sorting, filtering
6. **Devbridge Autocomplete 1.5.0** - Autocomplete/autosuggest functionality
7. **Masonry Layout 4.2.2** - Grid layout library (Pinterest-style layouts)

### **React Components** (Partial)
- **@wger-project/react-components 25.11.17** - Custom React components
  - Used for specific interactive features
  - Loaded as ES modules (`type="module"`)
  - Located in `node/@wger-project/react-components/build/`

---

## 🏗️ **Architecture Pattern**

### **Hybrid Approach:**
- **Server-Side Rendering (SSR)**: Django templates render HTML on the server
- **Progressive Enhancement**: JavaScript adds interactivity on top of server-rendered HTML
- **Component-Based**: React components for complex interactive features
- **HTMX Integration**: Modern AJAX without heavy JavaScript frameworks

### **Template Structure:**
```
Django Templates (HTML)
    ↓
Bootstrap CSS (Compiled from SCSS)
    ↓
jQuery + HTMX (Interactivity)
    ↓
React Components (Complex UI)
```

---

## 📁 **File Structure**

```
wger/
├── wger/core/static/
│   ├── scss/
│   │   └── main.scss              # Main SCSS file (compiles to bootstrap-compiled.css)
│   ├── css/
│   │   ├── bootstrap-compiled.css # Compiled Bootstrap CSS
│   │   ├── bootstrap-custom.css  # Custom CSS overrides
│   │   └── workout-manager.css   # Application-specific CSS
│   └── js/
│       └── nutrition.js           # Custom JavaScript
│
├── wger/core/templates/           # Django templates
│   ├── template.html              # Main template
│   └── base.html                  # Base template
│
└── package.json                    # Node.js dependencies
```

---

## 🔧 **Build Process**

1. **SCSS Compilation**: 
   ```bash
   npm run build:css:sass
   ```
   Compiles `main.scss` → `bootstrap-compiled.css`

2. **Django Compressor**: 
   - Automatically minifies and combines CSS/JS files
   - Uses `{% compress css %}` and `{% compress js %}` tags

---

## 🎯 **Key Features**

### **Why This Stack?**

1. **Bootstrap 5**: Provides responsive grid, components, and utilities
2. **jQuery**: Legacy support and DOM manipulation
3. **HTMX**: Modern AJAX without complex JavaScript
4. **React Components**: For complex interactive features (selective use)
5. **Sass**: Customizable Bootstrap theme with variables

### **No Full React/Vue/Angular**
- This is **NOT** a Single Page Application (SPA)
- Uses traditional multi-page navigation
- React is used selectively for specific components

---

## 📚 **Dependencies Summary**

### **Production Dependencies:**
- `bootstrap@5.3.8`
- `jquery@^3.7.1`
- `htmx.org@^2.0.8`
- `@popperjs/core@^2.11.8`
- `datatables.net-bs5@^2.3.5`
- `devbridge-autocomplete@^1.5.0`
- `masonry-layout@^4.2.2`

### **Dev Dependencies:**
- `sass@^1.94.1` (for SCSS compilation)
- `@wger-project/react-components@25.11.17`

---

## 🚀 **Modern vs Traditional**

| Aspect | Technology | Purpose |
|--------|-----------|---------|
| **Styling** | Bootstrap 5 + SCSS | Responsive design |
| **Interactivity** | HTMX + jQuery | AJAX & DOM manipulation |
| **Complex UI** | React Components | Advanced features |
| **Templates** | Django Templates | Server-side rendering |
| **Build Tool** | Sass CLI | CSS compilation |

---

## 💡 **Summary**

**Frontend Type**: Multi-page application with progressive enhancement

**Primary Stack**: Django Templates + Bootstrap 5 + jQuery + HTMX

**Modern Additions**: React components (selective), HTMX for AJAX

**Build Process**: SCSS → CSS compilation, Django compressor for minification

This is a **traditional server-rendered web application** with modern JavaScript enhancements, not a full SPA framework.

