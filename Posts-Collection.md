
The Posts Collection manages blog posts, news articles, and notices for the website. Files are stored in `src/content/posts/` as Markdown (`.md`) or MDX (`.mdx`) files.

## 📁 File Location

```
src/content/
│   ├── blog/  
│   │   ├── example-blog.md
│   │   └── another-example-blog.md
│   ├── news/  
│   │   ├── example-news.md
│   │   └── another-example-news.md
│   ├── notices/  
│   │   ├── example-notices.md
│   │   └── another-example-notices.md

```

## 📋 Required Fields

Every post **must** include these fields in the frontmatter:

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | The post title (displayed as heading) |
| `pubDate` | date | Publication date (YYYY-MM-DD format) |

## 🔧 Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `subtitle` | string | - | Secondary heading below title |
| `type` | enum | `"blog"` | Post type: `"blog"`, `"news"`, or `"notice"` |
| `description` | string | - | Meta description (150-160 characters recommended) |
| `updatedDate` | date | - | When the post was last updated |
| `lastUpdated` | date/boolean | - | Override Git-generated update date |
| `heroImage` | image | - | Featured image at top of post |
| `heroImageAlt` | string | - | Alt text for hero image (required if heroImage used) |
| `tags` | array | - | Topic tags (e.g., `["engineering", "technology"]`) |
| `prev` | object | - | Previous page navigation link |
| `next` | object | - | Next page navigation link |
| `editUrl` | string/boolean | `true` | Edit link URL or false to hide |
| `draft` | boolean | `false` | If true, excludes from production builds |
| `featured` | boolean | `false` | Mark as featured content |
| `categories` | array | - | Reference to categories (e.g., `["tech-updates"]`) |
| `authors` | array | - | Reference to authors (e.g., `["john-doe"]`) |
| `relatedPosts` | array | - | Reference to related posts |

## 📝 Example Posts

### Basic Blog Post

```markdown
---
title: "Getting Started with Web Development"
pubDate: 2024-11-15
type: "blog"
description: "Learn the fundamentals of web development in this comprehensive guide."
tags: ["web-dev", "tutorial", "beginners"]
draft: false
featured: false
---

# Introduction

Welcome to web development! In this post, we'll cover...

## Topics Covered

- HTML Basics
- CSS Styling
- JavaScript Fundamentals

Your content goes here...
```

### News Article with Hero Image

```markdown
---
title: "NSAE Annual Conference 2025 Announced"
subtitle: "Join us for three days of innovation and networking"
type: "news"
pubDate: 2024-11-20
description: "The National Society of Agricultural Engineers announces its premier annual event."
heroImage: "./images/conference-2025.jpg"
heroImageAlt: "Conference banner showing venue and dates"
tags: ["events", "conference", "networking"]
categories: ["announcements"]
authors: ["jane-smith"]
featured: true
draft: false
---

We're excited to announce...
```

### Notice with Categories and Authors

```markdown
---
title: "Important Update: Membership Renewal Process"
type: "notice"
pubDate: 2024-11-25
description: "New streamlined process for renewing your NSAE membership."
categories: ["membership", "updates"]
authors: ["admin-team"]
featured: true
---

Dear members,

Please note the following changes...
```

## 🎨 Best Practices

### Title Guidelines
- Keep titles concise and descriptive (under 70 characters)
- Use sentence case (capitalize first word and proper nouns)
- Make titles compelling and informative
- Avoid clickbait or misleading titles

### Description Guidelines
- Write 150-160 characters for optimal SEO
- Include primary keywords naturally
- Make it compelling to encourage clicks
- Don't duplicate the title exactly

### Date Formatting
- Use ISO format with timezone: `2026-01-29T22:44:00+5:45` for specific times
- Dates are automatically converted by Astro

### Image Best Practices
- Store images in `src/assets/` or relative to post file
- Use descriptive filenames (e.g., `conference-banner-2025.jpg`)
- **Always provide `heroImageAlt`** when using `heroImage`
- Optimize images before uploading (WebP format recommended)
- Recommended size: 1200x630px for hero images

### Tags and Categories
- Use lowercase with hyphens (e.g., `"web-development"`)
- Limit to 3-5 relevant tags per post
- Be consistent with existing tags
- Categories must reference existing entries in `categories.json`

### Draft Posts
- Set `draft: true` to work on posts without publishing
- Draft posts appear in development mode but not production
- Remove draft status when ready to publish

## 🔗 References and Navigation

### Linking to Authors

```markdown
---
authors: ["john-doe", "jane-smith"]
---
```

Author IDs must match filenames in `src/content/authors/` (without `.json` extension).

### Linking to Categories

```markdown
---
categories: ["technology", "tutorials"]
---
```

Category IDs must exist in `src/content/categories.json`.

### Related Posts

```markdown
---
relatedPosts: ["getting-started-guide", "advanced-techniques"]
---
```

Use post slugs (filename without extension) to link related content.

### Custom Navigation

```markdown
---
prev: 
  link: "/posts/previous-article"
  label: "Previous: Introduction"
next:
  link: "/posts/next-article"
  label: "Next: Advanced Topics"
---
```

## ⚠️ Common Mistakes to Avoid

1. **Missing required fields** - Always include `title` and `pubDate`
2. **Invalid date format** - Use `YYYY-MM-DD` format
3. **Hero image without alt text** - Accessibility requirement
4. **Inconsistent tag naming** - Use kebab-case consistently
5. **Referencing non-existent authors/categories** - Check they exist first
6. **Forgetting to set draft: false** - Post won't appear in production
7. **Poor description length** - Aim for 150-160 characters

## 📊 Post Types

### Blog (`type: "blog"`)
- Long-form articles
- Tutorials and guides
- Opinion pieces
- Technical documentation

### News (`type: "news"`)
- Announcements
- Industry updates
- Organization news
- Event coverage

### Notice (`type: "notice"`)
- Important updates
- Policy changes
- Urgent information
- Member communications

## 🔍 SEO Considerations

- **Title**: Include primary keyword, keep under 60 characters
- **Description**: Unique for each post, 150-160 characters
- **Tags**: Use relevant keywords for discoverability
- **Hero Image**: Improves social media sharing
- **Content Quality**: Well-structured, valuable content ranks better

## 📁 File Naming

- Use lowercase with hyphens: `my-blog-post.md`
- Keep names descriptive and concise
- Avoid special characters except hyphens
- The filename becomes the URL slug

## 🚀 Publishing Checklist

Before publishing a post, verify:

- [ ] Title is clear and compelling
- [ ] Publication date is set correctly
- [ ] Description is 150-160 characters
- [ ] Hero image has alt text (if used)
- [ ] Tags are relevant and consistent
- [ ] Authors/categories exist and are referenced correctly
- [ ] Draft is set to `false`
- [ ] Content is proofread and formatted
- [ ] Links work correctly
- [ ] Images are optimized

## 📚 Related Documentation

- [Authors Collection](Authors-Collection) - Managing author profiles
- [Categories Collection](Categories-Collection) - Creating categories
- [Image Guidelines](Image-Guidelines) - Image optimization
- [Markdown Reference](Markdown-Reference) - Formatting content