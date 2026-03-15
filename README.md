# Ecolytiq 🌿

[![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-181717?style=for-the-badge&logo=github)](https://rexdeus92.github.io/ecolytiq)

**Lower Your Bills. Save the Planet.**

A modern, conversion-optimized SaaS landing page for an AI-powered smart home energy optimization platform. Ecolytiq helps homeowners reduce energy consumption by up to 35% through real-time monitoring and intelligent automation.

**🌐 Live Demo:** [https://rexdeus92.github.io/ecolytiq](https://rexdeus92.github.io/ecolytiq)

## ✨ Features

- **Responsive Design** - Mobile-first, works on all devices
- **Modern UI** - Clean design with green eco-friendly theme
- **Scroll Animations** - Fade-in animations on scroll
- **Interactive Dashboard Mockup** - CSS-only dashboard visualization
- **Feature Cards** - Highlighting key product features
- **How It Works** - Step-by-step process explanation
- **Testimonials** - Customer success stories
- **Contact Form** - Email capture with validation
- **Mobile Navigation** - Smooth hamburger menu

## 🛠️ Tech Stack

- **HTML5** - Semantic, accessible markup
- **CSS3** - Custom properties, animations, gradients
- **JavaScript (ES6+)** - Vanilla JS for interactions
- **Google Fonts** - Inter font family

## 📁 Project Structure

```
ecolytiq/
├── index.html      # Landing page
├── style.css       # Main stylesheet
├── script.js       # JavaScript for interactions
└── .gitignore      # Git ignore rules
```

## 🚀 Getting Started

### Quick Start
Open `index.html` in your browser.

### Local Development Server
```bash
# Python
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

Visit `http://localhost:8000`

## 📱 Sections

1. **Header** - Logo, navigation, CTA button
2. **Hero** - Headline, stats, dashboard mockup
3. **Features** - 4 feature cards with icons
4. **How It Works** - 4-step process
5. **Testimonials** - Customer reviews
6. **Contact** - Email capture form
7. **Footer** - Links and copyright

## 🎨 Design Highlights

### Color Palette
- **Primary Green**: `#2ECC71` - Main brand color
- **Dark Green**: `#1E8449` - Hover states
- **Dark Background**: `#1a1a2e` - Hero section
- **Light Background**: `#f8fafc` - Content sections

### Dashboard Mockup
The hero section features a pure CSS dashboard mockup with:
- Animated chart with gradient fill
- Metric cards with statistics
- No images required - all CSS/SVG

## 🛠️ Customization

### Change Brand Colors
Edit CSS variables in `style.css`:

```css
:root {
    --color-primary: #2ECC71;      /* Main green */
    --color-primary-dark: #1E8449; /* Dark green */
    --color-accent: #27ae60;       /* Accent green */
}
```

### Update Content
- **Stats**: Modify numbers in hero section
- **Features**: Update feature cards with your offerings
- **Testimonials**: Replace with real customer quotes
- **Form Action**: Connect to your email service

### Add Analytics
Insert tracking code before `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
```

## 📧 Form Integration

### Formspree (Free)
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

### EmailJS
```javascript
// Add EmailJS SDK and configure
emailjs.init("YOUR_PUBLIC_KEY");
```

### Netlify Forms
```html
<form name="contact" netlify>
```

## 🌐 Deployment

### GitHub Pages
1. Push to GitHub
2. Enable Pages in Settings
3. Site goes live at `https://username.github.io/ecolytiq`

### Netlify
```bash
# Install CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod
```

### Vercel
```bash
# Install CLI
npm install -g vercel

# Deploy
vercel
```

## 📊 Key Metrics Displayed

- **35%** - Average energy savings
- **50K+** - Homes optimized
- **24/7** - AI monitoring

## 🔌 JavaScript Features

- Mobile menu toggle
- Header scroll effects
- Smooth scroll navigation
- Form validation
- Intersection Observer animations

## 📄 License

MIT License - Free for personal and commercial use.

## 🤝 Contributing

Found a bug or have suggestions? Open an issue or PR!

---

**Built with 🌱 for a sustainable future**

*Ecolytiq - Making homes smarter and the planet greener.*
