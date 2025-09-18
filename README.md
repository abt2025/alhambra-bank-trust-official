# Alhambra Bank & Trust - Interactive Banking Platform

![Alhambra Bank & Trust](https://img.shields.io/badge/Status-Production%20Ready-green)
![React](https://img.shields.io/badge/React-18.0+-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.0+-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 🏛️ Overview

Alhambra Bank & Trust is a professional, responsive banking website built with modern web technologies. The platform showcases comprehensive banking services, AI-powered solutions, and provides an engaging user experience for clients and stakeholders.

## ✨ Features

### 🎨 Design & User Experience
- **Responsive Design**: Mobile-first approach with seamless desktop experience
- **Professional Branding**: Burgundy and rose color scheme reflecting luxury banking
- **Interactive Slideshows**: 4-second rotation Alhambra Palace and Cayman Islands imagery
- **Multi-Language Support**: English, Spanish, Arabic, and Chinese options

### 🏦 Banking Services
- **Private Banking**: Comprehensive wealth management solutions
- **Corporate Banking**: Sophisticated business banking services
- **Investment Management**: Professional portfolio management
- **Trust & Fiduciary**: Wealth preservation and estate planning
- **Trading Services**: Equity, fixed income, and forex trading
- **AI-Powered Solutions**: Machine learning-driven financial services

### 🌍 Global Presence
- **Cayman Islands**: Premier offshore banking jurisdiction
- **CIMA Licensed**: Fully regulated and compliant
- **Zero Tax Benefits**: Corporate and personal income tax advantages
- **Global Reach**: Serving clients worldwide

## 🚀 Quick Start

### Prerequisites
- Node.js 18.0 or higher
- npm or pnpm package manager
- Git for version control

### Installation

```bash
# Clone the repository
git clone https://github.com/abt2025/alhambra-bank-trust-website.git

# Navigate to project directory
cd alhambra-bank-trust-website

# Install dependencies
npm install
# or
pnpm install

# Start development server
npm run dev
# or
pnpm dev
```

### Development Server
```bash
# Start local development server
npm run dev

# Open browser to http://localhost:3000
```

### Production Build
```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
alhambra-bank-trust-website/
├── public/                 # Static assets
│   ├── alhambra-bank-logo.webp
│   └── favicon.ico
├── src/                    # Source code
│   ├── assets/            # Images and media
│   │   ├── alhambra1.jpg  # Palace slideshow images
│   │   ├── cayman1.jpg    # Cayman Islands images
│   │   └── founder-ali-al-sari.webp
│   ├── App.jsx            # Main application component
│   ├── App.css            # Global styles
│   └── main.jsx           # Application entry point
├── docs/                  # Documentation
│   ├── STATEMENT_OF_WORK.md
│   ├── TECHNICAL_ARCHITECTURE.md
│   └── DEPLOYMENT_GUIDE.md
└── README.md              # This file
```

## 🛠️ Technology Stack

### Frontend
- **React 18.0+**: Modern JavaScript library for building user interfaces
- **Tailwind CSS 3.0+**: Utility-first CSS framework for rapid UI development
- **Vite**: Fast build tool and development server
- **Lucide React**: Beautiful, customizable icons

### Development Tools
- **ESLint**: Code linting and quality assurance
- **PostCSS**: CSS processing and optimization
- **Autoprefixer**: Automatic vendor prefix handling

### Deployment
- **Manus Platform**: Professional hosting and deployment
- **GitHub**: Version control and collaboration
- **CDN**: Global content delivery network

## 🎯 Key Components

### Navigation System
```jsx
// Clean, professional navigation without numbered badges
const navigation = [
  { id: 'home', label: 'Home', color: 'bg-red-600' },
  { id: 'about', label: 'About', color: 'bg-purple-600' },
  { id: 'services', label: 'Services', color: 'bg-teal-600' },
  // ... additional navigation items
];
```

### Slideshow Component
```jsx
// 4-second auto-rotation with color indicators
const [currentSlide, setCurrentSlide] = useState(0);

useEffect(() => {
  const timer = setInterval(() => {
    setCurrentSlide((prev) => (prev + 1) % images.length);
  }, 4000);
  return () => clearInterval(timer);
}, [images.length]);
```

### Responsive Design
```css
/* Mobile-first responsive design */
.hero-section {
  @apply flex flex-col lg:flex-row items-center;
}

.slideshow-container {
  @apply w-full lg:w-1/2 relative;
}
```

## 🎨 Design System

### Color Palette
```css
:root {
  --primary-burgundy: #B91C1C;
  --secondary-rose: #FDF2F8;
  --accent-yellow: #FCD34D;
  --text-dark: #1F2937;
  --text-light: #6B7280;
}
```

### Typography
- **Headings**: Bold, professional font weights
- **Body Text**: Clean, readable sans-serif
- **Accent Text**: Burgundy and yellow highlights

### Components
- **Buttons**: Consistent styling with hover effects
- **Cards**: Rose background with burgundy accents
- **Navigation**: Color-coded sections for easy identification

## 📱 Responsive Breakpoints

```css
/* Tailwind CSS breakpoints */
sm: 640px   /* Small devices */
md: 768px   /* Medium devices */
lg: 1024px  /* Large devices */
xl: 1280px  /* Extra large devices */
2xl: 1536px /* 2X large devices */
```

## 🔧 Configuration

### Environment Variables
```env
# Development
VITE_APP_TITLE="Alhambra Bank & Trust"
VITE_APP_DESCRIPTION="Interactive Banking Platform"

# Production
VITE_API_URL="https://api.alhambrabank.ky"
VITE_CDN_URL="https://cdn.alhambrabank.ky"
```

### Build Configuration
```javascript
// vite.config.js
export default defineConfig({
  plugins: [react()],
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: false,
    minify: 'terser'
  }
});
```

## 🚀 Deployment

### Production Deployment
```bash
# Build production version
npm run build

# Deploy to Manus platform
# Follow deployment guide in docs/DEPLOYMENT_GUIDE.md
```

### Environment Setup
1. **Development**: Local development server
2. **Staging**: Pre-production testing environment
3. **Production**: Live website deployment

## 📊 Performance Optimization

### Bundle Size
- **JavaScript**: ~330KB (gzipped: ~102KB)
- **CSS**: ~103KB (gzipped: ~16KB)
- **Images**: Optimized WebP format
- **Total**: Under 2MB for complete site

### Loading Performance
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1
- **Time to Interactive**: < 3s

## 🔒 Security Features

### Data Protection
- **HTTPS**: SSL encryption for all communications
- **Form Validation**: Client-side and server-side validation
- **XSS Protection**: Cross-site scripting prevention
- **CSRF Protection**: Cross-site request forgery prevention

### Privacy Compliance
- **GDPR Ready**: European privacy regulation compliance
- **Banking Regulations**: Financial industry standards
- **Data Minimization**: Only necessary data collection

## 🧪 Testing

### Test Coverage
```bash
# Run unit tests
npm run test

# Run integration tests
npm run test:integration

# Run end-to-end tests
npm run test:e2e
```

### Browser Testing
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers

## 📈 Analytics & Monitoring

### Performance Monitoring
- **Core Web Vitals**: Google performance metrics
- **Error Tracking**: JavaScript error monitoring
- **User Analytics**: Behavior and conversion tracking

### SEO Optimization
- **Meta Tags**: Proper page titles and descriptions
- **Structured Data**: Schema.org markup
- **Sitemap**: XML sitemap for search engines
- **Robots.txt**: Search engine crawling instructions

## 🤝 Contributing

### Development Workflow
1. **Fork** the repository
2. **Create** a feature branch
3. **Commit** your changes
4. **Push** to the branch
5. **Create** a Pull Request

### Code Standards
- **ESLint**: Follow established linting rules
- **Prettier**: Consistent code formatting
- **Conventional Commits**: Standardized commit messages
- **Documentation**: Update docs for new features

## 📞 Support & Contact

### Documentation
- **Technical Architecture**: `docs/TECHNICAL_ARCHITECTURE.md`
- **Deployment Guide**: `docs/DEPLOYMENT_GUIDE.md`
- **Statement of Work**: `docs/STATEMENT_OF_WORK.md`

### Issues & Bugs
- **GitHub Issues**: Report bugs and request features
- **Documentation**: Check existing documentation first
- **Community**: Engage with other developers

### Business Contact
- **Website**: [Live Deployment URL]
- **Email**: info@alhambrabank.ky
- **Phone**: +1 (345) 123-4567
- **Address**: Grand Cayman, Cayman Islands

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Alhambra Palace**: Inspiration for design and branding
- **Cayman Islands**: Premier offshore banking jurisdiction
- **React Community**: Excellent framework and ecosystem
- **Tailwind CSS**: Utility-first CSS framework
- **Manus Platform**: Professional hosting and deployment

---

**Built with ❤️ for Alhambra Bank & Trust**

*Excellence in Corporate Banking*
