# 🔧 DEPLOYMENT TROUBLESHOOTING CHECKLIST

## ✅ PRE-DEPLOYMENT CHECKS

Before pushing to GitHub or Vercel, verify:

### File Structure
- [ ] `index.html` exists in root directory (not in subfolder)
- [ ] `vercel.json` exists in root directory
- [ ] File names are lowercase (index.html, not Index.html)
- [ ] No spaces in file names

### Git Repository
- [ ] Repository initialized (`git init` done)
- [ ] Files committed (`git status` shows clean)
- [ ] Remote added (`git remote -v` shows origin)
- [ ] Pushed to GitHub (`git log` shows commits)

### File Content
- [ ] `index.html` starts with `<!DOCTYPE html>`
- [ ] No syntax errors in HTML (validate at validator.w3.org)
- [ ] All quotes closed properly
- [ ] vercel.json is valid JSON

---

## 🚨 COMMON ERRORS & FIXES

### Error: "No index.html found"
**Symptoms**: 404 error, blank page
**Fix**: 
```bash
# Verify index.html is in root
ls -la
# Should show index.html

# If in subfolder, move it:
mv subfolder/index.html .

# Commit and push
git add .
git commit -m "Fix: Move index.html to root"
git push
```

### Error: "Build failed"
**Symptoms**: Red X in Vercel, build error
**Fix**:
1. Go to Vercel project → Settings → Build & Development Settings
2. Set ALL commands to empty/blank:
   - Build Command: (empty)
   - Output Directory: (empty)
   - Install Command: (empty)
3. Click Save
4. Go to Deployments tab → Click "Redeploy"

### Error: "Repository not found"
**Symptoms**: Can't import repo in Vercel
**Fix**:
1. Go to: https://github.com/settings/installations
2. Click "Configure" next to Vercel
3. Under "Repository access", select "All repositories" or select specific repo
4. Click Save
5. Return to Vercel and try import again

### Error: "Permission denied"
**Symptoms**: Can't access repository
**Fix**:
```bash
# Re-authenticate with GitHub
gh auth login

# Or set up SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"
# Follow prompts, then add to GitHub
```

### Error: Page loads but looks broken
**Symptoms**: No styling, weird layout
**Fix**:
1. Check browser console (F12) for errors
2. Verify all CSS is inline in index.html
3. Clear browser cache (Ctrl+Shift+R or Cmd+Shift+R)
4. Wait 2-3 minutes for CDN propagation

---

## 🔍 VERIFICATION STEPS

### 1. Test Locally First
```bash
# Install simple HTTP server
npm install -g serve

# Run locally
cd aizora-deploy
serve

# Open http://localhost:3000
# Test all links and features
```

### 2. Check Git Status
```bash
# Show current status
git status

# Show remote URL
git remote -v

# Show commit history
git log --oneline -5

# Show files tracked by git
git ls-files
```

### 3. Verify on GitHub
1. Go to your GitHub repository
2. Click on `index.html` - should show full HTML
3. Click on `vercel.json` - should show valid JSON
4. Check that files are in root (not in subfolder)

### 4. Check Vercel Logs
1. Go to Vercel project
2. Click on latest deployment
3. Click "View Function Logs"
4. Look for errors or warnings

---

## 📋 STEP-BY-STEP: Fix Any Deployment

If your deployment isn't working, follow these steps in order:

### Step 1: Clean Repository
```bash
cd aizora-deploy

# Remove any git tracking
rm -rf .git

# Re-initialize
git init

# Add all files
git add .

# Commit
git commit -m "Fresh start"
```

### Step 2: Verify Files
```bash
# List all files
ls -la

# Check index.html exists
cat index.html | head -5

# Should show:
# <!DOCTYPE html>
# <html lang="en">
# <head>
```

### Step 3: Push to GitHub (Clean)
```bash
# If repository exists, delete it on GitHub first
# Then create new one

# Add remote
git remote add origin https://github.com/YOUR_USERNAME/aizora-website.git

# Push
git branch -M main
git push -u origin main
```

### Step 4: Import to Vercel (Clean)
1. Delete project from Vercel if it exists
2. Go to https://vercel.com/new
3. Click "Import Git Repository"
4. Select your repository
5. Configure:
   - Framework: Other
   - Root Directory: ./
   - Build Command: (leave empty)
   - Output Directory: (leave empty)
6. Click Deploy
7. Wait for completion

### Step 5: Verify Deployment
1. Click "Visit" button
2. Check homepage loads
3. Test all links
4. Check mobile view
5. Verify contact links work

---

## 🎯 SPECIFIC ISSUE FIXES

### Issue: "This page could not be found"
```bash
# Ensure index.html is in root, not subfolder
git mv some-folder/index.html .
git add .
git commit -m "Move index to root"
git push
```

### Issue: Fonts not loading
```html
<!-- Verify in index.html head section -->
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet"/>
```

### Issue: WhatsApp/Email links not working
```html
<!-- Verify links in index.html -->
<a href="https://wa.me/918989659008?text=Hi%20Aizora">WhatsApp</a>
<a href="mailto:workaizora@gmail.com">Email</a>
```

### Issue: Slow loading
1. Check Vercel Analytics for performance
2. Verify no large images
3. Check if CDN is active (should be automatic)

---

## 🆘 LAST RESORT: NUCLEAR OPTION

If nothing works, start completely fresh:

```bash
# 1. Delete everything
cd ..
rm -rf aizora-deploy

# 2. Extract fresh from ZIP
unzip aizora-final-deployment.zip
cd aizora-deploy

# 3. Initialize git
git init
git add .
git commit -m "Initial commit"

# 4. Delete old GitHub repo
# Go to GitHub → Settings → Delete repository

# 5. Create new GitHub repo
gh repo create aizora-website --public --source=. --push

# 6. Delete Vercel project
# Go to Vercel → Settings → Delete

# 7. Import fresh to Vercel
# Go to vercel.com/new → Import repo
```

---

## 📞 GET HELP

### Self-Help Resources
1. **Vercel Docs**: https://vercel.com/docs
2. **GitHub Docs**: https://docs.github.com
3. **HTML Validator**: https://validator.w3.org

### Contact Support
- **Vercel Support**: https://vercel.com/support
- **GitHub Support**: https://support.github.com
- **Aizora Team**: workaizora@gmail.com or WhatsApp +91 8989659008

---

## ✅ SUCCESS INDICATORS

Your deployment is successful when you see:

- ✅ Vercel deployment status: "Ready"
- ✅ Green checkmark on GitHub commit
- ✅ Live URL works: https://your-project.vercel.app
- ✅ All sections visible
- ✅ Animations working
- ✅ Mobile responsive
- ✅ Contact links functional
- ✅ Lighthouse score 90+

---

## 📊 PERFORMANCE CHECKLIST

After deployment, verify performance:

```
1. Open site in Chrome
2. Press F12 (Developer Tools)
3. Go to Lighthouse tab
4. Click "Generate report"

Target Scores:
- Performance: 90+
- Accessibility: 90+
- Best Practices: 90+
- SEO: 90+
```

---

## 🎉 DEPLOYMENT COMPLETE?

Once everything works:

1. ✅ Save your Vercel URL
2. ✅ Set up custom domain (optional)
3. ✅ Enable analytics
4. ✅ Share with clients
5. ✅ Update sitemap.xml with actual URL
6. ✅ Submit to Google Search Console
7. ✅ Test on multiple devices
8. ✅ Monitor performance

**You're live! 🚀**

---

**Updated**: February 2026  
**Status**: Comprehensive troubleshooting guide  
**Support**: workaizora@gmail.com | +91 8989659008
