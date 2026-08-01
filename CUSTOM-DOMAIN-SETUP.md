# Custom Domain Setup Guide
## Point yupitsahub.com to GitHub Pages

### Step 1: Configure DNS Records

Go to your domain registrar (where you bought yupitsahub.com) and add these DNS records:

#### Option A: Apex Domain (yupitsahub.com) - RECOMMENDED

Add these **4 A records**:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | @ | 185.199.108.153 | 3600 |
| A | @ | 185.199.109.153 | 3600 |
| A | @ | 185.199.110.153 | 3600 |
| A | @ | 185.199.111.153 | 3600 |

**Also add a CNAME record for www:**

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | www | lrangerpt.github.io | 3600 |

#### Option B: WWW Only (www.yupitsahub.com)

If you prefer www subdomain only:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | www | lrangerpt.github.io | 3600 |

---

### Step 2: Wait for DNS Propagation

⏱️ **DNS changes take time:**
- Minimum: 30 minutes
- Typical: 2-4 hours
- Maximum: 24-48 hours

You can check propagation status at:
- https://dnschecker.org (enter: yupitsahub.com)
- https://www.whatsmydns.net (enter: yupitsahub.com)

---

### Step 3: Enable HTTPS in GitHub (After DNS Propagates)

1. Go to: https://github.com/lrangerpt/yup-hub/settings/pages
2. Wait for the green checkmark that says "DNS check successful"
3. Check the box: **"Enforce HTTPS"**
4. Wait 10-20 minutes for SSL certificate provisioning

---

### Step 4: Verify It's Working

Once DNS propagates and HTTPS is enabled, test:

✅ http://yupitsahub.com → should redirect to https://yupitsahub.com  
✅ http://www.yupitsahub.com → should redirect to https://yupitsahub.com  
✅ https://yupitsahub.com → should load your site with green padlock  
✅ https://www.yupitsahub.com → should redirect to https://yupitsahub.com  

---

## Common Domain Registrars - Where to Add DNS

### Cloudflare
1. Log in to https://dash.cloudflare.com
2. Select your domain
3. Go to **DNS** → **Records**
4. Click **Add record**
5. Add the A records and CNAME record above
6. **Important:** Set Proxy status to "DNS only" (grey cloud, not orange)

### Namecheap
1. Log in to https://www.namecheap.com
2. Go to **Domain List** → Click **Manage**
3. Select **Advanced DNS** tab
4. Click **Add New Record**
5. Add the A records and CNAME record above

### GoDaddy
1. Log in to https://www.godaddy.com
2. Go to **My Products** → **DNS**
3. Click **Manage DNS**
4. Scroll to **Records**
5. Click **Add** for each record

### Google Domains (now Squarespace Domains)
1. Log in to https://domains.google.com or https://domains.squarespace.com
2. Click on your domain
3. Go to **DNS** → **Custom records**
4. Add the A records and CNAME record above

### Hover
1. Log in to https://www.hover.com
2. Click on your domain
3. Go to **DNS** tab
4. Click **Add a Record**
5. Add the A records and CNAME record above

---

## Troubleshooting

### "Domain is improperly configured"
- **Wait longer** - DNS can take up to 48 hours
- **Check DNS records** - Use dnschecker.org to verify they're set correctly
- **Remove old records** - Delete any conflicting A or CNAME records

### "Certificate provisioning failed"
- **Wait 24 hours** after DNS propagates
- **Uncheck and re-check** "Enforce HTTPS" in GitHub settings
- **Check CAA records** - Make sure you don't have CAA records blocking Let's Encrypt

### "Site shows 404 error"
- **Check CNAME file** - Make sure it exists and contains only: `yupitsahub.com`
- **Wait for GitHub Pages rebuild** - Can take 2-5 minutes after pushing CNAME

### "Cloudflare users: Site not loading"
- **Turn off Cloudflare proxy** - Set to "DNS only" (grey cloud)
- **Or use Full SSL mode** - Go to SSL/TLS → Set to "Full"

---

## DNS Configuration Examples

### Example 1: Cloudflare DNS Records

```
Type    Name    Content                 Proxy   TTL
A       @       185.199.108.153         DNS     Auto
A       @       185.199.109.153         DNS     Auto
A       @       185.199.110.153         DNS     Auto
A       @       185.199.111.153         DNS     Auto
CNAME   www     lrangerpt.github.io     DNS     Auto
```

### Example 2: Namecheap DNS Records

```
Type    Host    Value                   TTL
A       @       185.199.108.153         Automatic
A       @       185.199.109.153         Automatic
A       @       185.199.110.153         Automatic
A       @       185.199.111.153         Automatic
CNAME   www     lrangerpt.github.io     Automatic
```

---

## After Setup is Complete

Once your custom domain is working:

1. **Test all URLs** - Make sure redirects work correctly
2. **Update social media** - Change links to yupitsahub.com
3. **Submit to search engines** - Update Google Search Console with new domain
4. **Test SSL certificate** - Visit https://www.ssllabs.com/ssltest/ to verify

---

## Need Help?

If you're stuck after 48 hours:
1. Check DNS propagation: https://dnschecker.org
2. Verify GitHub Pages settings: https://github.com/lrangerpt/yup-hub/settings/pages
3. Contact your domain registrar's support

---

**Current Status:**
✅ CNAME file created and pushed to GitHub  
⏳ Waiting for you to configure DNS records  
⏳ DNS propagation (after you configure)  
⏳ HTTPS certificate (after DNS propagates)  
