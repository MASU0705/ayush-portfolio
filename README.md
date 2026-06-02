# Portfolio Website

A modern, responsive portfolio website built with Next.js and Tailwind CSS, ready for deployment on GitHub Pages.

## Features

- 🎨 Modern and responsive design
- ⚡ Fast performance with Next.js
- 🎯 Multiple sections: Hero, About, Projects, Skills, Contact
- 📱 Mobile-friendly navigation
- 🚀 Ready for GitHub Pages deployment
- ✨ Smooth scrolling and animations
- 🎭 Dark and light mode support

## Tech Stack

- **Framework:** Next.js 14
- **Styling:** Tailwind CSS
- **Language:** TypeScript
- **Deployment:** GitHub Pages

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/portfolio.git
cd portfolio
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Customization

### Update Personal Information

Edit the following components to add your personal details:

- **Hero Section:** `src/components/Hero.tsx` - Change your name and tagline
- **About Section:** `src/components/About.tsx` - Add your bio and achievements
- **Projects Section:** `src/components/Projects.tsx` - Add your projects
- **Skills Section:** `src/components/Skills.tsx` - List your skills
- **Contact Section:** `src/components/Contact.tsx` - Update contact information
- **Metadata:** `src/app/layout.tsx` - Update title and description

### Add Your Photo

1. Place your photo in `public/images/` folder
2. Update the About section to use your image instead of the emoji placeholder

## Deployment to GitHub Pages

### Step 1: Update Repository Configuration

In `next.config.js`, update the `basePath` and `assetPrefix` with your repository name:

```javascript
const nextConfig = {
  output: 'export',
  images: {
    unoptimized: true,
  },
  basePath: process.env.NODE_ENV === 'production' ? '/your-repo-name' : '',
  assetPrefix: process.env.NODE_ENV === 'production' ? '/your-repo-name' : '',
};
```

Replace `your-repo-name` with your actual repository name.

### Step 2: Build the Project

```bash
npm run build
```

### Step 3: Deploy

#### Option A: Using GitHub Actions (Recommended)

The repository includes a GitHub Actions workflow. Simply:

1. Push your code to GitHub
2. Go to your repository settings
3. Navigate to Pages → Source → Select "Deploy from a branch"
4. Choose the `gh-pages` branch

#### Option B: Manual Deployment

```bash
npm run build
git add out/
git commit -m "Deploy portfolio"
git push origin main
```

### Step 4: Configure GitHub Pages

1. Go to your repository settings
2. Navigate to **Pages**
3. Under "Build and deployment"
4. Select **GitHub Actions** as the source

Your portfolio will be live at: `https://yourusername.github.io/your-repo-name/`

## Project Structure

```
src/
├── app/
│   ├── layout.tsx          # Root layout
│   └── page.tsx            # Home page
├── components/
│   ├── Navigation.tsx      # Navigation bar
│   ├── Hero.tsx            # Hero section
│   ├── About.tsx           # About section
│   ├── Projects.tsx        # Projects section
│   ├── Skills.tsx          # Skills section
│   ├── Contact.tsx         # Contact section
│   └── Footer.tsx          # Footer
└── styles/
    └── globals.css         # Global styles
public/
├── images/                 # Add your images here
└── favicon.ico            # Site favicon
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run export` - Export static site
- `npm run lint` - Run ESLint

## Performance Optimization

- Static site generation for fast loading
- Image optimization with unoptimized flag for GitHub Pages
- CSS minification with Tailwind
- Responsive design for all devices

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the MIT License.

## Support

If you have any questions or need help, please open an issue on the GitHub repository.

---

Made with ❤️ by Your Name
