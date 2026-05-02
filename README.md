# Student Portfolio Website

A modern, responsive personal portfolio website for a Jose Rizal University (JRU) Computer Programming 1 student. This single-page application showcases academic work, professional experiences, and term reflections in an elegant, accessible interface.

## 🌟 Features

- **Responsive Design**: Optimized for mobile (320px+), tablet (768px+), and desktop (1280px+) devices
- **Accessible**: WCAG 2.1 AA compliant with proper ARIA labels, keyboard navigation, and screen reader support
- **Modern UI/UX**: Smooth animations, elegant hover effects, and a polished design system
- **Single Page Application**: Fast navigation with smooth scrolling between sections
- **Progressive Enhancement**: Core content accessible without JavaScript; JS adds polish
- **Print-Friendly**: Optimized print styles for professional output

## 📁 Project Structure

```
portfolio-website/
├── index.html              # Main HTML file with all sections
├── assets/
│   ├── css/
│   │   └── styles.css      # Complete stylesheet with design system
│   ├── js/
│   │   └── main.js         # All interactive functionality
│   ├── images/
│   │   ├── profile.jpg     # Student profile photo
│   │   └── avatar-placeholder.svg  # Fallback avatar
│   ├── pdfs/
│   │   ├── artifacts.pdf   # Compiled PTs and products
│   │   └── project-docs.pdf # Project documentation
│   └── video/
│       └── (video files or YouTube embeds)
├── test/
│   └── (test files)
└── README.md
```

## 🎨 Design System

### Color Palette
- **Primary**: `#1A56DB` (JRU-inspired blue)
- **Accent**: `#F59E0B` (Academic gold)
- **Text**: `#1E293B` (High contrast)
- **Background**: `#FFFFFF` / `#F8FAFC`

### Typography
- **Font**: Inter (Google Fonts)
- **Base Size**: 16px (1rem)
- **Scale**: Fluid typography with clamp()

### Spacing
- Consistent 8px-based spacing scale
- Responsive padding and margins

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor (VS Code, Sublime Text, etc.)
- Optional: A local web server for testing

### Installation

1. **Clone or download** this repository
2. **Open `index.html`** in your web browser
3. **Customize the content**:
   - Update student information in `index.html`
   - Modify data arrays in `assets/js/main.js`
   - Replace `assets/images/profile.jpg` with your photo
   - Replace `assets/images/hero-background.jpg` with your hero background image
   - Add your PDFs to `assets/pdfs/`

### Customization Guide

#### 1. Update Personal Information

In `index.html`, replace all instances of "Student Name" with your actual name:
- Navigation brand
- Hero section
- About section
- Footer

#### 2. Update Content Data

In `assets/js/main.js`, modify these data objects:

```javascript
// Site configuration
const SITE_CONFIG = {
  studentName: "Your Full Name",
  tagline: "Computer Programming 1 | JRU",
  course: "Bachelor of Science in Information Technology",
  school: "Jose Rizal University",
  profilePhoto: "assets/images/profile.jpg",
};

// Work experience
const WORK_EXPERIENCE = [
  {
    role: "Your Job Title",
    organization: "Company Name",
    period: "Month Year – Month Year",
    description: "Brief description of your role and responsibilities.",
  },
  // Add more entries...
];

// Seminars, awards, organizations, reflections...
```

#### 3. Add Your Assets

- **Profile Photo**: Replace `assets/images/profile.jpg` (recommended: 500x500px, square)
- **Hero Background**: Replace `assets/images/hero-background.jpg` (recommended: 1920x1080px, landscape, < 500KB)
- **PDFs**: Add your compiled work to `assets/pdfs/`
- **Video**: Upload to YouTube or add local video file

#### 4. Enable Available Content

In `assets/js/main.js`, set `available: true` for ready content:

```javascript
const ARTIFACTS = {
  compiledPTs: {
    label: "Compiled PTs & Products",
    path: "assets/pdfs/artifacts.pdf",
    available: true,  // Change to true when file is ready
  },
  // ...
};
```

## 📱 Responsive Breakpoints

- **Mobile**: 320px - 767px (single column, stacked layout)
- **Tablet**: 768px - 1279px (two-column grids)
- **Desktop**: 1280px+ (full multi-column, max-width 1200px)

## ♿ Accessibility Features

- **Keyboard Navigation**: Full keyboard support with visible focus indicators
- **Screen Readers**: Proper ARIA labels and semantic HTML
- **Skip Link**: Jump directly to main content
- **Color Contrast**: WCAG 2.1 AA compliant (4.5:1 minimum)
- **Reduced Motion**: Respects `prefers-reduced-motion` setting
- **Alt Text**: Descriptive alt text for all images

## 🧪 Testing

Run the test suite:

```bash
npm test
```

Tests cover:
- Navigation functionality
- Content rendering
- Responsive layout
- Accessibility compliance

## 🌐 Deployment

### GitHub Pages

1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select your branch and root folder
4. Your site will be live at `https://yourusername.github.io/repository-name/`

### Netlify

1. Drag and drop your project folder to [Netlify Drop](https://app.netlify.com/drop)
2. Your site will be live instantly with a custom URL

### Other Hosts

Upload all files to any static hosting service (Vercel, Cloudflare Pages, etc.)

## 📄 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Custom properties, Grid, Flexbox, animations
- **JavaScript (ES6+)**: Vanilla JS, no frameworks
- **Google Fonts**: Inter typeface
- **Jest**: Testing framework

## 📝 License

This project is created for educational purposes as part of the Computer Programming 1 course at Jose Rizal University.

## 🤝 Contributing

This is a personal portfolio project. Feel free to fork and customize for your own use!

## 📧 Contact

**Student Name**  
Bachelor of Science in Information Technology  
Jose Rizal University

---

**Built with dedication for Computer Programming 1** 🎓
