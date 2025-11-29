The Resources Collection manages downloadable documents, forms, reports, press releases, and other organizational resources. Files are stored in `src/content/resources/` as Markdown or MDX files.

## 📁 File Location

```
src/content/resources/
├── annual-report-2024.md
├── membership-form.md
└── press-release-conference.md
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Resource title |
| `resourceType` | enum | Type of resource (see types below) |
| `description` | string | Brief description of the resource |
| `pubDate` | date | Publication date |

## 🔧 Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `subtitle` | string | - | Additional subtitle |
| `draft` | boolean | `false` | Hide from production if true |
| `resourceImages` | array | - | Preview images for the resource |
| `attachments` | array | - | Downloadable files (PDFs, images, videos) |

## 📑 Resource Types

- `notice` - Official notices and announcements
- `press_release` - Media releases and statements
- `online_form` - Forms and applications
- `report` - Reports and documents
- `others` - Other types of resources

## 📝 Example Resources

### Basic Report

```markdown
---
title: "Annual Financial Report 2024"
resourceType: "report"
description: "Comprehensive financial overview for the fiscal year 2024"
pubDate: 2024-12-01
draft: false

attachments:
  - name: "Financial Report 2024"
    url: "https://example.com/reports/financial-2024.pdf"
    fileType: "files"
  
  - name: "Executive Summary"
    url: "https://example.com/reports/summary-2024.pdf"
    fileType: "files"
---

This report provides a detailed analysis of our financial performance...

## Key Highlights

- Revenue growth of 15%
- Successful completion of major projects
- Strategic investments in infrastructure

## Download

Download the full report using the link above.
```

### Press Release with Images

```markdown
---
title: "NSAE Launches New Training Program"
subtitle: "Empowering Engineers with Modern Skills"
resourceType: "press_release"
description: "National Society announces comprehensive training initiative for members"
pubDate: 2024-11-20
draft: false

resourceImages:
  - image: "./images/training-program-launch.jpg"
    alt: "Training program launch ceremony with attendees"
  - image: "./images/program-overview.jpg"
    alt: "Overview of training modules and curriculum"

attachments:
  - name: "Official Press Release"
    url: "https://example.com/press/training-launch.pdf"
    fileType: "files"
  
  - name: "Program Brochure"
    url: "https://example.com/brochures/training-program.pdf"
    fileType: "files"
  
  - name: "Launch Event Photos"
    url: "https://photos.example.com/album/launch-2024"
    fileType: "image"
---

FOR IMMEDIATE RELEASE

**Butwal, November 20, 2024** - The National Society of Agricultural Engineers...

## About the Program

The new training program includes...

## Contact Information

For media inquiries, contact...
```

### Online Form

```markdown
---
title: "Membership Application Form"
resourceType: "online_form"
description: "Apply for NSAE membership - Complete the form online"
pubDate: 2024-01-15
draft: false

attachments:
  - name: "Online Application Form"
    url: "https://forms.gle/membership-application"
    fileType: "files"
  
  - name: "Form Instructions (PDF)"
    url: "https://example.com/forms/instructions.pdf"
    fileType: "files"
  
  - name: "Sample Filled Form"
    url: "https://example.com/forms/sample.pdf"
    fileType: "files"
---

## How to Apply

1. Fill out the online form completely
2. Upload required documents
3. Submit the form
4. Wait for confirmation email

## Required Documents

- Passport-size photograph
- Copy of engineering license
- Academic certificates
- Identification document

## Processing Time

Applications are typically processed within 5-7 business days.
```

### Notice with Multiple Attachments

```markdown
---
title: "Updated Safety Guidelines for Field Work"
resourceType: "notice"
description: "Important safety protocols for all field engineers effective immediately"
pubDate: 2024-11-25
draft: false

resourceImages:
  - image: "./images/safety-guidelines-cover.jpg"
    alt: "Safety guidelines document cover"

attachments:
  - name: "Safety Guidelines Document"
    url: "https://example.com/docs/safety-guidelines-2024.pdf"
    fileType: "files"
  
  - name: "Safety Checklist"
    url: "https://example.com/docs/safety-checklist.pdf"
    fileType: "files"
  
  - name: "Training Video"
    url: "https://youtube.com/watch?v=example"
    fileType: "videos"
  
  - name: "Safety Poster"
    url: "https://example.com/images/safety-poster.jpg"
    fileType: "image"
---

## Notice to All Members

Effective December 1, 2024, all field engineers must comply with updated safety protocols.

## Key Changes

1. Mandatory safety equipment checks
2. New reporting procedures
3. Enhanced emergency protocols

## Compliance

All members must review and acknowledge these guidelines before December 1, 2024.
```

## 📎 Attachments Configuration

### File Types

| fileType | Usage | Examples |
|----------|-------|----------|
| `files` | Documents and files | PDFs, Word docs, spreadsheets |
| `videos` | Video content | YouTube links, video files |
| `image` | Images and graphics | Photos, infographics, posters |

### Attachment Structure

```yaml
attachments:
  - name: "Display Name"  # What users see
    url: "https://example.com/file.pdf"  # Valid URL required
    fileType: "files"  # One of: files, videos, image
```

### Example Attachments

```yaml
attachments:
  # PDF Document
  - name: "Annual Report 2024"
    url: "https://drive.google.com/file/d/example/view"
    fileType: "files"
  
  # Image
  - name: "Infographic"
    url: "https://example.com/images/infographic.png"
    fileType: "image"
  
  # Video
  - name: "Introduction Video"
    url: "https://youtube.com/watch?v=dQw4w9WgXcQ"
    fileType: "videos"
  
  # External Form
  - name: "Registration Form"
    url: "https://forms.gle/example123"
    fileType: "files"
```

## 🖼️ Resource Images

Preview images help users identify resources quickly.

```yaml
resourceImages:
  - image: "./images/document-cover.jpg"  # Relative or absolute path
    alt: "Document cover showing title and logo"  # Required for accessibility
  
  - image: "./images/page-preview.jpg"
    alt: "Preview of document first page"
```

### Image Guidelines

- Store images in `src/assets/` or relative to resource file
- Recommended size: 800x600px
- Format: WebP or optimized JPG
- **Always provide alt text** for accessibility
- Use descriptive filenames

## 🎨 Best Practices

### Title Guidelines

- Be specific and descriptive
- Include year for dated resources
- Use proper capitalization
- Keep concise but informative

Examples:
- ✅ "Annual Financial Report 2024"
- ✅ "Membership Application Form - General Category"
- ❌ "Report" (too vague)
- ❌ "form.pdf" (not descriptive)

### Description Guidelines

- Explain what the resource contains
- Mention who should use it
- Include key details (dates, requirements)
- Keep under 200 characters for better display

Examples:
- ✅ "Comprehensive financial overview for fiscal year 2024 including revenue, expenses, and strategic initiatives"
- ✅ "Official membership application form for all categories - Submit online or download PDF"
- ❌ "A document" (not informative)

### Resource Type Selection

Choose the most appropriate type:

- **notice**: Official communications, policy updates, announcements
- **press_release**: Media statements, public announcements
- **online_form**: Application forms, registration forms, surveys
- **report**: Annual reports, research reports, technical documents
- **others**: Anything not fitting above categories

### Attachment Best Practices

1. **Use descriptive names** - "Annual Report 2024" not "document.pdf"
2. **Verify URLs work** - Test links before publishing
3. **Choose correct fileType** - Helps with icons and handling
4. **Organize logically** - List primary documents first
5. **Consider file size** - Compress large files
6. **Host reliably** - Use stable hosting (Google Drive, official servers)

### Hosting Attachments

Recommended hosting options:

- **Google Drive**: Share link with "Anyone with link can view"
- **Official server**: `https://nsae.org.np/files/...`
- **GitHub releases**: For versioned documents
- **YouTube**: For video content
- **Cloud storage**: Dropbox, OneDrive (public links)

## 📅 Date Formatting

```markdown
pubDate: 2024-11-15  # ISO format: YYYY-MM-DD
```

Dates are displayed according to site locale settings.

## ⚠️ Common Mistakes to Avoid

1. **Missing required fields** - All 4 required fields must be present
2. **Invalid URLs** - Must be complete URLs with https://
3. **Wrong fileType** - Use correct type for proper display
4. **No alt text for images** - Accessibility requirement
5. **Broken attachment links** - Test all URLs before publishing
6. **Poor descriptions** - Too vague or too long
7. **Incorrect resourceType** - Choose most appropriate type

## 🔍 Resource Type Guidelines

### Notice
- Official organizational communications
- Policy changes and updates
- Important member notifications
- Deadline reminders
- Compliance requirements

### Press Release
- Public announcements
- Media communications
- Event announcements
- Achievement highlights
- Partnership announcements

### Online Form
- Membership applications
- Event registrations
- Survey forms
- Feedback forms
- Request forms

### Report
- Annual reports
- Financial statements
- Research findings
- Technical documentation
- Impact assessments

### Others
- Any resource not fitting above
- Mixed-content resources
- Archived materials
- Reference documents

## 📦 Complete Example

```markdown
---
title: "Conference Proceedings 2024"
subtitle: "Annual Engineering Conference - Complete Papers"
resourceType: "report"
description: "Full collection of research papers and presentations from the 2024 Annual Engineering Conference"
pubDate: 2024-10-30
draft: false

resourceImages:
  - image: "./images/proceedings-cover.jpg"
    alt: "Conference proceedings cover with event logo and theme"
  - image: "./images/contents-preview.jpg"
    alt: "Table of contents showing paper titles and authors"

attachments:
  - name: "Complete Proceedings (PDF - 25MB)"
    url: "https://nsae.org.np/files/proceedings-2024.pdf"
    fileType: "files"
  
  - name: "Executive Summary"
    url: "https://nsae.org.np/files/proceedings-summary.pdf"
    fileType: "files"
  
  - name: "Presentation Videos"
    url: "https://youtube.com/playlist?list=example"
    fileType: "videos"
  
  - name: "Conference Photo Gallery"
    url: "https://photos.nsae.org.np/conference-2024"
    fileType: "image"
---

## About These Proceedings

The 2024 Annual Engineering Conference brought together over 200 participants...

## Contents

This volume includes:

- 45 peer-reviewed research papers
- 12 keynote presentations
- Workshop summaries
- Panel discussion transcripts

## Topics Covered

- Sustainable Engineering
- Digital Transformation
- Infrastructure Development
- Environmental Engineering
- Technology Innovation

## Citation

Please cite papers from these proceedings using the following format:

Author(s). (2024). Paper Title. In *Proceedings of the Annual Engineering Conference 2024*. NSAE Publications.

## Downloads

Use the links above to download the complete proceedings or individual sections.
```

## 🚀 Publishing Checklist

- [ ] Title is descriptive and specific
- [ ] Correct resourceType selected
- [ ] Description is clear and informative
- [ ] Publication date is set
- [ ] All attachment URLs are valid and working
- [ ] Correct fileType for each attachment
- [ ] Images have alt text (if used)
- [ ] Images are optimized
- [ ] Content is proofread
- [ ] Draft is set to false
- [ ] File naming is consistent

## 📚 Related Documentation

- [Image Guidelines](Image-Guidelines) - Optimizing resource images
- [Markdown Reference](Markdown-Reference) - Content formatting
- [Content Best Practices](Content-Best-Practices) - Writing guidelines