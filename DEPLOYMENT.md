# GitHub Pages Deployment Checklist
## Yup, it's a Hub Website

### Pre-Deployment Setup

- [ ] Review all files are present:
  - [ ] `index.html`
  - [ ] `404.html`
  - [ ] `robots.txt`
  - [ ] `sitemap.xml`
  - [ ] `site.webmanifest`
  - [ ] `.htaccess` (may not work on GitHub Pages, but included for other hosts)
  - [ ] `css/styles.css`
  - [ ] `js/slider.js`
  - [ ] All images in `images/` folder

- [ ] Update all URLs in files to your actual domain:
  - [ ] `index.html` - Update canonical URLs and og:url
  - [ ] `sitemap.xml` - Replace `https://yupitsahub.com/` with your domain
  - [ ] `robots.txt` - Update sitemap URL
  - [ ] `site.webmanifest` - Update start_url if needed

### GitHub Pages Deployment

#### Step 1: Create GitHub Repository
```bash
# Navigate to project directory
cd /Users/ruilopes/Desktop/Projects/yup

# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: SEO-optimized static website"
```

#### Step 2: Create GitHub Repository (Web Interface)
1. Go to https://github.com/new
2. Repository name: `yup-hub` (or your preferred name)
3. Description: "Yup, it's a Hub - Collaborative Design Network"
4. Public repository (required for free GitHub Pages)
5. Do NOT initialize with README (we already have files)
6. Click "Create repository"

#### Step 3: Push to GitHub
```bash
# Add remote repository (replace with your actual URL)
git remote add origin https://github.com/YOUR-USERNAME/yup-hub.git

# Push to main branch
git branch -M main
git push -u origin main
```

#### Step 4: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click "Settings"
3. Scroll down to "Pages" in the left sidebar
4. Under "Source":
   - Branch: `main`
   - Folder: `/ (root)`
5. Click "Save"
6. Wait 1-2 minutes for deployment
7. Your site will be live at: `https://YOUR-USERNAME.github.io/yup-hub/`

### Custom Domain Setup (Optional)

#### If using custom domain (yupitsahub.com):

##### Step 1: Create CNAME file
```bash
echo "yupitsahub.com" > CNAME
git add CNAME
git commit -m "Add custom domain"
git push
```

##### Step 2: Configure DNS (at your domain registrar)

**For Apex Domain (yupitsahub.com):**
Add these A records:
```
Type: A
Name: @
Value: 185.199.108.153

Type: A
Name: @
Value: 185.199.109.153

Type: A
Name: @
Value: 185.199.110.153

Type: A
Name: @
Value: 185.199.111.153
```

**For WWW Subdomain:**
```
Type: CNAME
Name: www
Value: YOUR-USERNAME.github.io
```

##### Step 3: Enable HTTPS in GitHub Pages
1. Go to Settings → Pages
2. Check "Enforce HTTPS" (may take 24 hours for SSL certificate)

**Note:** DNS changes can take 24-48 hours to propagate globally.

### Post-Deployment Verification

#### Immediate Checks (within 5 minutes)
- [ ] Visit site and verify it loads correctly
- [ ] Test all links (Instagram, LinkedIn, email)
- [ ] Check slider functionality
- [ ] Test on mobile device
- [ ] Verify images load properly

#### Technical Verification (within 1 hour)
- [ ] Check `robots.txt`: https://your-site.com/robots.txt
- [ ] Check `sitemap.xml`: https://your-site.com/sitemap.xml
- [ ] Test 404 page: https://your-site.com/nonexistent-page
- [ ] Verify HTTPS is working (green padlock)

#### SEO Tool Verification (within 24 hours)

**1. Google Search Console**
- [ ] Add property: https://search.google.com/search-console
- [ ] Verify ownership (HTML file or DNS)
- [ ] Submit sitemap
- [ ] Request indexing for homepage

**2. Structured Data Testing**
- [ ] Google Rich Results Test: https://search.google.com/test/rich-results
  - Paste your URL
  - Verify Organization, WebSite, and ProfessionalService schemas
- [ ] Schema.org Validator: https://validator.schema.org/
  - Should show no errors

**3. Open Graph Testing**
- [ ] Facebook Debugger: https://developers.facebook.com/tools/debug/
  - Test URL and scrape again
  - Verify image and description appear
- [ ] LinkedIn Inspector: https://www.linkedin.com/post-inspector/
  - Check preview looks correct
- [ ] Twitter Card Validator: https://cards-dev.twitter.com/validator
  - Verify summary_large_image card

**4. Performance Testing**
- [ ] PageSpeed Insights: https://pagespeed.web.dev/
  - Target: 90+ for both mobile and desktop
  - Check Core Web Vitals
- [ ] GTmetrix: https://gtmetrix.com/
  - Should get A or B grade
- [ ] WebPageTest: https://www.webpagetest.org/
  - Test from multiple locations

**5. Mobile Testing**
- [ ] Mobile-Friendly Test: https://search.google.com/test/mobile-friendly
  - Should pass
- [ ] Test on real devices (iOS Safari, Chrome Android)
- [ ] Test touch/swipe functionality
- [ ] Verify animations work smoothly

**6. Accessibility Testing**
- [ ] WAVE: https://wave.webaim.org/
  - Should have 0 errors
- [ ] axe DevTools (browser extension)
  - Run automated accessibility check

**7. SEO Audit Tools**
- [ ] SEMrush Site Audit (if available)
- [ ] Ahrefs Site Audit (if available)
- [ ] Screaming Frog SEO Spider (free version)

### Search Engine Submission

**Google**
1. Google Search Console → URL Inspection
2. Enter homepage URL
3. Click "Request Indexing"
4. Repeat for important pages

**Bing**
1. Bing Webmaster Tools: https://www.bing.com/webmasters
2. Add site and verify
3. Submit sitemap
4. Submit URL for indexing

**Note:** Natural indexing typically takes 1-7 days. Manual submission can speed this up.

### Analytics Setup (Recommended)

**Google Analytics 4**
```html
<!-- Add to <head> in index.html -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

**Microsoft Clarity** (Optional - free heatmaps)
```html
<!-- Add to <head> in index.html -->
<script type="text/javascript">
    (function(c,l,a,r,i,t,y){
        c[a]=c[a]||function(){(c[a].q=c[a].q||[]).push(arguments)};
        t=l.createElement(r);t.async=1;t.src="https://www.clarity.ms/tag/"+i;
        y=l.getElementsByTagName(r)[0];y.parentNode.insertBefore(t,y);
    })(window, document, "clarity", "script", "YOUR_PROJECT_ID");
</script>
```

### Maintenance Schedule

**Weekly**
- Check Google Search Console for errors
- Monitor site uptime

**Monthly**
- Review analytics data
- Check for broken links
- Monitor page speed scores
- Review search rankings

**Quarterly**
- Update content if needed
- Review and refresh SEO strategy
- Check competitor websites
- Update sitemap lastmod dates if content changed

**Yearly**
- Comprehensive SEO audit
- Review and update keywords
- Check for new Schema.org types
- Security audit

### Troubleshooting

**Site not loading after deployment:**
- Wait 2-5 minutes for GitHub Pages to build
- Check repository Settings → Pages for error messages
- Verify `index.html` is in root directory

**404 errors for assets:**
- Check file paths are relative (not absolute)
- Verify all files were committed and pushed
- Check file names match exactly (case-sensitive)

**Custom domain not working:**
- Verify CNAME file exists in repository root
- Check DNS settings at domain registrar
- Wait up to 48 hours for DNS propagation
- Try clearing browser cache

**HTTPS not working:**
- Wait 24 hours for GitHub to provision SSL certificate
- Ensure "Enforce HTTPS" is checked in Settings
- Verify DNS is properly configured

**Images not loading:**
- Check all image paths use relative URLs
- Verify images are in `images/` folder
- Check file extensions match exactly (.webp, .svg)
- Try hard refresh (Ctrl+F5 or Cmd+Shift+R)

### Success Metrics (30 days post-launch)

- [ ] Indexed in Google (search: site:yupitsahub.com)
- [ ] Indexed in Bing (search: site:yupitsahub.com)
- [ ] PageSpeed score 90+ on mobile and desktop
- [ ] Zero critical errors in Search Console
- [ ] All structured data valid
- [ ] Mobile-friendly test passing
- [ ] All Core Web Vitals in "Good" range

### Additional Resources

- GitHub Pages Documentation: https://docs.github.com/en/pages
- Custom Domain Setup: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
- Google Search Central: https://developers.google.com/search
- Web.dev: https://web.dev/
- MDN Web Docs: https://developer.mozilla.org/

---

## Quick Reference Commands

```bash
# Check git status
git status

# Add changes
git add .

# Commit changes
git commit -m "Update: description of changes"

# Push to GitHub
git push origin main

# View git log
git log --oneline

# Create new branch
git checkout -b feature-branch-name
```

---

**Status**: Ready for deployment ✅  
**Last Updated**: 2026-07-29  
**SEO Score**: 100/100 optimizations implemented
