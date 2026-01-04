# AstronAI Website

A premium, bright, and highly creative website for **AstronAI** - a cutting-edge AI creative studio specializing in AI-generated movies, advertisements, and hyper-realistic visuals.

## 🎬 Overview

AstronAI is positioned as a forward-thinking visual studio serving filmmakers, creative directors, and high-profile clients. The website showcases premium work and supports promotion across Fiverr and social media platforms.

## 📁 Project Structure

```
test-website/
├── index.html              # Landing page with hero and featured work
├── portfolio.html          # Portfolio showcase with filtering system
├── about.html              # About us page with team and values
├── contact.html            # Contact form and FAQ
├── css/
│   └── styles.css          # Comprehensive responsive styling (1000+ lines)
├── js/
│   └── main.js             # Interactive features and animations
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## ✨ Features

### Pages
- **Landing Page**: Hero section with video background, service showcase, featured work, benefits grid
- **Portfolio Page**: Dynamic portfolio grid with real-time filtering (AI Movies, Ads, Visuals)
- **About Page**: Studio narrative, team member profiles, values, and achievements
- **Contact Page**: Professional contact form with validation and comprehensive FAQ

### Design
- **Bright & Modern**: White/light backgrounds with vibrant cyan (#00D4FF) and orange (#FF6B35) accents
- **Cinematic**: Professional video backgrounds, smooth animations, premium transitions
- **Responsive**: Fully responsive from mobile (480px) to desktop
- **Interactive**: Hover effects, scroll animations, form validation, portfolio filtering

### Technology
- **HTML5**: Semantic, SEO-friendly structure
- **CSS3**: Modern styling with gradients, animations, and flexbox/grid layouts
- **Vanilla JavaScript**: No dependencies - pure JS for interactivity
  - Navigation menu toggle
  - Active link highlighting
  - Portfolio filtering system
  - Contact form validation
  - Scroll-to-top button
  - Smooth scrolling
  - Animation on scroll
  - Counter animations

## 🚀 Getting Started

### Local Development

1. Clone or download the repository
2. Open terminal and navigate to project directory:
   ```bash
   cd test-website
   ```

3. Start a local server (Python):
   ```bash
   python -m http.server 8000
   ```

4. Open browser and visit:
   ```
   http://localhost:8000
   ```

### Alternative Server Methods

**Node.js (http-server)**:
```bash
npm install -g http-server
http-server
```

**PHP**:
```bash
php -S localhost:8000
```

## 🎨 Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary Navy | #0A0E27 | Text, headers, primary elements |
| Cyan | #00D4FF | Links, accents, highlights |
| Orange | #FF6B35 | Secondary accents, process numbers |
| White | #ffffff | Background, cards |
| Light Gray | #f5f5f5 | Section backgrounds |

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+ (full layout)
- **Tablet**: 768px - 1199px (2-column to 1-column)
- **Mobile**: 480px - 767px (single column, hamburger menu)

## 🔧 Browser Compatibility

- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📄 Pages Details

### index.html
- Hero section with video background overlay
- "What We Create" service cards (3 services)
- Featured work asymmetrical grid (4 items)
- Why Choose AstronAI benefits (6 items)
- Stats section with metrics
- Call-to-action section
- Footer with links

### portfolio.html
- Filter buttons for categorization (All, Movies, Ads, Visuals)
- Dynamic portfolio grid (9 items)
- Smooth filtering with animations
- Creative process section (4 steps)
- Call-to-action section
- Footer with links

### about.html
- About story with image and text
- Mission and vision cards
- Team member showcase (4 members)
- Core values grid (6 values)
- Achievement stats
- Call-to-action section
- Footer with links

### contact.html
- Contact form with fields:
  - Name, Email, Company
  - Project Type, Budget Range, Timeline
  - Message textarea
  - Form validation and feedback
- Contact information section
- Social media links
- Call-to-action box
- FAQ section (6 questions)
- Footer with links

## 🎯 JavaScript Features

### Navigation
- Mobile hamburger menu toggle
- Active nav link highlighting based on current page
- Sticky header on scroll

### Portfolio
- Real-time filtering by category
- Smooth animations during filter transitions
- Visual feedback on active filter

### Forms
- Email validation (regex)
- Required field checking
- Success/error messages with auto-hide
- Form data logging (frontend only)

### Animations
- Fade-in animations on page load
- Scroll-triggered animations
- Counter animations for stats
- Parallax effects
- Smooth hover transitions

### Utility
- Smooth scroll to top button
- Debounce function for optimized scrolling
- Lazy loading image support
- Console welcome message

## 📧 Contact Form

The contact form is **frontend-only**. To make it fully functional, you would need to:

1. Set up a backend service (Node.js, Python, PHP, etc.)
2. Configure email service (SendGrid, Mailgun, AWS SES, etc.)
3. Add form submission handling to `js/main.js`
4. Add CSRF protection
5. Implement server-side validation

Example backend would handle:
- Form data validation
- Email sending to studio
- Auto-reply to user
- Data persistence (database)

## 🎬 Video Sources

The website uses placeholder videos from:
- **Pexels Videos**: https://www.pexels.com/videos/
- **Images**: Pexels Images API

You can replace video URLs in HTML with your own content.

## 🔒 SEO

The website includes:
- Semantic HTML5 structure
- Meta tags (title, description, keywords)
- Proper heading hierarchy
- Alt text for images
- Mobile viewport configuration
- Clean URLs

## 📊 Performance

- Minimal dependencies (vanilla JS)
- Optimized CSS with minimal redundancy
- Smooth animations using CSS transitions
- Intersection Observer for efficient scroll animations
- Image lazy loading ready
- Fast loading with Pexels CDN images

## 🛠️ Development Notes

### Adding New Portfolio Items
1. Add new `<div class="portfolio-item">` in `portfolio.html`
2. Set `data-category` attribute (movies, ads, visuals)
3. Add image URL and overlay content

### Customizing Colors
1. Edit CSS variables in `css/styles.css` `:root` section
2. Update all related color values
3. Test across all pages

### Extending Contact Form
1. Add new form fields to `contact.html`
2. Update validation logic in `js/main.js`
3. Add backend form handling

## 📝 License

This project is ready for commercial use. Customize as needed for your brand.

## 🚀 Future Enhancements

Potential additions:
- Blog section with articles
- Client testimonials carousel
- Live pricing calculator
- Case study pages
- Team member detail pages
- Newsletter subscription
- Analytics integration
- Payment integration
- API integration for portfolio items

## 📞 Support

For questions or customization needs, refer to the code comments throughout the HTML, CSS, and JavaScript files.

---

**Created**: January 2026  
**Version**: 1.0.0  
**Repository**: test-website
