# Emre Balıkçı - Portfolio Website

My personal portfolio website built with [Hugo](https://gohugo.io/) and the [Freaky theme](https://github.com/freaktopus/hugo-theme-freaky).

## 🚀 Setup

This site is configured to automatically deploy to GitHub Pages when you push to the `master` branch.

### Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/emrebalikci/emrebalikci.github.io.git
   cd emrebalikci.github.io
   ```

2. **Install Hugo** (if not already installed):
   ```bash
   # On macOS with Homebrew
   brew install hugo
   
   # Or download from https://gohugo.io/installation/
   ```

3. **Run the development server:**
   ```bash
   hugo server -D
   ```
   
   The site will be available at `http://localhost:1313`

### Creating Content

**Blog Posts:**
```bash
hugo new content posts/my-post.md
```

**Projects:**
```bash
hugo new content projects/my-project.md
```

**Articles:**
```bash
hugo new content articles/my-article.md
```

## ⚙️ Configuration

Edit `hugo.toml` to customize:
- Site title and description
- Your name and bio
- Social media links
- Navigation sections
- Color scheme

The theme supports:
- Custom avatars (place in `static/images/`)
- Social media integration
- Project showcases
- Blog posts and articles
- Custom contact purposes

## 📝 Customization

### Theme Override

To customize theme templates without modifying the theme itself:
1. Copy the template from `themes/freaky/layouts/` to `layouts/`
2. Make your changes in the local `layouts/` directory

### Styling

Custom CSS can be added to `assets/css/` or override theme variables in `hugo.toml`:

```toml
[params.style]
  accentColor = "#0066cc"
```

## 🌐 Custom Domain

The site uses a custom domain: **emrebalikci.com**

The `static/CNAME` file contains the domain configuration for GitHub Pages.

## 🚀 Deployment

The site automatically deploys to GitHub Pages via GitHub Actions when you:
1. Push to the `master` or `main` branch
2. The workflow builds the Hugo site and deploys to GitHub Pages

**GitHub Pages Settings:**
- Source: Deploy from a branch
- Branch: gh-pages (auto-created by the workflow)
- Domain: emrebalikci.com

## 📂 Project Structure

```
.
├── archetypes/        # Content templates
├── content/           # Site content
│   ├── posts/        # Blog posts
│   ├── projects/     # Project showcases
│   └── articles/     # Articles
├── data/             # Data files
├── layouts/          # Custom layout overrides
├── static/           # Static files (images, CNAME, etc.)
├── themes/
│   └── freaky/       # Hugo Freaky theme
├── hugo.toml         # Site configuration
└── .github/
    └── workflows/    # GitHub Actions workflows
```

## 🔧 GitHub Actions Workflow

The `.github/workflows/hugo.yml` workflow:
1. Triggers on push to master/main
2. Checks out the repository
3. Sets up Hugo
4. Builds the static site
5. Deploys to GitHub Pages

## 📄 License

The theme is licensed under its original license. See `themes/freaky/LICENSE` for details.

---

**Last Updated:** December 5, 2024
