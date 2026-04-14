# Modern Portfolio Website

A sleek, futuristic personal portfolio website built with HTML, CSS, and JavaScript. Features a dark mode default, smooth animations, glassmorphism effects, and fully responsive design.

## 🚀 Features

- **Modern Design**: Sleek UI with gradients, glassmorphism, and 3D depth effects
- **Dark/Light Mode**: Toggle between dark and light themes with smooth transitions
- **Responsive**: Fully responsive across all devices
- **Animations**: Smooth scroll reveals, hover effects, and micro-interactions
- **Interactive Elements**:
  - Typed.js animated text in hero section
  - Custom cursor with hover effects
  - Sticky navigation with smooth scrolling
  - Animated hamburger menu for mobile
  - Project cards with tilt and glow effects
  - Skill progress bars with animations
  - Scroll-to-top button
- **Libraries Used**:
  - GSAP for advanced animations
  - Typed.js for typing animation
  - AOS (Animate On Scroll) for scroll effects
  - Font Awesome for icons

## 📁 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles with CSS variables for theming
├── script.js           # JavaScript for interactivity and animations
└── README.md           # Project documentation
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern CSS with custom properties, flexbox, grid, and animations
- **JavaScript (ES6+)**: Vanilla JavaScript with modern features
- **GSAP**: High-performance animation library
- **AOS**: Animate on scroll library
- **Typed.js**: Typing animation library
- **Font Awesome**: Icon library

## 🚀 Getting Started

1. **Clone or Download**: Download all files to your local machine

2. **Open in Browser**: Simply open `index.html` in your web browser

3. **No Build Required**: This is a static website with no build process needed

## 🎨 Customization

### Personal Information
Edit the following sections in `index.html`:
- Hero section: Update name, taglines, and description
- About section: Modify bio and stats
- Projects section: Replace with your actual projects
- Experience section: Update work history
- Skills section: Adjust skill names and percentages
- Testimonials: Add real testimonials
- Contact section: Update contact information

### Styling
- Colors are defined as CSS custom properties in `:root` and `[data-theme="light"]`
- Modify gradients, shadows, and effects in `styles.css`
- Adjust animations timing and easing in `script.js`

### Content
- Replace placeholder images with your actual project screenshots
- Update social media links in the footer
- Modify the contact form action (currently shows an alert)

## 📱 Responsive Design

The website is fully responsive with breakpoints at:
- Desktop: Default styles
- Tablet: 768px and below
- Mobile: 480px and below

## 🌙 Theme System

- **Default**: Dark theme
- **Toggle**: Click the moon/sun icon in the navbar
- **Persistence**: Theme preference is saved in localStorage

## 🎭 Animations

- **Scroll Reveals**: Elements fade in as you scroll using AOS
- **Hover Effects**: Interactive elements respond to mouse hover
- **Loading Screen**: Animated loading screen on page load
- **Parallax**: Subtle parallax effect in hero section
- **GSAP Animations**: Advanced animations for hero elements and skill bars

## 🔧 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

John Doe - Full-Stack Developer

## 🙏 Acknowledgments

- Design inspiration from modern web design trends
- Icons from Font Awesome
- Animation libraries: GSAP, AOS, Typed.js