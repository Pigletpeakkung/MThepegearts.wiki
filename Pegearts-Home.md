Welcome to the MThepegearts wiki!
# 📚 **Wiki Pages for MThepegearts Repository**

## **🏠 Home (Wiki Homepage)**

```markdown
# 🎨 MThepegearts Portfolio Wiki

Welcome to the comprehensive documentation for Thanattsitt Santisamranwilai's portfolio website!

## 📖 **Quick Navigation**

| Section | Description |
|---------|-------------|
| [🚀 Getting Started](Getting-Started) | Installation and setup guide |
| [🏗️ Architecture](Architecture) | Project structure and design patterns |
| [🎨 Design System](Design-System) | Colors, typography, and components |
| [⚙️ Configuration](Configuration) | Settings and customization options |
| [📄 Pages Guide](Pages-Guide) | Detailed page documentation |
| [🔧 API Reference](API-Reference) | JavaScript APIs and methods |
| [📱 Responsive Design](Responsive-Design) | Mobile-first approach and breakpoints |
| [🌙 Theme System](Theme-System) | Dark/light theme implementation |
| [🔍 FAQ System](FAQ-System) | Search and filtering functionality |
| [⚡ Performance](Performance) | Optimization strategies and metrics |
| [♿ Accessibility](Accessibility) | WCAG compliance and best practices |
| [🚀 Deployment](Deployment) | Production deployment guide |
| [🐛 Troubleshooting](Troubleshooting) | Common issues and solutions |
| [📋 Changelog](Changelog) | Version history and updates |

## 🌟 **About This Portfolio**

This modern, responsive portfolio showcases:
- **AI Development** - Machine learning projects and solutions
- **Creative Design** - Branding, UI/UX, and digital art
- **Voice Acting** - Commercial and character voice work
- **Technical Consulting** - Strategy and implementation services

## 🛠️ **Built With**

- **Frontend:** HTML5, CSS3, JavaScript ES6+, Bootstrap 5
- **Design:** Glass morphism, responsive grid, custom animations
- **Features:** Dark/light themes, FAQ search, performance optimization
- **Tools:** Font Awesome, Google Fonts, Intersection Observer API

## 🎯 **Key Features**

- ✨ **Modular Architecture** - Component-based structure
- 🌙 **Dynamic Theming** - Dark/light mode with system detection
- 🔍 **Advanced FAQ** - Search, filter, and categorization
- 📱 **Mobile-First** - Responsive across all devices
- ⚡ **Performance** - Optimized loading and interactions
- ♿ **Accessible** - WCAG 2.1 AA compliant

---

*Last updated: January 2024*
```

---

## **🚀 Getting Started**

```markdown
# 🚀 Getting Started

## 📋 **Prerequisites**

Before you begin, ensure you have:
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server for development
- Git for version control
- Text editor (VS Code recommended)

## 💻 **Development Setup**

### **1. Clone the Repository**
```bash
git clone https://github.com/Pigletpeakkung/MThepegearts.git
cd MThepegearts
```

### **2. Choose a Development Server**

#### **Python (Recommended)**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

#### **Node.js**
```bash
# Install live-server globally
npm install -g live-server

# Start with live reload
live-server --port=3000 --open=/index.html
```

#### **PHP**
```bash
php -S localhost:8000
```

#### **VS Code Live Server Extension**
1. Install "Live Server" extension
2. Right-click on `index.html`
3. Select "Open with Live Server"

### **3. Open in Browser**
Navigate to:
- `http://localhost:8000` (Python/PHP)
- `http://localhost:3000` (Node.js)
- Auto-opened with VS Code Live Server

## 🔧 **Initial Configuration**

### **1. Update Personal Information**
Edit `assets/js/core/config.js`:
```javascript
export const CONFIG = {
    app: {
        name: 'Your Name Portfolio',
        domain: 'yourdomain.com',
        email: 'your.email@domain.com'
    },
    social: {
        linkedin: 'https://linkedin.com/in/yourprofile',
        github: 'https://github.com/yourusername',
        // ... update other social links
    }
};
```

### **2. Customize Content**
- **FAQ Data:** Edit `assets/data/faq.json`
- **Portfolio Projects:** Update `assets/data/portfolio.json`
- **About Content:** Modify `pages/about.html`
- **Services:** Update `pages/services.html`

### **3. Replace Images**
- Profile photos in `assets/images/`
- Project screenshots
- Logo and favicon

## 📁 **Project Structure Overview**

```
MThepegearts/
├── 📄 index.html              # Homepage
├── 📁 assets/
│   ├── 📁 css/               # Stylesheets
│   ├── 📁 js/                # JavaScript modules
│   ├── 📁 images/            # Image assets
│   └── 📁 data/              # JSON data files
├── 📁 includes/              # Reusable HTML components
├── 📁 pages/                 # Individual pages
└── 📄 README.md              # Project documentation
```

## ✅ **Verification Checklist**

- [ ] Local server running successfully
- [ ] All pages loading without errors
- [ ] Theme toggle working
- [ ] FAQ search functioning
- [ ] Contact forms accessible
- [ ] Mobile responsive design
- [ ] No console errors

## 🐛 **Common Issues**

| Issue | Solution |
|-------|----------|
| CORS errors | Use a local web server, not file:// protocol |
| Images not loading | Check file paths and case sensitivity |
| JavaScript errors | Ensure modules are properly imported |
| CSS not applying | Verify CSS file paths and syntax |

## 📚 **Next Steps**

1. Read the [Architecture Guide](Architecture)
2. Explore the [Design System](Design-System)
3. Customize the [Configuration](Configuration)
4. Review [Performance Guidelines](Performance)

---

*Need help? Check the [Troubleshooting](Troubleshooting) guide or open an issue.*
```

---

## **🏗️ Architecture**

```markdown
# 🏗️ Architecture Guide

## 📐 **Design Principles**

### **Modular Architecture**
The portfolio follows a component-based architecture with clear separation of concerns:

- **Core** - Application logic and configuration
- **Components** - Reusable UI and functionality modules  
- **Pages** - Page-specific controllers and logic
- **Assets** - Static resources organized by type

### **Progressive Enhancement**
- Base functionality works without JavaScript
- Enhanced features layer on top
- Graceful degradation for older browsers

### **Performance First**
- Lazy loading for images and components
- Code splitting for page-specific features
- Optimized asset delivery

## 🗂️ **File Organization**

### **CSS Architecture**
```
assets/css/
├── main.css           # Core styles, variables, base elements
├── components.css     # Reusable UI components
├── animations.css     # Animation definitions and keyframes
├── themes.css         # Dark/light theme variations
├── responsive.css     # Media queries and breakpoints
└── pages/
    ├── home.css      # Homepage-specific styles
    ├── faq.css       # FAQ page styles
    ├── about.css     # About page styles
    └── contact.css   # Contact page styles
```

### **JavaScript Architecture**
```
assets/js/
├── core/
│   ├── app.js        # Main application controller
│   ├── config.js     # Configuration constants
│   └── utils.js      # Utility functions and helpers
├── components/
│   ├── theme-controller.js     # Theme switching logic
│   ├── navbar-controller.js    # Navigation behavior
│   ├── scroll-animations.js    # Intersection Observer animations
│   ├── form-controller.js      # Form validation and submission
│   ├── typewriter.js          # Typewriter text effect
│   └── performance.js         # Performance optimizations
└── pages/
    ├── home.js       # Homepage interactive features
    ├── faq.js        # FAQ search and filtering
    ├── about.js      # About page functionality
    └── contact.js    # Contact form handling
```

## 🔧 **Core Components**

### **Application Controller (`app.js`)**
- Initializes all components
- Manages global state
- Handles errors and events
- Coordinates page-specific functionality

### **Configuration (`config.js`)**
- Centralized settings
- Feature toggles
- API endpoints
- Social media links
- Performance parameters

### **Utilities (`utils.js`)**
- Helper functions
- DOM manipulation utilities
- Storage management
- Device detection
- Performance helpers

## 🎨 **Component System**

### **Theme Controller**
```javascript
class ThemeController {
    // Manages dark/light theme switching
    // Persists user preference
    // Responds to system changes
}
```

### **Navigation Controller**
```javascript
class NavbarController {
    // Handles mobile navigation
    // Manages scroll effects
    // Updates active states
}
```

### **FAQ Controller**
```javascript
class FAQController {
    // Search functionality
    // Category filtering
    // Accordion interactions
    // URL parameter handling
}
```

## 🔄 **Data Flow**

### **Application Initialization**
1. **DOM Ready** → Initialize core app
2. **Load Components** → Initialize page-specific features
3. **Setup Events** → Bind global event listeners
4. **Apply Theme** → Set initial theme state
5. **Page Ready** → Dispatch ready events

### **Theme System Flow**
1. **Check Storage** → Get saved preference
2. **System Detection** → Check OS preference
3. **Apply Theme** → Update CSS properties
4. **Update UI** → Sync toggle button state
5. **Save Preference** → Persist to localStorage

### **FAQ System Flow**
1. **Load Data** → Fetch FAQ JSON
2. **Render Items** → Create DOM elements  
3. **Setup Search** → Initialize search functionality
4. **Handle Filters** → Apply category filters
5. **Update URL** → Sync with browser history

## 📦 **Module Loading Strategy**

### **Critical Path**
1. HTML structure and basic CSS
2. Core application JavaScript
3. Theme system initialization

### **Progressive Enhancement**
1. Page-specific functionality
2. Advanced animations
3. Performance optimizations
4. Analytics and tracking

### **Code Splitting**
```javascript
// Dynamic imports for page-specific code
async initializeHomePage() {
    const { HomeController } = await import('../pages/home.js');
    this.components.home = new HomeController();
}
```

## 🎯 **State Management**

### **Local State**
- Component-specific state within classes
- DOM-based state for UI interactions

### **Global State**
- Theme preference in localStorage
- Application configuration in memory
- URL parameters for shareable state

### **Event System**
```javascript
// Global event communication
document.dispatchEvent(new CustomEvent('theme:changed', { detail: { theme } }));
document.addEventListener('theme:changed', handleThemeChange);
```

## 🔐 **Security Considerations**

### **Input Validation**
- Client-side form validation
- XSS prevention in dynamic content
- Sanitization of user inputs

### **Content Security Policy**
- Restricted script sources
- Inline script limitations
- Font and image source policies

### **Privacy**
- No tracking without consent
- Local storage for preferences only
- Minimal data collection

## 📊 **Performance Architecture**

### **Loading Strategy**
1. **Critical CSS** - Inline for above-fold content
2. **JavaScript Modules** - ES6 imports with dynamic loading
3. **Images** - Lazy loading with Intersection Observer
4. **Fonts** - Preload critical fonts

### **Caching Strategy**
- **Static Assets** - Long-term caching
- **HTML Pages** - Short-term caching
- **API Responses** - Memory caching
- **User Preferences** - localStorage persistence

### **Bundle Optimization**
- **Tree Shaking** - Remove unused code
- **Code Splitting** - Load only what's needed
- **Asset Compression** - Minimize file sizes
- **CDN Integration** - Fast global delivery

---

*For implementation details, see specific component documentation.*
```

---

## **🎨 Design System**

```markdown
# 🎨 Design System

## 🎨 **Color Palette**

### **Primary Colors**
```css
/* Brand Colors */
--primary-light: #6366f1;      /* Indigo 500 - Main brand */
--primary-dark: #4f46e5;       /* Indigo 600 - Hover states */
--secondary-light: #06b6d4;    /* Cyan 500 - Accents */
--secondary-dark: #0891b2;     /* Cyan 600 - Hover states */
--accent-light: #f59e0b;       /* Amber 500 - Highlights */
--accent-dark: #d97706;        /* Amber 600 - Hover states */
```

### **Semantic Colors**
```css
/* Status Colors */
--success: #10b981;            /* Emerald 500 */
--success-dark: #059669;       /* Emerald 600 */
--warning: #f59e0b;            /* Amber 500 */
--warning-dark: #d97706;       /* Amber 600 */
--error: #ef4444;              /* Red 500 */
--error-dark: #dc2626;         /* Red 600 */
--info: #3b82f6;               /* Blue 500 */
--info-dark: #2563eb;          /* Blue 600 */
```

### **Neutral Colors**
```css
/* Light Theme */
--background-light: #ffffff;    /* Pure white */
--background-secondary: #f8fafc; /* Slate 50 */
--surface-light: #f1f5f9;      /* Slate 100 */
--text-dark: #0f172a;          /* Slate 900 */
--text-medium: #475569;        /* Slate 600 */
--text-light: #94a3b8;         /* Slate 400 */
--border-light: #e2e8f0;       /* Slate 200 */

/* Dark Theme */
--background-dark: #0f0f23;     /* Custom dark blue */
--background-secondary-dark: #1e1e3f; /* Custom dark blue */
--surface-dark: #2d2d5f;       /* Custom medium blue */
--text-light-theme: #ffffff;    /* Pure white */
--text-medium-theme: #cbd5e1;   /* Slate 300 */
--text-dark-theme: #94a3b8;     /* Slate 400 */
--border-dark: #475569;         /* Slate 600 */
```

## 🔤 **Typography**

### **Font Families**
```css
/* Primary Font - Inter (Sans-serif) */
--font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Secondary Font - JetBrains Mono (Monospace) */
--font-secondary: 'JetBrains Mono', 'Fira Code', Consolas, monospace;

/* System Fallbacks */
--font-system: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

### **Font Sizes (Fluid Typography)**
```css
/* Headings */
--font-size-h1: clamp(2.5rem, 5vw, 4rem);      /* 40-64px */
--font-size-h2: clamp(2rem, 4vw, 3rem);        /* 32-48px */
--font-size-h3: clamp(1.5rem, 3vw, 2.25rem);   /* 24-36px */
--font-size-h4: clamp(1.25rem, 2.5vw, 1.875rem); /* 20-30px */
--font-size-h5: clamp(1.125rem, 2vw, 1.5rem);  /* 18-24px */
--font-size-h6: clamp(1rem, 1.5vw, 1.25rem);   /* 16-20px */

/* Body Text */
--font-size-lg: 1.125rem;    /* 18px - Large body text */
--font-size-base: 1rem;      /* 16px - Base body text */
--font-size-sm: 0.875rem;    /* 14px - Small text */
--font-size-xs: 0.75rem;     /* 12px - Extra small text */
```

### **Font Weights**
```css
--font-weight-light: 300;
--font-weight-normal: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
```

### **Line Heights**
```css
--line-height-tight: 1.25;   /* Headings */
--line-height-normal: 1.5;   /* Body text */
--line-height-relaxed: 1.75; /* Long-form content */
```

## 📏 **Spacing System**

### **Spacing Scale**
```css
--space-xs: 0.25rem;    /* 4px */
--space-sm: 0.5rem;     /* 8px */
--space-md: 0.75rem;    /* 12px */
--space-lg: 1rem;       /* 16px */
--space-xl: 1.25rem;    /* 20px */
--space-2xl: 1.5rem;    /* 24px */
--space-3xl: 2rem;      /* 32px */
--space-4xl: 2.5rem;    /* 40px */
--space-5xl: 3rem;      /* 48px */
--space-6xl: 4rem;      /* 64px */
--space-8xl: 6rem;      /* 96px */
--space-10xl: 8rem;     /* 128px */
```

### **Component Spacing**
```css
/* Sections */
--section-padding-y: clamp(3rem, 8vw, 6rem);
--section-padding-x: clamp(1rem, 5vw, 2rem);

/* Cards */
--card-padding: clamp(1.5rem, 4vw, 2.5rem);
--card-gap: clamp(1rem, 3vw, 2rem);

/* Forms */
--form-element-spacing: 1rem;
--form-group-spacing: 1.5rem;
```

## 📐 **Layout System**

### **Container Widths**
```css
--container-sm: 576px;
--container-md: 768px;
--container-lg: 992px;
--container-xl: 1200px;
--container-xxl: 1400px;
--container-max: 1600px;
```

### **Breakpoints**
```css
/* Mobile First Breakpoints */
--breakpoint-xs: 0px;
--breakpoint-sm: 576px;
--breakpoint-md: 768px;
--breakpoint-lg: 992px;
--breakpoint-xl: 1200px;
--breakpoint-xxl: 1400px;
```

### **Grid System**
```css
/* CSS Grid Templates */
--grid-sidebar: 300px 1fr;
--grid-three-col: repeat(3, 1fr);
--grid-four-col: repeat(4, 1fr);
--grid-auto-fit: repeat(auto-fit, minmax(300px, 1fr));
```

## 🎭 **Visual Effects**

### **Shadows**
```css
/* Elevation Shadows */
--shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
--shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
--shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);

/* Colored Shadows */
--shadow-primary: 0 10px 15px -3px rgba(99, 102, 241, 0.1);
--shadow-secondary: 0 10px 15px -3px rgba(6, 182, 212, 0.1);
```

### **Gradients**
```css
/* Brand Gradients */
--gradient-primary: linear-gradient(135deg, var(--primary-light) 0%, var(--secondary-light) 100%);
--gradient-hero: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
--gradient-card: linear-gradient(145deg, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0.05) 100%);

/* Background Gradients */
--gradient-radial: radial-gradient(ellipse at center, var(--primary-light) 0%, transparent 70%);
```

### **Glass Morphism**
```css
/* Glass Card Effect */
.glass-card {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(20px);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 16px;
}

/* Dark Theme Glass */
[data-theme="dark"] .glass-card {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
}
```

### **Border Radius**
```css
--radius-sm: 0.375rem;    /* 6px */
--radius-md: 0.5rem;      /* 8px */
--radius-lg: 0.75rem;     /* 12px */
--radius-xl: 1rem;        /* 16px */
--radius-2xl: 1.5rem;     /* 24px */
--radius-full: 9999px;    /* Fully rounded */
```

## 🎬 **Animation System**

### **Timing Functions**
```css
--ease-linear: linear;
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
--ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

### **Duration**
```css
--duration-fast: 150ms;
--duration-normal: 300ms;
--duration-slow: 500ms;
--duration-slower: 750ms;
```

### **Common Animations**
```css
/* Fade In Up */
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Scale In */
@keyframes scaleIn {
    from {
        opacity: 0;
        transform: scale(0.9);
    }
    to {
        opacity: 1;
        transform: scale(1);
    }
}

/* Slide In Right */
@keyframes slideInRight {
    from {
        opacity: 0;
        transform: translateX(30px);
    }
    to {
        opacity: 1;
        transform: translateX(0);
    }
}
```

## 🧩 **Component Tokens**

### **Buttons**
```css
/* Button Sizing */
--btn-padding-sm: 0.5rem 1rem;
--btn-padding-md: 0.75rem 1.5rem;
--btn-padding-lg: 1rem 2rem;

/* Button Heights */
--btn-height-sm: 2rem;
--btn-height-md: 2.5rem;
--btn-height-lg: 3rem;
```

### **Forms**
```css
/* Input Styling */
--input-height: 2.75rem;
--input-padding: 0.75rem 1rem;
--input-border-width: 1px;
--input-border-radius: var(--radius-md);
```

### **Cards**
```css
/* Card Styling */
--card-border-radius: var(--radius-xl);
--card-padding: clamp(1.5rem, 4vw, 2.5rem);
--card-shadow: var(--shadow-lg);
```

## 📱 **Responsive Design Tokens**

### **Mobile (< 768px)**
```css
--mobile-padding: 1rem;
--mobile-font-scale: 0.9;
--mobile-line-height: 1.4;
```

### **Tablet (768px - 1024px)**
```css
--tablet-padding: 1.5rem;
--tablet-font-scale: 1;
--tablet-line-height: 1.5;
```

### **Desktop (> 1024px)**
```css
--desktop-padding: 2rem;
--desktop-font-scale: 1.1;
--desktop-line-height: 1.6;
```

## 🎯 **Usage Guidelines**

### **Color Usage**
- **Primary** - Main CTAs, links, brand elements
- **Secondary** - Supporting elements, icons, borders
- **Accent** - Highlights, notifications, special content
- **Semantic** - Status messages, alerts, confirmations

### **Typography Hierarchy**
- **H1** - Page titles, hero sections
- **H2** - Section headings
- **H3** - Subsection headings
- **H4-H6** - Component headings
- **Body** - Paragraph text, descriptions
- **Small** - Captions, metadata, secondary information

### **Spacing Rules**
- **Consistent Scale** - Always use predefined spacing values
- **Vertical Rhythm** - Maintain consistent spacing between elements
- **Responsive Spacing** - Adjust spacing for different screen sizes
- **Component Spacing** - Internal vs external spacing consistency

---

*This design system ensures consistency and maintainability across the entire portfolio.*
```
## **⚙️ Configuration**

```markdown
# ⚙️ Configuration Guide

## 🎯 **Core Configuration (`assets/js/core/config.js`)**

### **Application Settings**
```javascript
export const CONFIG = {
    // Basic app information
    app: {
        name: 'Thanattsitt Portfolio',
        version: '2.0.0',
        author: 'Thanattsitt Santisamranwilai',
        domain: 'pegearts.com',
        email: 'Thanattsitt.info@yahoo.co.uk'
    },

    // Performance tuning
    performance: {
        debounceDelay: 300,        // Input debouncing (ms)
        throttleDelay: 100,        // Scroll throttling (ms)
        intersectionThreshold: 0.15, // Intersection observer
        imageLoadingDelay: 100     // Image lazy loading delay
    },

    // Animation settings
    animations: {
        duration: {
            fast: 200,
            normal: 300,
            slow: 500,
            extraSlow: 1000
        },
        easing: {
            smooth: 'cubic-bezier(0.4, 0, 0.2, 1)',
            bounce: 'cubic-bezier(0.68, -0.55, 0.265, 1.55)',
            linear: 'linear'
        }
    }
};
```

### **Social Media Links**
```javascript
social: {
    linkedin: 'https://www.linkedin.com/in/thanattsitt-s',
    github: 'https://github.com/Pigletpeakkung',
    email: 'Thanattsitt.info@yahoo.co.uk',
    threads: 'https://www.threads.net/@thanattsitt.s',
    linktree: 'https://linktr.ee/ThanttEzekiel',
    paypal: 'https://paypal.me/@thanattsittS',
    buymeacoffee: 'https://buymeacoffee.com/thanattsitts'
}
```

### **Feature Toggles**
```javascript
features: {
    analytics: true,         // Enable analytics tracking
    serviceWorker: true,     // PWA service worker
    lazyLoading: true,       // Image lazy loading
    prefetch: true,          // Resource prefetching
    darkMode: true,          // Dark/light theme toggle
    animations: true         // CSS/JS animations
}
```

## 🎨 **Theme Configuration**

### **Theme Settings**
```javascript
theme: {
    storageKey: 'pegearts-theme',    // localStorage key
    defaultTheme: 'light',           // Default theme
    transitionDuration: 300,         // Theme transition (ms)
    systemPreference: true           // Follow OS theme
}
```

### **Custom Theme Colors (CSS)**
```css
/* Light Theme */
:root {
    --primary-light: #6366f1;
    --secondary-light: #06b6d4;
    --accent-light: #f59e0b;
    /* ... other light theme colors */
}

/* Dark Theme */
[data-theme="dark"] {
    --primary-light: #8b5cf6;
    --secondary-light: #06b6d4;
    --accent-light: #fbbf24;
    /* ... other dark theme colors */
}
```

## 📄 **Page-Specific Configuration**

### **Homepage Settings**
```javascript
pages: {
    home: {
        typewriter: {
            texts: [
                'AI Creative Designer',
                'Digital Innovator',
                'Machine Learning Engineer',
                'Creative Technologist',
                'Voice Actor & Producer',
                'Art Director'
            ],
            speed: 80,           // Typing speed (ms per character)
            deleteSpeed: 50,     // Delete speed (ms per character)
            delay: 2000          // Delay between texts (ms)
        },
        particles: {
            count: 50,          // Number of particles
            speed: 2,           // Animation speed
            size: 3             // Particle size
        }
    }
}
```

### **FAQ Page Settings**
```javascript
faq: {
    categories: ['all', 'ai', 'design', 'voice', 'services', 'technical'],
    searchDelay: 300,        // Search input debounce
    maxResults: 50,          // Maximum search results
    highlightMatches: true,  // Highlight search terms
    autoExpand: false        // Auto-expand accordion items
}
```

### **Contact Form Settings**
```javascript
contact: {
    validation: {
        email: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,  // Email regex
        phone: /^[\+]?[1-9][\d]{0,15}$/       // Phone regex
    },
    submission: {
        timeout: 10000,      // Form submission timeout
        retryAttempts: 3,    // Retry failed submissions
        showProgress: true   // Show submission progress
    }
}
```

## 🌐 **API Configuration**

### **API Settings**
```javascript
api: {
    baseUrl: process.env.NODE_ENV === 'production' 
        ? 'https://pegearts.com' 
        : 'http://localhost:3001',
    endpoints: {
        contact: '/api/contact',
        portfolio: '/api/portfolio',
        testimonials: '/api/testimonials'
    },
    timeout: 10000          // Request timeout (ms)
}
```

### **Environment Variables**
```bash
# Production
NODE_ENV=production
API_BASE_URL=https://pegearts.com
ANALYTICS_ID=your-analytics-id
CONTACT_ENDPOINT=https://formspree.io/your-form-id

# Development
NODE_ENV=development
API_BASE_URL=http://localhost:3001
ANALYTICS_ID=
CONTACT_ENDPOINT=http://localhost:3001/contact
```

## 📱 **Responsive Breakpoints**

```javascript
breakpoints: {
    xs: 0,           // Extra small devices
    sm: 576,         // Small devices (landscape phones)
    md: 768,         // Medium devices (tablets)
    lg: 992,         // Large devices (desktops)
    xl: 1200,        // Extra large devices
    xxl: 1400        // Extra extra large devices
}
```

## 📊 **Analytics Configuration**

### **Google Analytics**
```javascript
// Add to your HTML head
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'GA_TRACKING_ID');
</script>
```

### **Custom Event Tracking**
```javascript
// Track custom events
function trackEvent(action, category, label, value) {
    if (CONFIG.features.analytics && typeof gtag !== 'undefined') {
        gtag('event', action, {
            event_category: category,
            event_label: label,
            value: value
        });
    }
}

// Usage examples
trackEvent('click', 'navigation', 'about_page');
trackEvent('submit', 'contact_form', 'consultation_request');
trackEvent('download', 'portfolio', 'project_demo');
```

## 🔧 **Development Configuration**

### **Local Development**
```javascript
// Override config for development
if (process.env.NODE_ENV === 'development') {
    CONFIG.features.analytics = false;
    CONFIG.animations.duration.normal = 100; // Faster animations
    CONFIG.performance.debounceDelay = 100;  // Less debouncing
}
```

### **Debug Mode**
```javascript
// Enable debug logging
CONFIG.debug = {
    enabled: process.env.NODE_ENV === 'development',
    logLevel: 'info', // 'error', 'warn', 'info', 'debug'
    showPerformanceMetrics: true
};
```

## 🎭 **Content Configuration**

### **Portfolio Data (`assets/data/portfolio.json`)**
```json
{
    "featured": [
        {
            "id": "ai-voice-synthesis",
            "title": "AI Voice Synthesis Platform",
            "description": "Advanced voice cloning and synthesis system using deep learning",
            "category": "ai",
            "technologies": ["Python", "TensorFlow", "React", "Node.js"],
            "image": "/assets/images/portfolio/ai-voice.jpg",
            "demo_url": "https://demo.example.com",
            "github_url": "https://github.com/username/repo",
            "featured": true
        }
    ],
    "categories": {
        "ai": "AI & Machine Learning",
        "design": "Creative Design",
        "voice": "Voice Acting",
        "web": "Web Development"
    }
}
```

### **FAQ Data (`assets/data/faq.json`)**
```json
{
    "categories": [
        {
            "id": "ai",
            "name": "AI & Machine Learning",
            "faqs": [
                {
                    "id": "ai-training-approach",
                    "question": "How do you approach AI training projects?",
                    "answer": "I follow a structured methodology...",
                    "tags": ["ai", "training", "methodology"],
                    "priority": 1
                }
            ]
        }
    ]
}
```

## 🔐 **Security Configuration**

### **Content Security Policy**
```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self' 'unsafe-inline' https://www.googletagmanager.com; 
               style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; 
               font-src 'self' https://fonts.gstatic.com; 
               img-src 'self' data: https:; 
               connect-src 'self' https://formspree.io;">
```

### **Privacy Settings**
```javascript
privacy: {
    cookieConsent: true,     // Show cookie consent
    analytics: 'opt-in',     // Analytics consent type
    dataRetention: 365,      // Days to retain analytics data
    anonymizeIP: true        // Anonymize user IP addresses
}
```

## 📋 **Customization Checklist**

### **Before Going Live**
- [ ] Update personal information in `config.js`
- [ ] Replace social media links
- [ ] Update FAQ content in `faq.json`
- [ ] Add your portfolio projects
- [ ] Replace placeholder images
- [ ] Configure contact form endpoint
- [ ] Set up analytics tracking
- [ ] Update meta tags and SEO data
- [ ] Test all functionality
- [ ] Optimize images and assets

### **Optional Enhancements**
- [ ] Add blog functionality
- [ ] Implement newsletter signup
- [ ] Add client testimonials
- [ ] Create case study pages
- [ ] Add multi-language support
- [ ] Integrate CMS system
- [ ] Add e-commerce functionality
- [ ] Implement user authentication

## 🧪 **Testing Configuration**

### **Browser Testing**
```javascript
// Feature detection
const browserSupport = {
    intersectionObserver: 'IntersectionObserver' in window,
    customProperties: CSS.supports('color', 'var(--primary)'),
    gridLayout: CSS.supports('display', 'grid'),
    backdropFilter: CSS.supports('backdrop-filter', 'blur(10px)')
};
```

### **Performance Testing**
```javascript
// Performance monitoring
if (CONFIG.debug.showPerformanceMetrics) {
    window.addEventListener('load', () => {
        const perfData = performance.getEntriesByType('navigation')[0];
        console.log('Page Load Time:', perfData.loadEventEnd - perfData.fetchStart);
    });
}
```

---

*Remember to update configuration values before deployment and keep sensitive information in environment variables.*
```

---

## **🔍 FAQ System**

```markdown
# 🔍 FAQ System

## 📖 **Overview**

The FAQ system provides a powerful, searchable, and filterable knowledge base with the following features:
- **Real-time search** with keyword highlighting
- **Category filtering** by expertise area
- **Accordion interface** with smooth animations
- **URL deep linking** to specific questions
- **Keyboard navigation** for accessibility
- **Mobile-responsive design**

## 🏗️ **Architecture**

### **Core Components**
```
FAQ System/
├── 📄 faq.html                 # FAQ page template
├── 📄 assets/css/pages/faq.css # FAQ-specific styles
├── 📄 assets/js/pages/faq.js   # FAQ controller logic
└── 📄 assets/data/faq.json     # FAQ content data
```

### **Data Flow**
1. **Load FAQ Data** → Fetch from JSON or API
2. **Initialize Controller** → Set up search and filters
3. **Render Items** → Create accordion elements
4. **Handle Interactions** → Search, filter, expand/collapse
5. **Update URL** → Sync browser history

## 📊 **Data Structure**

### **FAQ JSON Format**
```json
{
    "categories": [
        {
            "id": "ai",
            "name": "AI & Machine Learning",
            "description": "Questions about AI development and ML services",
            "faqs": [
                {
                    "id": "unique-question-id",
                    "question": "How do you approach AI training projects?",
                    "answer": "I follow a structured methodology including...",
                    "tags": ["ai", "training", "methodology", "machine-learning"],
                    "priority": 1,
                    "lastUpdated": "2024-01-15",
                    "relatedQuestions": ["ai-model-types", "technical-requirements"]
                }
            ]
        }
    ],
    "metadata": {
        "lastUpdated": "2024-01-16",
        "version": "1.0",
        "totalFAQs": 12,
        "categories": 5
    }
}
```

### **Category Structure**
| Category | ID | Description | Icon |
|----------|----|-----------| -----|
| All Questions | `all` | Show all FAQs | `fa-list` |
| AI & ML | `ai` | Artificial intelligence topics | `fa-brain` |
| Creative Design | `design` | Design and branding questions | `fa-palette` |
| Voice Acting | `voice` | Voice-over and audio services | `fa-microphone` |
| Services | `services` | General service information | `fa-cog` |
| Technical | `technical` | Technical implementation details | `fa-code` |

## 🔧 **Controller API (`FAQController`)**

### **Initialization**
```javascript
import { FAQController } from '/assets/js/pages/faq.js';

// Initialize FAQ controller
const faqController = new FAQController({
    container: '.faq-section',
    searchInput: '#faqSearch',
    categories: ['all', 'ai', 'design', 'voice', 'services', 'technical']
});
```

### **Public Methods**
```javascript
// Search functionality
faqController.search('AI training');
faqController.clearSearch();

// Category filtering
faqController.filterByCategory('ai');
faqController.showAllCategories();

// FAQ management
faqController.openFAQById('ai-training-approach');
faqController.closeFAQById('ai-training-approach');
faqController.expandAll();
faqController.collapseAll();

// Data access
const stats = faqController.getStats();
const currentFilter = faqController.getCurrentFilter();
```

### **Event System**
```javascript
// Listen for FAQ events
document.addEventListener('faq:search', (event) => {
    console.log('Search term:', event.detail.searchTerm);
    console.log('Results count:', event.detail.resultsCount);
});

document.addEventListener('faq:filtered', (event) => {
    console.log('Category:', event.detail.category);
    console.log('Filtered count:', event.detail.count);
});

document.addEventListener('faq:toggle', (event) => {
    console.log('FAQ toggled:', event.detail.item);
    console.log('Is active:', event.detail.isActive);
});
```

## 🔍 **Search Functionality**

### **Search Features**
- **Real-time Results** - Updates as you type
- **Fuzzy Matching** - Finds partial matches
- **Multi-field Search** - Searches questions, answers, and tags
- **Keyword Highlighting** - Highlights matching terms
- **Search Persistence** - Maintains search state

### **Search Implementation**
```javascript
handleSearch(event) {
    const searchTerm = event.target.value.toLowerCase().trim();
    this.searchTerm = searchTerm;
    
    this.filteredData = this.faqData.filter(faq => {
        // Search in question
        const questionMatch = faq.question.toLowerCase().includes(searchTerm);
        
        // Search in answer
        const answerMatch = faq.answer.toLowerCase().includes(searchTerm);
        
        // Search in tags
        const tagMatch = faq.tags && faq.tags.some(tag => 
            tag.toLowerCase().includes(searchTerm)
        );
        
        return questionMatch || answerMatch || tagMatch;
    });
    
    this.renderResults();
}
```

### **Search Optimization**
```javascript
// Debounced search for performance
const debouncedSearch = Utils.debounce(
    this.handleSearch.bind(this), 
    CONFIG.pages.faq.searchDelay
);

searchInput.addEventListener('input', debouncedSearch);
```

## 🎛️ **Category Filtering**

### **Filter Implementation**
```javascript
filterByCategory(category) {
    this.currentCategory = category;
    
    this.filteredData = this.faqData.filter(faq => {
        const categoryMatch = category === 'all' || faq.category === category;
        const searchMatch = !this.searchTerm || this.matchesSearch(faq);
        
        return categoryMatch && searchMatch;
    });
    
    this.renderResults();
    this.updateURL();
}
```

### **Active State Management**
```javascript
updateActiveCategory(activeButton) {
    // Remove active class from all buttons
    this.categoryButtons.forEach(button => {
        button.classList.remove('active');
        button.setAttribute('aria-pressed', 'false');
    });
    
    // Add active class to current button
    activeButton.classList.add('active');
    activeButton.setAttribute('aria-pressed', 'true');
}
```

## 🎨 **UI Components**

### **FAQ Item Structure**
```html
<div class="faq-item glass-card" data-category="ai" data-faq-id="ai-training">
    <div class="faq-question" role="button" tabindex="0" aria-expanded="false">
        <h3>How do you approach AI training projects?</h3>
        <i class="fas fa-chevron-down faq-question-icon" aria-hidden="true"></i>
    </div>
    <div class="faq-answer" aria-hidden="true">
        <div class="faq-answer-content">
            <p>I follow a structured methodology...</p>
        </div>
    </div>
</div>
```

### **Search Interface**
```html
<div class="faq-search glass-card">
    <div class="search-input-container">
        <i class="fas fa-search"></i>
        <input type="text" 
               id="faqSearch" 
               placeholder="Search FAQs..." 
               class="form-control"
               aria-label="Search frequently asked questions">
    </div>
</div>
```

### **Category Filters**
```html
<div class="faq-categories">
    <button class="category-btn active" data-category="all" aria-pressed="true">
        <i class="fas fa-list"></i>
        All Questions
    </button>
    <button class="category-btn" data-category="ai" aria-pressed="false">
        <i class="fas fa-brain"></i>
        AI & ML
    </button>
    <!-- More categories... -->
</div>
```

## ♿ **Accessibility Features**

### **Keyboard Navigation**
- **Tab Navigation** - All interactive elements focusable
- **Arrow Keys** - Navigate between FAQ items
- **Enter/Space** - Activate buttons and expand items
- **Escape** - Clear search, close expanded items

### **Screen Reader Support**
- **ARIA Labels** - Descriptive labels for all controls
- **ARIA States** - `aria-expanded`, `aria-pressed`, `aria-hidden`
- **Role Attributes** - Proper semantic roles
- **Live Regions** - Announce search results and changes

### **Implementation**
```javascript
// Keyboard navigation handler
handleKeyboardNavigation(event) {
    const focusedFAQ = event.target.closest('.faq-item');
    if (!focusedFAQ) return;
    
    const faqItems = Array.from(this.elements.faqItems);
    const currentIndex = faqItems.indexOf(focusedFAQ);
    
    let targetIndex = -1;
    
    switch (event.key) {
        case 'ArrowDown':
            event.preventDefault();
            targetIndex = (currentIndex + 1) % faqItems.length;
            break;
        case 'ArrowUp':
            event.preventDefault();
            targetIndex = (currentIndex - 1 + faqItems.length) % faqItems.length;
            break;
        case 'Home':
            event.preventDefault();
            targetIndex = 0;
            break;
        case 'End':
            event.preventDefault();
            targetIndex = faqItems.length - 1;
            break;
    }
    
    if (targetIndex >= 0) {
        faqItems[targetIndex].querySelector('.faq-question').focus();
    }
}
```

## 🔗 **URL Integration**

### **Deep Linking**
```javascript
// Link to specific FAQ
https://pegearts.com/pages/faq.html#ai-training-approach

// Link with category filter
https://pegearts.com/pages/faq.html?category=ai

// Combined linking
https://pegearts.com/pages/faq.html?category=ai#ai-training-approach
```

### **URL State Management**
```javascript
handleURLHash() {
    const hash = window.location.hash.substring(1);
    const categoryParam = Utils.getQueryParam('category');
    
    // Apply category filter
    if (categoryParam) {
        this.filterByCategory(categoryParam);
    }
    
    // Open specific FAQ
    if (hash) {
        setTimeout(() => {
            const faqItem = document.querySelector(`[data-faq-id="${hash}"]`);
            if (faqItem) {
                this.openFAQ(faqItem);
                Utils.scrollTo(faqItem, 100);
            }
        }, 500);
    }
}

// Update URL when filtering
updateURL() {
    if (this.currentCategory !== 'all') {
        Utils.setQueryParam('category', this.currentCategory);
    } else {
        const url = new URL(window.location);
        url.searchParams.delete('category');
        window.history.replaceState({}, '', url);
    }
}
```

## 📱 **Mobile Optimization**

### **Touch Interactions**
- **Tap Targets** - Minimum 44px touch targets
- **Swipe Gestures** - Swipe to navigate categories
- **Pull to Refresh** - Refresh FAQ data
- **Touch Feedback** - Visual feedback on touch

### **Mobile Layout**
```css
/* Mobile-specific FAQ styles */
@media (max-width: 768px) {
    .faq-categories {
        overflow-x: auto;
        padding-bottom: 0.5rem;
    }
    
    .category-btn {
        white-space: nowrap;
        min-width: auto;
    }
    
    .faq-search {
        margin: 1rem 0;
    }
    
    .faq-item {
        margin-bottom: 1rem;
    }
    
    .faq-question h3 {
        font-size: 1.1rem;
        line-height: 1.4;
    }
}
```

## 🎨 **Styling & Animation**

### **Accordion Animation**
```css
.faq-answer {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease-out, padding 0.3s ease-out;
}

.faq-item.active .faq-answer {
    max-height: 1000px;
    transition: max-height 0.5s ease-in, padding 0.3s ease-in;
}

.faq-question-icon {
    transition: transform 0.3s ease;
}

.faq-item.active .faq-question-icon {
    transform: rotate(180deg);
}
```

### **Search Highlighting**
```css
mark {
    background: linear-gradient(120deg, 
        rgba(var(--primary-light-rgb), 0.3) 0%, 
        rgba(var(--secondary-light-rgb), 0.3) 100%);
    color: inherit;
    padding: 2px 4px;
    border-radius: 3px;
}
```

## 📊 **Performance Optimization**

### **Virtual Scrolling** (For large datasets)
```javascript
// Implement virtual scrolling for 100+ FAQs
class VirtualScrollFAQ {
    constructor(container, itemHeight = 120) {
        this.container = container;
        this.itemHeight = itemHeight;
        this.visibleItems = Math.ceil(window.innerHeight / itemHeight) + 2;
    }
    
    renderVisibleItems(startIndex, endIndex) {
        // Only render FAQs currently in viewport
    }
}
```

### **Search Optimization**
```javascript
// Use web workers for complex search operations
const searchWorker = new Worker('/assets/js/workers/faq-search.js');

searchWorker.postMessage({
    searchTerm: query,
    faqData: this.faqData
});

searchWorker.onmessage = (event) => {
    this.filteredData = event.data.results;
    this.renderResults();
};
```

## 🧪 **Testing**

### **Unit Tests**
```javascript
describe('FAQController', () => {
    let controller;
    
    beforeEach(() => {
        controller = new FAQController();
    });
    
    test('should filter by category', () => {
        controller.filterByCategory('ai');
        expect(controller.currentCategory).toBe('ai');
    });
    
    test('should search FAQ content', () => {
        const results = controller.search('training');
        expect(results.length).toBeGreaterThan(0);
    });
});
```

### **Integration Tests**
```javascript
// Test FAQ system integration
test('FAQ search and filter integration', async () => {
    const page = await browser.newPage();
    await page.goto('/pages/faq.html');
    
    // Test search
    await page.type('#faqSearch', 'AI training');
    await page.waitForSelector('.faq-item');
    
    // Test category filter
    await page.click('[data-category="ai"]');
    await page.waitForSelector('.faq-item[data-category="ai"]');
});
```

---

*The FAQ system is designed to be highly customizable and can be easily adapted for different content types and use cases.*
```

---

## **⚡ Performance**

```markdown
# ⚡ Performance Optimization

## 🎯 **Performance Goals**

### **Core Web Vitals Targets**
- **Largest Contentful Paint (LCP):** < 2.5 seconds
- **First Input Delay (FID):** < 100 milliseconds  
- **Cumulative Layout Shift (CLS):** < 0.1
- **First Contentful Paint (FCP):** < 1.8 seconds
- **Time to Interactive (TTI):** < 5 seconds

### **Lighthouse Score Targets**
- **Performance:** 95+ / 100
- **Accessibility:** 100 / 100
- **Best Practices:** 95+ / 100
- **SEO:** 100 / 100

## 🚀 **Loading Strategy**

### **Critical Path Optimization**
```html
<!-- 1. Critical CSS inline -->
<style>
    /* Inline critical above-the-fold CSS */
    body { font-family: Inter, sans-serif; margin: 0; }
    .hero { min-height: 100vh; display: flex; align-items: center; }
</style>

<!-- 2. Preload key resources -->
<link rel="preload" href="/assets/fonts/Inter-Regular.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/assets/css/main.css" as="style">
<link rel="preload" href="/assets/js/core/app.js" as="script">

<!-- 3. DNS prefetch for external domains -->
<link rel="dns-prefetch" href="//fonts.googleapis.com">
<link rel="dns-prefetch" href="//cdnjs.cloudflare.com">
```

### **Resource Loading Priorities**
1. **Critical Resources** (render-blocking)
   - Critical CSS (inline)
   - Core fonts (preloaded)
   - Essential JavaScript modules

2. **Important Resources** (high priority)
   - Main CSS files
   - Core application JavaScript
   - Hero section images

3. **Deferred Resources** (low priority)
   - Non-critical images
   - Analytics scripts
   - Social media embeds

## 📦 **Asset Optimization**

### **Image Optimization**
```javascript
class ImageOptimizer {
    // Modern format detection
    static async supportsWebP() {
        const webP = new Image();
        return new Promise(resolve => {
            webP.onload = webP.onerror = () => resolve(webP.height === 2);
            webP.src = 'data:image/webp;base64,UklGRjoAAABXRUJQVlA4IC4AAACyAgCdASoCAAIALmk0mk0iIiIiIgBoSygABc6WWgAA/veff/0PP8bA//LwYAAA';
        });
    }

    // Responsive image loading
    static createResponsiveImage(src, alt, sizes) {
        return `
            <picture>
                <source srcset="${src.replace('.jpg', '.webp')}" type="image/webp">
                <img src="${src}" 
                     alt="${alt}" 
                     sizes="${sizes}"
                     loading="lazy"
                     decoding="async">
            </picture>
        `;
    }
}
```

### **Font Loading Strategy**
```css
/* Font display optimization */
@font-face {
    font-family: 'Inter';
    font-style: normal;
    font-weight: 400;
    font-display: swap; /* Immediate fallback, swap when loaded */
    src: url('/assets/fonts/Inter-Regular.woff2') format('woff2'),
         url('/assets/fonts/Inter-Regular.woff') format('woff');
}

/* Preload critical font variants */
/* <link rel="preload" href="/assets/fonts/Inter-Regular.woff2" as="font" type="font/woff2" crossorigin> */
/* <link rel="preload" href="/assets/fonts/Inter-Medium.woff2" as="font" type="font/woff2" crossorigin> */
```