# Quick Start Guide - Portfolio Website

Your portfolio website is now ready! Follow these steps to get it live:

## 1. Install Dependencies
```bash
npm install
```

## 2. Test Locally
```bash
npm run dev
```
Visit http://localhost:3000 to see your site

## 3. Customize Your Content

Replace the following in the component files:
- Your name (Hero.tsx)
- Your bio and photo (About.tsx)
- Your projects (Projects.tsx)
- Your skills (Skills.tsx)
- Your contact information (Contact.tsx)

## 4. Prepare for Deployment

Update `next.config.js` line 8:
```javascript
basePath: process.env.NODE_ENV === 'production' ? '/your-repo-name' : '',
```

Replace `your-repo-name` with your GitHub repository name.

## 5. Deploy to GitHub Pages

### Option A: Automatic Deployment (Recommended)
```bash
git add .
git commit -m "Initial portfolio setup"
git push origin main
```

The GitHub Actions workflow will automatically:
- Build your site
- Deploy to GitHub Pages
- Make it live at: https://yourusername.github.io/your-repo-name/

### Option B: Manual Build & Deploy
```bash
npm run build
git add out/
git commit -m "Deploy portfolio"
git push origin main
```

## 6. Enable GitHub Pages

1. Go to: Settings → Pages
2. Source: Select "GitHub Actions"
3. Save

## 7. Verify Deployment

- Check GitHub Actions tab to see build status
- Your site will be live at: https://yourusername.github.io/your-repo-name/

## File Structure Overview

```
Portfolio/
├── src/
│   ├── app/              # Next.js app directory
│   ├── components/       # React components
│   └── styles/           # Stylesheets
├── public/               # Static assets
├── package.json          # Dependencies
├── next.config.js        # Next.js config
└── README.md            # Full documentation
```

## Key Components to Customize

1. **Hero.tsx** - Update name and title
2. **About.tsx** - Add your bio and photo
3. **Projects.tsx** - Showcase your work
4. **Skills.tsx** - List your expertise
5. **Contact.tsx** - Update email and links

## Important Notes

- The site uses static export for GitHub Pages
- No server-side code is needed
- Images should be in `/public/` folder
- Update social links in Hero.tsx and Footer.tsx

## Troubleshooting

**Build fails?**
- Run `npm install` again
- Clear node_modules: `rm -rf node_modules && npm install`
- Check Node.js version: `node --version` (should be 18+)

**Site not deploying?**
- Check GitHub Actions tab for errors
- Verify repository name in next.config.js
- Ensure gh-pages branch is created

**Links not working?**
- Check basePath in next.config.js matches repo name
- Use relative links without leading slash

## Next Steps

1. ✅ Install dependencies
2. ✅ Test locally
3. ✅ Customize content
4. ✅ Update next.config.js
5. ✅ Push to GitHub
6. ✅ Wait for deployment
7. ✅ View live portfolio!

Good luck! 🚀
