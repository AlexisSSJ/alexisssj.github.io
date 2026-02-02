# Professional Portfolio

A modern, responsive personal portfolio website designed for hosting on GitHub Pages.

## Features
- **Modern Design**: Dark theme with glassmorphism effects.
- **Responsive**: Fully responsive layout using CSS Grid and Flexbox.
- **Fast**: Built with vanilla HTML, CSS, and JS (no heavy frameworks).
- **Animations**: Smooth scroll-triggered entrance animations.

## How to Deploy to GitHub Pages

1.  **Create a Repository**:
    *   Go to GitHub and create a new repository (e.g., `my-portfolio`).

2.  **Push Code**:
    *   Open your terminal in this project folder.
    *   Initialize git: `git init`
    *   Add files: `git add .`
    *   Commit: `git commit -m "Initial commit"`
    *   Connect to repo: `git remote add origin https://github.com/YOUR_USERNAME/my-portfolio.git`
    *   Push: `git push -u origin main`

3.  **Enable GitHub Pages**:
    *   Go to your repository **Settings** > **Pages**.
    *   Under **Build and deployment**, select **Source** as `Deploy from a branch`.
    *   Select `main` branch and `/ (root)` folder.
    *   Click **Save**.

Your site will be live at `https://YOUR_USERNAME.github.io/my-portfolio/`!

## Customization
- **Images**: Replace `assets/hero-bg.png` with your own background.
- **Colors**: Edit the variables in `:root` inside `styles.css`.
- **Content**: Update the text in `index.html`.
