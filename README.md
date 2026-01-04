# Noolika Stories - Saree Making Documentation

A comprehensive guide to understanding saree making, from raw fiber to the finished drape. This documentation covers fibers, dyeing, weaving, embellishments, printing, and finishing techniques.

## 🌐 Live Site

Visit the live documentation at: [https://anishantony.github.io/noolika_stories](https://anishantony.github.io/noolika_stories)

*(Update the URL after deploying to GitHub Pages)*

## 📚 Documentation Structure

- **Overview**: Complete saree-making journey
- **Fibers and Fabrics**: Cotton, silk, linen, jute, and synthetic fibers
- **Dyeing Techniques**: Yarn dyeing, resist dyeing, natural vs synthetic dyes
- **Weaving Techniques**: Plain weave, georgette, organza, ikat, jamdani
- **Embellishments**: Embroidery, zari work, appliqué
- **Printing Methods**: Handblock, screen, and digital printing
- **Finishes and Textures**: Slub, khadi, and crisp finishes
- **Glossary**: Quick reference guide and FAQs

## 🚀 Deploying to GitHub Pages

### Step 1: Push to GitHub

If you haven't already, initialize a git repository and push to GitHub:

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit - Noolika Stories documentation"

# Add remote repository (replace with your GitHub repo URL)
git remote add origin https://github.com/anishantony/noolika_stories.git

# Push to GitHub
git push -u origin main
```

### Step 2: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings** (top navigation)
3. Scroll down to **Pages** section (left sidebar)
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/docs`
5. Click **Save**

GitHub will automatically build and deploy your site. It may take a few minutes.

### Step 3: Update Configuration

After deployment, update the URLs in `docs/_config.yml`:

```yaml
baseurl: "/noolika_stories"  # Your repository name
url: "https://anishantony.github.io"  # Your GitHub Pages URL
```

Commit and push the changes:

```bash
git add docs/_config.yml
git commit -m "Update site URLs"
git push
```

## 🧑‍💻 Local Development

To run the site locally:

### Prerequisites

- Ruby (version 2.7 or higher)
- Bundler gem

### Setup

```bash
# Navigate to the docs folder
cd docs

# Install dependencies
bundle install

# Serve the site locally
bundle exec jekyll serve

# Open in browser
# Visit: http://localhost:4000/noolika_stories/
```

The site will automatically reload when you make changes to files.

## 📁 Project Structure

```
noolika_stories/
├── docs/
│   ├── _config.yml           # Jekyll configuration
│   ├── _layouts/             # HTML layouts
│   │   └── default.html      # Main layout template
│   ├── images/               # All images
│   ├── index.md              # Home page
│   ├── 00-overview.md        # Documentation pages
│   ├── 01-fibers-and-fabrics.md
│   ├── 02-dyeing-techniques.md
│   ├── 03-weaving-techniques.md
│   ├── 04-embellishments.md
│   ├── 05-printing-methods.md
│   ├── 06-finishes-and-textures.md
│   ├── 07-glossary.md
│   ├── Gemfile              # Ruby dependencies
│   └── Gemfile.lock         # Locked dependency versions
├── notes/                   # Original source notes
└── README.md               # This file
```

## ✏️ Making Changes

### Adding New Pages

1. Create a new `.md` file in the `docs/` folder
2. Add front matter at the top:

```yaml
---
layout: default
title: "Your Page Title"
---
```

3. Add the page to navigation in `docs/_layouts/default.html`

### Updating Existing Content

1. Edit the `.md` files in the `docs/` folder
2. Commit and push changes
3. GitHub Pages will automatically rebuild the site

### Adding Images

1. Place images in `docs/images/` folder
2. Reference in markdown: `![Alt text](images/filename.png)`

## 🎨 Customization

### Changing Theme

Edit `docs/_config.yml`:

```yaml
theme: minima  # Change to another GitHub Pages supported theme
```

Supported themes: minima, jekyll-theme-cayman, jekyll-theme-minimal, etc.

### Custom Styling

Modify the CSS in `docs/_layouts/default.html` within the `<style>` tags.

## 📝 License

This documentation is provided for educational purposes.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

**Built with ❤️ using Jekyll and GitHub Pages**
