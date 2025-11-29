Complete guide to setting up the NSAE Office website locally for development and contribution.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

| Software | Minimum Version | Purpose |
|----------|----------------|---------|
| [Node.js](https://nodejs.org/) | 18.x or higher | JavaScript runtime |
| [Git](https://git-scm.com/) | Latest | Version control |
| Code Editor | Any | VS Code recommended |

### Recommended Tools

- **VS Code Extensions**:
  - Astro
  - Prettier - Code formatter
  - ESLint
  - Markdown All in One
  - GitLens

## 🚀 Quick Start

### 1. Clone the Repository

```bash
# Using HTTPS
git clone https://github.com/nsaeoffice/nsaeoffice.github.io.git

# Or using SSH (if configured)
git clone git@github.com:nsaeoffice/nsaeoffice.github.io.git

# Navigate to the project directory
cd nsaeoffice.github.io
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required packages including Astro, React, Tailwind CSS, and other dependencies.

### 3. Start Development Server

```bash
npm run dev
```

The site will be available at: `http://localhost:4321`

### 4. Open in Browser

Open your browser and navigate to:
```
http://localhost:4321
```

You should see the NSAE website homepage.

## 📁 Project Structure

```
nsaeoffice.github.io/
├── src/
│   ├── assets/          # Images, videos, and static files
│   │   ├── authors/     # Author profile images
│   │   ├── committee/   # Committee member photos
│   │   ├── events/      # Event images
│   │   └── images/      # General images
│   ├── components/      # Reusable UI components
│   ├── content/         # All content collections (Markdown & JSON)
│   │   ├── authors/     # Author profiles (.json)
│   │   ├── banners/     # Homepage banners (.md)
│   │   ├── careers/     # Job postings (.md)
│   │   ├── committee/   # Committee data (.json)
│   │   ├── events/      # Event details (.md)
│   │   ├── minutes/     # Meeting minutes (.md)
│   │   ├── posts/       # Blog posts and articles (.md)
│   │   ├── resources/   # Downloadable resources (.md)
│   │   ├── categories.json
│   │   ├── contacts.json
│   │   ├── donate.json
│   │   └── faq.json
│   ├── layouts/         # Page layouts
│   ├── pages/           # Route pages
│   └── styles/          # Global styles
├── public/              # Static assets (favicons, robots.txt)
├── astro.config.mjs     # Astro configuration
├── tsconfig.json        # TypeScript configuration
├── package.json         # Project dependencies
└── README.md            # Project README
```

## 🛠️ Available Commands

All commands are run from the root of the project:

| Command | Action |
|---------|--------|
| `npm install` | Installs dependencies |
| `npm run dev` | Starts local dev server at `localhost:4321` |
| `npm run build` | Build production site to `./dist/` |
| `npm run preview` | Preview production build locally |
| `npm run astro ...` | Run Astro CLI commands like `astro add`, `astro check` |

### Development Workflow

```bash
# Start development
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🔧 Configuration

### Astro Configuration

Located in `astro.config.mjs`:

```javascript
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://nsaeoffice.github.io',
  // Other configurations...
});
```

## 📝 Content Management

### Creating New Content

Content is stored in `src/content/` and organized by collection:

1. **Blog Post**: Create a `.md` file in `src/content/posts/`
2. **Event**: Create a `.md` file in `src/content/events/`
3. **Resource**: Create a `.md` file in `src/content/resources/`
4. **Author**: Create a `.json` file in `src/content/authors/`

See individual collection documentation for detailed field information.

### Adding Images

Store images in `src/assets/`:

```
src/assets/
├── images/           # General images
├── events/          # Event-specific images
├── posts/           # Blog post images
└── committee/       # Committee photos
```

Reference in Markdown:
```markdown
![Alt text](../../assets/images/my-image.jpg)
```

## 🌐 Environment Setup

### Local Development

No environment variables needed for basic development.

### Production Deployment

The site automatically deploys to GitHub Pages when you push to the main branch.

## 🐛 Troubleshooting

### Common Issues

#### Port Already in Use

If port 4321 is already in use:

```bash
# Kill the process using the port (Linux/Mac)
lsof -ti:4321 | xargs kill -9

# Or use a different port
npm run dev -- --port 3000
```

#### Dependencies Installation Fails

```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall dependencies
npm install
```

#### Build Errors

```bash
# Check for TypeScript errors
npm run astro check

# Clean build directory
rm -rf dist/
npm run build
```

### Node Version Issues

Ensure you're using Node.js 18.x or higher:

```bash
# Check Node version
node --version

# If using nvm, switch to Node 18
nvm use 18
```

## 🔄 Git Workflow

### Creating a New Branch

```bash
# Create and switch to a new branch
git checkout -b feat/your-feature-name

# Or
git checkout -b content/new-blog-post
```

### Making Changes

```bash
# Check status
git status

# Add files
git add .

# Commit changes
git commit -m "Add new blog post about engineering"

# Push to GitHub
git push origin feat/your-feature-name
```

### Updating Your Branch

```bash
# Fetch latest changes
git fetch origin

# Merge main into your branch
git merge origin/main
```

## 📦 Updating Dependencies

```bash
# Check for outdated packages
npm outdated

# Update all packages to latest compatible versions
npm update

# Update to latest versions (may have breaking changes)
npm install <package-name>@latest
```

## 🧪 Testing Your Changes

### Local Testing

1. **Start dev server**: `npm run dev`
2. **Navigate to changed pages**
3. **Verify content displays correctly**
4. **Check responsive design** (resize browser window)
5. **Test all links work**

### Production Build Test

```bash
# Build the site
npm run build

# Preview the build
npm run preview

# Open http://localhost:4321 to test
```

### Content Validation

Before committing:

- ✅ All required fields are present
- ✅ Dates are in correct format and includes Nepal's timezone (2026-01-29T22:44:00+5:45)
- ✅ Images are optimized
- ✅ Links work correctly
- ✅ Markdown renders properly
- ✅ No TypeScript errors

## 🌍 Browser Support

The site supports:

- Chrome (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Edge (last 2 versions)

## 💡 Development Tips

### Hot Reloading

Changes to files automatically reload the browser. If not working:

```bash
# Restart dev server
# Press Ctrl+C to stop
npm run dev
```

### Content Schema Validation

Astro automatically validates content against schemas defined in `content.config.ts`. Check the terminal for validation errors.

### VS Code Settings

Recommended `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[astro]": {
    "editor.defaultFormatter": "astro-build.astro-vscode"
  }
}
```

## 📚 Additional Resources

### Official Documentation

- [Astro Documentation](https://docs.astro.build)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Markdown Guide](https://www.markdownguide.org/)

### Project Documentation

- [Content Collections Overview](Home)
- [Contributing Guidelines](Contributing-Guidelines)
- [Project Structure](Project-Structure)

## 🆘 Getting Help

### Issues and Bugs

1. Check [existing issues](https://github.com/nsaeoffice/nsaeoffice.github.io/issues)
2. Create a new issue with:
   - Clear description
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable

### Questions

- Review this wiki documentation
- Check Astro documentation
- Ask in project discussions
- Contact the technical team

## ✅ Installation Checklist

- [ ] Node.js 18.x+ installed
- [ ] Git installed
- [ ] Repository cloned
- [ ] Dependencies installed (`npm install`)
- [ ] Dev server running (`npm run dev`)
- [ ] Site accessible at `localhost:4321`
- [ ] Code editor configured
- [ ] Git user configured
- [ ] Ready to contribute!

---

**Next Steps**: 
- Read [Contributing Guidelines](Contributing-Guidelines)
- Explore [Content Collections](Home)
- Start creating content!