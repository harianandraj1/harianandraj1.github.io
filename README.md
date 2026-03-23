# Harish A — Portfolio Website

A premium, dark-themed AI engineer portfolio website.

## 📁 File Structure
```
portfolio/
├── index.html       ← Main HTML
├── style.css        ← All styling
├── script.js        ← Interactions & animations
├── resume.pdf       ← Add your resume PDF here
└── README.md
```

## 🚀 Deployment

### Option 1: GitHub Pages (Free)
1. Create a new repo on GitHub (e.g., `harianandraj1.github.io`)
2. Upload all files to the repo
3. Go to **Settings → Pages → Source → main branch**
4. Your site will be live at: `https://harianandraj1.github.io`

### Option 2: Netlify (Recommended — Faster)
1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the `portfolio/` folder
3. You get a live URL instantly (e.g., `https://harish-portfolio.netlify.app`)
4. Optionally connect your GitHub repo for auto-deploy on push

## 📄 Adding Your Resume
- Place your resume PDF in the same folder as `index.html`
- Name it exactly `resume.pdf`

## 📧 Update Contact Info
In `index.html`, search and replace:
- `your@email.com` → your actual email
- `+91XXXXXXXXXX` → your actual phone number

## 🎨 Customizations
- Colors: Edit CSS variables in `:root` at the top of `style.css`
- Fonts: Change `--font-display` and `--font-body` variables
- Projects: Update the project cards in `index.html`
- Certifications: Replace placeholder `href="#"` with actual certificate links/PDFs
