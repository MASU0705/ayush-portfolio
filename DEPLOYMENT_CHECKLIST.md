# Deployment Checklist

Complete these steps to deploy your portfolio to GitHub Pages:

## Content Customization
- [ ] Update your name in `src/components/Hero.tsx`
- [ ] Add your tagline/title in Hero section
- [ ] Update your bio in `src/components/About.tsx`
- [ ] Add your photo (replace emoji in About.tsx)
- [ ] Update projects in `src/components/Projects.tsx`
- [ ] Update skills in `src/components/Skills.tsx`
- [ ] Update contact information in `src/components/Contact.tsx`
- [ ] Update social media links (Hero.tsx, Contact.tsx, Footer.tsx)
- [ ] Update site title in `src/app/layout.tsx`
- [ ] Update metadata/description in layout.tsx

## Configuration
- [ ] Update `basePath` in `next.config.js` with your repo name
- [ ] Update `assetPrefix` in `next.config.js` with your repo name
- [ ] Update copyright name in `src/components/Footer.tsx`

## Testing
- [ ] Run `npm install`
- [ ] Run `npm run dev`
- [ ] Test locally at http://localhost:3000
- [ ] Check all sections load correctly
- [ ] Test navigation links (smooth scroll)
- [ ] Test responsive design on mobile
- [ ] Check form submission (Contact section)
- [ ] Verify all social links work

## GitHub Preparation
- [ ] Ensure `.git` is initialized (already done ✓)
- [ ] Update `.gitignore` if needed
- [ ] Check all files are ready to commit

## Deployment
- [ ] Run `npm run build` (verify no errors)
- [ ] Commit all changes: `git add .`
- [ ] Commit message: `git commit -m "Initial portfolio setup"`
- [ ] Push to GitHub: `git push origin main`
- [ ] Wait 2-3 minutes for GitHub Actions to complete

## Post-Deployment
- [ ] Check GitHub Actions tab (should show green checkmark)
- [ ] Go to Settings → Pages → Source (should say "GitHub Actions")
- [ ] Visit https://yourusername.github.io/your-repo-name/
- [ ] Test all sections and links on live site
- [ ] Verify forms are styled correctly
- [ ] Check mobile responsiveness on live site

## Optional Enhancements
- [ ] Add custom domain (in Settings → Pages)
- [ ] Enable custom 404 page
- [ ] Add Google Analytics
- [ ] Add blog section
- [ ] Add testimonials section
- [ ] Implement contact form backend
- [ ] Add dark mode toggle

## Performance
- [ ] Run Lighthouse audit
- [ ] Check PageSpeed Insights
- [ ] Verify images are optimized
- [ ] Check Core Web Vitals

## Final Checks
- [ ] All links working
- [ ] No console errors
- [ ] Mobile friendly
- [ ] Fast loading
- [ ] All content accurate

---

**Ready to deploy?** Follow the QUICK_START.md guide!
