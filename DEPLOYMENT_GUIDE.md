# Deployment Guide: Alhambra Bank & Trust Website

## Overview

This guide provides comprehensive instructions for deploying the Alhambra Bank & Trust website to production environments. The deployment process is designed to be secure, reliable, and scalable.

## Prerequisites

### System Requirements
- **Node.js**: 18.0 or higher
- **npm/pnpm**: Latest stable version
- **Git**: Version control system
- **SSL Certificate**: HTTPS encryption
- **Domain**: Custom domain configuration

### Development Environment
```bash
# Verify Node.js version
node --version  # Should be 18.0+

# Verify npm version
npm --version   # Should be 8.0+

# Verify Git installation
git --version   # Should be 2.0+
```

## Pre-Deployment Checklist

### Code Quality
- [ ] All tests passing
- [ ] ESLint checks passed
- [ ] No console errors or warnings
- [ ] Performance audit completed
- [ ] Security scan completed

### Content Verification
- [ ] All images optimized and compressed
- [ ] All text content reviewed and approved
- [ ] Contact information verified
- [ ] Legal disclaimers included
- [ ] Privacy policy updated

### Technical Validation
- [ ] Cross-browser testing completed
- [ ] Mobile responsiveness verified
- [ ] Accessibility standards met (WCAG 2.1 AA)
- [ ] SEO optimization implemented
- [ ] Analytics tracking configured

## Build Process

### Production Build
```bash
# Clone the repository
git clone https://github.com/abt2025/alhambra-bank-trust-website.git

# Navigate to project directory
cd alhambra-bank-trust-website

# Install dependencies
npm install

# Run production build
npm run build

# Verify build output
ls -la dist/
```

### Build Optimization
```bash
# Build with optimization flags
npm run build -- --mode production

# Analyze bundle size
npm run build:analyze

# Generate source maps (if needed for debugging)
npm run build:sourcemap
```

### Build Output Verification
```
dist/
├── index.html                    # Main HTML file (< 1KB)
├── assets/
│   ├── index-[hash].js          # Main bundle (~330KB)
│   ├── index-[hash].css         # Styles (~103KB)
│   ├── alhambra1-[hash].jpg     # Images (optimized)
│   ├── cayman1-[hash].jpg       # Images (optimized)
│   └── founder-[hash].webp      # Images (optimized)
└── alhambra-bank-logo.webp      # Logo file
```

## Deployment Options

### Option 1: Manus Platform (Recommended)

#### Step 1: Prepare Build
```bash
# Ensure build is complete
npm run build

# Verify all assets are in dist/
ls -la dist/
```

#### Step 2: Deploy to Manus
```bash
# Using Manus deployment tools
manus deploy --project-dir ./dist --framework static

# Or using the deployment interface
# Upload dist/ folder through Manus UI
```

#### Step 3: Configure Domain
```bash
# Set custom domain (if available)
manus domain add alhambrabank.ky

# Configure SSL certificate
manus ssl enable --domain alhambrabank.ky
```

### Option 2: Traditional Web Hosting

#### Step 1: Upload Files
```bash
# Using FTP/SFTP
scp -r dist/* user@server:/var/www/html/

# Using rsync
rsync -avz dist/ user@server:/var/www/html/
```

#### Step 2: Web Server Configuration

##### Apache (.htaccess)
```apache
# Enable compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>

# Cache static assets
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
    ExpiresByType image/webp "access plus 1 year"
</IfModule>

# Security headers
Header always set X-Content-Type-Options nosniff
Header always set X-Frame-Options DENY
Header always set X-XSS-Protection "1; mode=block"
Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
```

##### Nginx
```nginx
server {
    listen 443 ssl http2;
    server_name alhambrabank.ky www.alhambrabank.ky;
    
    # SSL configuration
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    
    # Document root
    root /var/www/html;
    index index.html;
    
    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;
    
    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|webp)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # Security headers
    add_header X-Frame-Options "DENY" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    
    # Single Page Application routing
    location / {
        try_files $uri $uri/ /index.html;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name alhambrabank.ky www.alhambrabank.ky;
    return 301 https://$server_name$request_uri;
}
```

### Option 3: CDN Deployment

#### Cloudflare Setup
```bash
# Install Cloudflare CLI
npm install -g @cloudflare/wrangler

# Login to Cloudflare
wrangler login

# Deploy to Cloudflare Pages
wrangler pages publish dist --project-name alhambra-bank
```

#### AWS CloudFront
```bash
# Install AWS CLI
pip install awscli

# Configure AWS credentials
aws configure

# Upload to S3
aws s3 sync dist/ s3://alhambra-bank-website --delete

# Invalidate CloudFront cache
aws cloudfront create-invalidation --distribution-id EDFDVBD6EXAMPLE --paths "/*"
```

## Environment Configuration

### Production Environment Variables
```bash
# Create .env.production file
VITE_APP_ENV=production
VITE_APP_URL=https://alhambrabank.ky
VITE_API_URL=https://api.alhambrabank.ky
VITE_CDN_URL=https://cdn.alhambrabank.ky
VITE_ANALYTICS_ID=GA_MEASUREMENT_ID
```

### Security Configuration
```javascript
// Content Security Policy
const csp = {
  "default-src": ["'self'"],
  "script-src": ["'self'", "'unsafe-inline'", "https://www.googletagmanager.com"],
  "style-src": ["'self'", "'unsafe-inline'", "https://fonts.googleapis.com"],
  "img-src": ["'self'", "data:", "https:"],
  "font-src": ["'self'", "https://fonts.gstatic.com"],
  "connect-src": ["'self'", "https://api.alhambrabank.ky"]
};
```

## SSL Certificate Setup

### Let's Encrypt (Free SSL)
```bash
# Install Certbot
sudo apt-get install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d alhambrabank.ky -d www.alhambrabank.ky

# Auto-renewal setup
sudo crontab -e
# Add: 0 12 * * * /usr/bin/certbot renew --quiet
```

### Commercial SSL Certificate
```bash
# Generate private key
openssl genrsa -out private.key 2048

# Generate certificate signing request
openssl req -new -key private.key -out certificate.csr

# Submit CSR to certificate authority
# Install received certificate files
```

## Performance Optimization

### Image Optimization
```bash
# Optimize images before deployment
npm install -g imagemin-cli

# Compress JPEG images
imagemin src/assets/*.jpg --out-dir=dist/assets --plugin=imagemin-mozjpeg

# Convert to WebP format
imagemin src/assets/*.{jpg,png} --out-dir=dist/assets --plugin=imagemin-webp
```

### Bundle Analysis
```bash
# Analyze bundle size
npm run build:analyze

# Check for unused dependencies
npm install -g depcheck
depcheck

# Audit for vulnerabilities
npm audit
npm audit fix
```

## Monitoring Setup

### Google Analytics
```html
<!-- Add to index.html -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Error Monitoring
```javascript
// Add error tracking
window.addEventListener('error', (event) => {
  console.error('JavaScript error:', event.error);
  // Send to monitoring service
});

window.addEventListener('unhandledrejection', (event) => {
  console.error('Unhandled promise rejection:', event.reason);
  // Send to monitoring service
});
```

### Performance Monitoring
```javascript
// Core Web Vitals monitoring
import {getCLS, getFID, getFCP, getLCP, getTTFB} from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);
```

## Testing in Production

### Smoke Tests
```bash
# Test critical functionality
curl -I https://alhambrabank.ky
curl -I https://alhambrabank.ky/assets/index.js
curl -I https://alhambrabank.ky/assets/index.css

# Test redirects
curl -I http://alhambrabank.ky  # Should redirect to HTTPS
```

### Performance Testing
```bash
# Install Lighthouse CLI
npm install -g lighthouse

# Run performance audit
lighthouse https://alhambrabank.ky --output html --output-path ./lighthouse-report.html

# Test mobile performance
lighthouse https://alhambrabank.ky --preset=perf --form-factor=mobile
```

### Security Testing
```bash
# SSL Labs test
# Visit: https://www.ssllabs.com/ssltest/analyze.html?d=alhambrabank.ky

# Security headers test
# Visit: https://securityheaders.com/?q=alhambrabank.ky

# OWASP ZAP security scan
docker run -t owasp/zap2docker-stable zap-baseline.py -t https://alhambrabank.ky
```

## Backup and Recovery

### Automated Backups
```bash
# Create backup script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/alhambra-bank"

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup website files
tar -czf $BACKUP_DIR/website_$DATE.tar.gz /var/www/html

# Backup database (if applicable)
# mysqldump -u user -p database > $BACKUP_DIR/database_$DATE.sql

# Clean old backups (keep last 30 days)
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete
```

### Disaster Recovery
```bash
# Restore from backup
tar -xzf website_backup.tar.gz -C /var/www/html

# Verify restoration
curl -I https://alhambrabank.ky

# Test functionality
# Manual testing of critical features
```

## Maintenance Procedures

### Regular Updates
```bash
# Update dependencies (monthly)
npm update
npm audit fix

# Rebuild and redeploy
npm run build
# Deploy using chosen method

# Update SSL certificates (automatic with Let's Encrypt)
sudo certbot renew
```

### Content Updates
```bash
# Update content in source files
# Rebuild application
npm run build

# Deploy updated version
# Test in production
```

### Security Updates
```bash
# Check for security vulnerabilities
npm audit

# Update vulnerable packages
npm audit fix

# Rebuild and redeploy immediately
npm run build
# Deploy using chosen method
```

## Troubleshooting

### Common Issues

#### Build Failures
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install

# Check Node.js version
node --version  # Ensure 18.0+

# Verify all dependencies
npm ls
```

#### Deployment Issues
```bash
# Check file permissions
chmod -R 755 /var/www/html

# Verify web server configuration
nginx -t  # For Nginx
apache2ctl configtest  # For Apache

# Check SSL certificate
openssl x509 -in certificate.crt -text -noout
```

#### Performance Issues
```bash
# Check server resources
top
df -h
free -m

# Analyze network performance
ping alhambrabank.ky
traceroute alhambrabank.ky

# Check CDN performance
curl -I https://alhambrabank.ky
```

### Support Contacts

- **Technical Issues**: GitHub Issues
- **Deployment Support**: Manus Platform Support
- **Security Concerns**: security@alhambrabank.ky
- **General Questions**: info@alhambrabank.ky

## Conclusion

This deployment guide provides comprehensive instructions for deploying the Alhambra Bank & Trust website to production environments. Following these procedures ensures a secure, performant, and reliable deployment that meets the high standards required for financial services websites.

Regular monitoring, maintenance, and updates are essential for maintaining optimal performance and security. The automated backup and recovery procedures provide protection against data loss and ensure business continuity.
