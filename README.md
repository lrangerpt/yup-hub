# Yup, it's a Hub - Static Website

A pixel-perfect rebuild of the yupitsahub.com website as a static HTML/CSS/JS site, suitable for hosting on GitHub Pages or any static hosting service.

## Features

- **Fully Static**: Pure HTML, CSS, and vanilla JavaScript - no dependencies or build process required
- **Responsive Design**: Optimized for all screen sizes from mobile to desktop
- **Image Slider**: Auto-playing gallery with navigation dots and touch/swipe support
- **Smooth Animations**: Uses AOS (Animate On Scroll) library for entrance animations
- **SEO Optimized**: Includes proper meta tags, Open Graph, and Schema.org structured data
- **Performance**: WebP images for optimal loading times

## Project Structure

```
yup/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling
├── js/
│   └── slider.js       # Image slider functionality
├── images/             # All website images
│   ├── foto1.webp through foto16.webp
│   ├── 2.webp
│   ├── instagram.svg
│   ├── LinkedIn.svg
│   └── logo-home.svg
└── README.md          # This file
```

## Deployment to GitHub Pages

### Option 1: Using GitHub Web Interface

1. Create a new repository on GitHub
2. Upload all files to the repository
3. Go to Settings → Pages
4. Under "Source", select "Deploy from a branch"
5. Select the `main` branch and `/ (root)` folder
6. Click Save
7. Your site will be available at `https://yourusername.github.io/repository-name/`

### Option 2: Using Git Command Line

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Static website rebuild"

# Add your GitHub repository as remote
git remote add origin https://github.com/yourusername/your-repo-name.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then enable GitHub Pages in repository Settings → Pages.

### Option 3: Custom Domain

If you want to use a custom domain (like yupitsahub.com):

1. In your repository, create a file named `CNAME` in the root directory
2. Add your domain name (e.g., `yupitsahub.com`) to this file
3. In your domain registrar's DNS settings, add:
   - For apex domain (yupitsahub.com): A records pointing to GitHub's IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - For www subdomain: CNAME record pointing to `yourusername.github.io`

## Alternative Free Hosting Options

### Netlify
1. Sign up at [netlify.com](https://www.netlify.com)
2. Drag and drop the entire `yup` folder
3. Site goes live immediately with a custom URL

### Vercel
1. Sign up at [vercel.com](https://vercel.com)
2. Import your GitHub repository or drag and drop files
3. Automatic deployment

### Cloudflare Pages
1. Sign up at [pages.cloudflare.com](https://pages.cloudflare.com)
2. Connect your GitHub repository
3. Deploy with zero configuration

## Local Development

To test locally, simply open `index.html` in a web browser, or use a local server:

```bash
# Python 3
python -m http.server 8000

# Node.js (if you have http-server installed)
npx http-server

# PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## Credits

**Original Website**: [yupitsahub.com](https://yupitsahub.com)

**Fonts**:
- Inter (Google Fonts)
- PT Sans (Google Fonts)

**Libraries**:
- AOS (Animate On Scroll) - v2.3.4

## License

This is a rebuild for migration purposes. All content and branding belong to Yup, it's a Hub.

## Contact

For the original Yup Hub:
- Email: contact@yupitsahub.com
- Instagram: [@yup_its_a_hub](https://www.instagram.com/yup_its_a_hub/)
- LinkedIn: [yup-its-a-hub](https://www.linkedin.com/company/yup-its-a-hub/)
