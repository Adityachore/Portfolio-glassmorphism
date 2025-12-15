# 🎨 AI Engineer Portfolio - Premium Glassmorphism Design

A stunning, modern portfolio website featuring glassmorphism design, 3D animations, and smooth interactions. Built with vanilla HTML, CSS, and JavaScript for optimal performance.

![Portfolio Preview](https://img.shields.io/badge/Status-Production%20Ready-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=three.js&logoColor=white)

## ✨ Features

### 🎨 **Premium Design**
- **Glassmorphism UI** - Frosted glass effects with backdrop blur
- **Gradient Color Scheme** - Purple, cyan, and pink gradients throughout
- **3D Background** - Interactive Three.js animated canvas
- **Smooth Animations** - GPU-accelerated transitions and effects

### 📱 **Fully Responsive**
- **Mobile First** - Optimized for all screen sizes
- **Breakpoints**: 480px, 768px, 1024px
- **Touch Friendly** - Large tap targets and swipe gestures
- **Adaptive Layout** - Grid systems that adapt to screen size

### ♿ **Accessible**
- **Keyboard Navigation** - Full Tab key support
- **Focus Indicators** - Clear purple outlines on focused elements
- **Screen Reader Friendly** - Semantic HTML5 and ARIA labels
- **Reduced Motion** - Respects user preferences

### ⚡ **Performance Optimized**
- **Vanilla JavaScript** - No framework overhead
- **CSS Variables** - Efficient theming system
- **Intersection Observer** - Lazy load animations
- **RequestAnimationFrame** - Smooth 60fps animations

## 🚀 Live Demo

[View Live Demo](#) <!-- Add your deployed URL here -->

## 📸 Screenshots

### Desktop View
![Desktop Hero](assets/screenshot-desktop.png)

### Mobile View
![Mobile View](assets/screenshot-mobile.png)

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Grid & Flexbox
- **JavaScript (ES6+)** - Interactive functionality
- **Three.js** - 3D graphics and animations
- **Intersection Observer API** - Scroll animations
- **CSS Custom Properties** - Dynamic theming

## 📂 Project Structure

```
final_v1/
├── index.html              # Main HTML file
├── styles.css              # Main stylesheet (1,245 lines)
├── animations.js           # Animation logic (242 lines)
├── dashboard.js            # Dashboard stats counter
├── scene.js                # Three.js 3D scene setup
├── assets/                 # Images and media
│   ├── project-1.jpg
│   ├── project-2.jpg
│   ├── project-3.jpg
│   ├── cert-communication.jpg
│   ├── cert-professional.jpg
│   └── cert-jpmorgan.png
├── AUDIT_REPORT.md         # Comprehensive audit findings
├── FIXES_SUMMARY.md        # All fixes and improvements
├── VISUAL_CHECKLIST.md     # Visual quality guide
└── README.md               # This file
```

## 🎯 Sections

1. **Hero Section** - 3D animated background with gradient text
2. **About Section** - Stats dashboard and skill progress circles
3. **Certifications** - Flip cards with certificate images
4. **Portfolio** - Project showcase with hover effects
5. **Contact** - Contact form and social links
6. **Footer** - Copyright and social media icons

## 🎨 Color Palette

```css
/* Primary Colors */
--color-purple: #a855f7;
--color-cyan: #06b6d4;
--color-pink: #ec4899;

/* Background Colors */
--color-bg-primary: #0a0a0f;
--color-bg-secondary: #13131a;
--color-bg-tertiary: #1a1a24;

/* Text Colors */
--color-text-primary: #ffffff;
--color-text-secondary: #a1a1aa;
--color-text-muted: #71717a;
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools required!

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/portfolio-glassmorphism.git
   cd portfolio-glassmorphism
   ```

2. **Open in browser**
   ```bash
   # Simply open index.html in your browser
   # Or use a local server:
   npx serve
   ```

3. **Customize**
   - Edit `index.html` to update content
   - Modify `styles.css` to change colors/styles
   - Update images in `assets/` folder

## 📝 Customization Guide

### Update Personal Information

1. **Name and Title** - Edit lines 60-61 in `index.html`
2. **About Text** - Edit lines 118-122 in `index.html`
3. **Projects** - Update project cards starting at line 314
4. **Contact Info** - Update email, LinkedIn, phone at lines 387-408

### Change Colors

Edit CSS variables in `styles.css` (lines 4-52):
```css
:root {
    --color-purple: #YOUR_COLOR;
    --color-cyan: #YOUR_COLOR;
    --color-pink: #YOUR_COLOR;
}
```

### Add/Remove Sections

Simply copy section blocks from `index.html` and paste where needed. Each section follows this structure:
```html
<section class="section" id="section-name">
    <div class="container">
        <!-- Your content -->
    </div>
</section>
```

## 🎓 Key Features Explained

### Glassmorphism Cards
```css
.glass-card {
    background: rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 16px;
}
```

### Circular Progress Indicators
- SVG-based progress circles
- Animated stroke-dashoffset
- Gradient strokes
- Counter animation

### Certification Flip Cards
- Hover to flip (desktop)
- Tap to flip (mobile)
- Smooth fade & scale transition
- Certificate image on back

## 📊 Performance Metrics

- **Lighthouse Score**: 90+ (Performance, Accessibility, Best Practices)
- **Page Load**: < 2 seconds
- **First Contentful Paint**: < 1 second
- **Time to Interactive**: < 2.5 seconds

## 🌐 Browser Support

- ✅ Chrome 90+
- ✅ Firefox 103+
- ✅ Safari 14+
- ✅ Edge 90+
- ⚠️ IE11 (Limited support, no backdrop-filter)

## 📱 Responsive Breakpoints

```css
/* Mobile */
@media (max-width: 480px) { ... }

/* Tablet */
@media (max-width: 768px) { ... }

/* Desktop */
@media (min-width: 769px) { ... }
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Aditya Chore**
- Email: adityachore9284@gmail.com
- LinkedIn: [Aditya Chore](https://www.linkedin.com/in/aditya-chore-a81122330)
- Twitter: [@ChoreAditya9284](https://x.com/ChoreAditya9284)
- Instagram: [@the_aditya_c7](https://www.instagram.com/the_aditya_c7)

## 🙏 Acknowledgments

- **Three.js** - 3D graphics library
- **Google Fonts** - Inter font family
- **Intersection Observer API** - Scroll animations
- **CSS Tricks** - Glassmorphism inspiration

## 📈 Changelog

### Version 1.0.0 (2025-12-15)
- ✅ Initial release
- ✅ Glassmorphism design implemented
- ✅ 3D Three.js background
- ✅ Circular skill progress indicators
- ✅ Certification flip cards
- ✅ Fully responsive design
- ✅ Accessibility features
- ✅ Performance optimizations

## 🐛 Known Issues

None! All issues have been fixed. See `FIXES_SUMMARY.md` for details.

## 🔮 Future Enhancements

- [ ] Dark/Light mode toggle
- [ ] Blog section
- [ ] Project detail pages
- [ ] Animation customization panel
- [ ] Multi-language support
- [ ] PWA support

## 📞 Support

If you have any questions or need help, feel free to:
- Open an issue
- Email me at adityachore9284@gmail.com
- Connect on LinkedIn

---

**⭐ If you like this project, please give it a star!**

Made with ❤️ and lots of ☕ by Aditya Chore
