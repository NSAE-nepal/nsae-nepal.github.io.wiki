Guidelines for creating high-quality, engaging, and SEO-friendly content.

## ✍️ Writing Guidelines

### Voice and Tone

**Professional but Approachable**
- Use clear, straightforward language
- Avoid jargon unless necessary
- Explain technical terms when first used
- Write in active voice

**Examples**:

✅ Good:
> "We're hosting a workshop on sustainable engineering practices. Join us to learn new techniques."

❌ Too formal:
> "The organization shall conduct a workshop pertaining to sustainable engineering methodologies."

❌ Too casual:
> "Hey guys! We got this awesome workshop thing happening, gonna be lit!"

### Content Structure

**Strong Opening**
- Hook readers in the first paragraph
- State the main point clearly
- Answer "Why should I read this?"

**Clear Organization**
- Use headings and subheadings
- Break content into scannable sections
- Keep paragraphs short (3-5 sentences)
- Use bullet points for lists

**Compelling Conclusion**
- Summarize key points
- Include call-to-action
- Provide next steps

### Readability

**Keep It Simple**
- Short sentences (15-20 words)
- Short paragraphs (3-4 sentences)
- Simple words over complex ones
- One idea per paragraph

**Use Transitions**
- Connect ideas smoothly
- Guide readers through content
- Examples: "Moreover", "However", "Therefore", "In addition"

## 📊 SEO Best Practices

### Title Optimization

**Guidelines**:
- 50-60 characters optimal
- Include primary keyword
- Make it compelling
- Use numbers when relevant

**Examples**:

✅ Good:
- "5 Essential Skills for Modern Engineers in 2025"
- "Sustainable Building Design: Complete Guide"
- "AutoCAD Workshop: Master 3D Modeling in 3 Days"

❌ Poor:
- "Article" (too vague)
- "Everything You Ever Wanted to Know About Engineering But Were Afraid to Ask" (too long)

### Meta Descriptions

**Guidelines**:
- 150-160 characters
- Include primary keyword
- Compelling and clear
- Include call-to-action

**Template**:
```
[What] Learn [topic] in this [format]. Discover [benefit] and [benefit]. [CTA]
```

**Examples**:

✅ Good:
> "Learn sustainable engineering in our comprehensive guide. Discover eco-friendly design principles and cost-effective solutions. Register for our workshop today."

### Keyword Usage

**Natural Integration**:
- Use keywords naturally in content
- Include in first paragraph
- Use in headings (H2, H3)
- Avoid keyword stuffing

**Keyword Placement**:
- Title
- Meta description
- First 100 words
- Subheadings
- Image alt text
- URL slug

## 🖼️ Visual Content

### When to Use Images

- Break up long text
- Illustrate complex concepts
- Show event photos
- Display data (charts, graphs)
- Provide examples

### Image Best Practices

**Quality**:
- High resolution (minimum 1200px width)
- Clear and focused
- Professional appearance
- Properly lit and composed

**Optimization**:
- Compress before uploading
- Use WebP format when possible
- Maximum 500KB per image
- Use descriptive filenames

**Accessibility**:
- Always include alt text
- Describe image content
- Don't start with "Image of..."
- Keep alt text under 125 characters

---

# Image Guidelines

Comprehensive guide for managing images on the NSAE website.

## 📁 Image Storage

### Directory Structure

```
src/assets/
├── images/          # General site images
│   ├── heroes/      # Hero/banner images
│   └── content/     # Content images
├── posts/           # Blog post images
│   └── 2024/
├── events/          # Event photos
│   └── 2025/
├── authors/         # Author profile pictures
├── committee/       # Committee member photos
└── resources/       # Resource preview images
```

### Naming Conventions

**Format**: `descriptive-name-with-hyphens.jpg`

✅ Good:
- `annual-conference-2025-banner.jpg`
- `autocad-workshop-participants.jpg`
- `sustainable-building-diagram.png`

❌ Bad:
- `IMG_1234.jpg`
- `photo.png`
- `Untitled-1.jpg`
- `download (1).jpg`

## 📐 Image Specifications

### Recommended Sizes

| Use Case | Dimensions | Aspect Ratio |
|----------|------------|--------------|
| Hero Images | 1920x800px | 2.4:1 |
| Blog Post Features | 1200x630px | 1.91:1 |
| Event Covers | 1200x800px | 3:2 |
| Author Profiles | 400x400px | 1:1 |
| Committee Photos | 400x400px | 1:1 |
| Content Images | 1200x800px | 3:2 |
| Thumbnails | 600x400px | 3:2 |

### File Formats

| Format | Best For | Notes |
|--------|----------|-------|
| **WebP** | All uses | Best compression, modern browsers |
| **JPEG** | Photos | Good compression, universal |
| **PNG** | Graphics, logos | Transparency support, larger files |
| **SVG** | Icons, logos | Scalable, smallest file size |

### File Size Limits

- **Hero images**: Under 500KB
- **Content images**: Under 300KB
- **Profile photos**: Under 200KB
- **Thumbnails**: Under 100KB

## 🔧 Image Optimization

### Before Upload

1. **Resize** to appropriate dimensions
2. **Compress** using tools:
   - [TinyPNG](https://tinypng.com/)
   - [Squoosh](https://squoosh.app/)
   - [ImageOptim](https://imageoptim.com/) (Mac)
3. **Convert** to WebP if possible
4. **Rename** descriptively
5. **Verify** quality after compression

### Compression Settings

**JPEG**:
- Quality: 80-85%
- Progressive encoding: Yes
- Strip metadata: Yes

**PNG**:
- Reduce colors to 256 or less (if possible)
- Optimize with pngquant
- Remove metadata

**WebP**:
- Quality: 80-85%
- Use for all modern browsers

## 🎨 Image Quality Standards

### Photography

**Requirements**:
- In focus
- Good lighting
- Proper exposure
- Professional composition
- No distracting elements

**For Events**:
- Capture key moments
- Show attendees (with permission)
- Include wide and detail shots
- Show venue and activities

**For Profiles**:
- Professional headshot
- Clean background
- Good lighting
- Facing camera
- Appropriate attire

### Graphics and Diagrams

**Requirements**:
- Clear and legible
- High contrast
- Readable text
- Proper labeling
- Consistent style

## ♿ Accessibility

### Alt Text Guidelines

**What to Include**:
- Describe image content
- State purpose/function
- Be concise and specific
- Use plain language

**Examples**:

✅ Good alt text:
```markdown
![Engineering students participating in hands-on AutoCAD workshop](workshop.jpg)

![Bar chart showing membership growth from 2020 to 2024, increasing from 150 to 350 members](growth-chart.png)

![Dr. Rajesh Kumar, NSAE President, professional headshot](rajesh-kumar.jpg)
```

❌ Poor alt text:
```markdown
![Image](workshop.jpg)

![Chart](growth-chart.png)

![Photo of person](rajesh-kumar.jpg)
```

**Alt Text Rules**:
- Don't start with "Image of" or "Picture of"
- Describe purpose, not just content
- Keep under 125 characters
- Use punctuation for clarity

### Decorative Images

If image is purely decorative:
```markdown
![](decorative-pattern.png)
```
Leave alt text empty (but include the attribute).

## 📝 Markdown Image Syntax

### Basic Image

```markdown
![Alt text](path/to/image.jpg)
```

### Image with Title

```markdown
![Alt text](path/to/image.jpg "Hover title text")
```

### Relative Paths

```markdown
# From a post in src/content/posts/
![Conference photo](../../assets/events/conference-2025.jpg)

# From a resource in src/content/resources/
![Report cover](../../assets/resources/annual-report.jpg)
```

### External Images

```markdown
![Logo](https://example.com/logo.png)
```

## 🖼️ Image Types Guide

### Hero Images

**Purpose**: Main banner/header images

**Specs**:
- Size: 1920x800px
- Format: WebP or JPEG
- File size: Under 500KB
- Content: Relevant to page content

**Tips**:
- Ensure text overlay readability
- Use high-quality, engaging images
- Consider mobile view (center important elements)

### Profile Photos

**Purpose**: Author and committee member photos

**Specs**:
- Size: 400x400px (square)
- Format: WebP or JPEG
- File size: Under 200KB
- Style: Professional headshot

**Tips**:
- Consistent background style
- Good lighting
- Clear, focused face
- Professional attire

### Content Images

**Purpose**: Illustrate content in posts/articles

**Specs**:
- Size: 1200x800px
- Format: WebP or JPEG
- File size: Under 300KB
- Content: Relevant and clear

**Tips**:
- Caption if needed
- Proper context
- High quality
- Optimized for web

## ⚠️ Common Mistakes

1. **Huge file sizes** - Always compress
2. **Poor naming** - Use descriptive names
3. **Missing alt text** - Required for accessibility
4. **Wrong aspect ratio** - Follow guidelines
5. **Low quality** - Use high-resolution originals
6. **Irrelevant images** - Must support content
7. **Copyright violations** - Use only licensed images

## 📸 Image Sources

### Recommended Free Stock Photos

- [Unsplash](https://unsplash.com/)
- [Pexels](https://pexels.com/)
- [Pixabay](https://pixabay.com/)

### Licensing

- Use images you have rights to
- Check license requirements
- Provide attribution if required
- Never use copyrighted images without permission

---

# Markdown Reference

Quick reference guide for Markdown syntax used in content files.

## 📝 Basic Syntax

### Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

**Best practices**:
- Use one H1 per page (usually the title)
- Don't skip heading levels
- Keep headings descriptive

### Paragraphs

```markdown
This is a paragraph. Leave a blank line between paragraphs.

This is another paragraph.
```

### Line Breaks

```markdown
First line  
Second line (two spaces at end of first line)

Or use HTML:
First line<br>
Second line
```

### Emphasis

```markdown
*Italic text* or _italic text_

**Bold text** or __bold text__

***Bold and italic*** or ___bold and italic___
```

Output: *italic*, **bold**, ***bold italic***

## 📋 Lists

### Unordered Lists

```markdown
- Item 1
- Item 2
- Item 3
  - Nested item 3.1
  - Nested item 3.2
- Item 4
```

### Ordered Lists

```markdown
1. First item
2. Second item
3. Third item
   1. Nested item 3.1
   2. Nested item 3.2
4. Fourth item
```

### Task Lists

```markdown
- [x] Completed task
- [ ] Incomplete task
- [ ] Another task
```

## 🔗 Links

### Basic Link

```markdown
[Link text](https://example.com)
```

### Link with Title

```markdown
[Link text](https://example.com "Hover title")
```

### Reference-style Link

```markdown
[Link text][reference]

[reference]: https://example.com "Optional title"
```

### Internal Links

```markdown
[About Us](/about)
[Events Page](/events)
```

## 🖼️ Images

### Basic Image

```markdown
![Alt text](path/to/image.jpg)
```

### Image with Link

```markdown
[![Alt text](path/to/image.jpg)](https://example.com)
```

## 💬 Blockquotes

```markdown
> This is a blockquote.
> It can span multiple lines.
>
> And multiple paragraphs.

> **Note**: You can use Markdown inside blockquotes.
```

## 💻 Code

### Inline Code

```markdown
Use `inline code` for short snippets.
```

### Code Blocks

````markdown
```javascript
function greet(name) {
  return `Hello, ${name}!`;
}
```
````

### Code Block with Line Numbers

````markdown
```javascript {1,3-4}
function greet(name) {
  console.log("Starting...");
  const message = `Hello, ${name}!`;
  return message;
}
```
````

## 📊 Tables

```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

### Table Alignment

```markdown
| Left | Center | Right |
|:-----|:------:|------:|
| L1   | C1     | R1    |
| L2   | C2     | R2    |
```

## ➖ Horizontal Rules

```markdown
---

***

___
```

## 🔲 Extended Syntax

### Footnotes

```markdown
Here's a sentence with a footnote.[^1]

[^1]: This is the footnote content.
```

### Definition Lists

```markdown
Term
: Definition of the term

Another Term
: Definition of another term
```

### Strikethrough

```markdown
~~This text is crossed out~~
```

### Emoji

```markdown
:smile: :heart: :thumbsup:
```

Or use Unicode: 😀 ❤️ 👍

## ⚠️ Special Characters

### Escaping Characters

Use backslash to escape:

```markdown
\* Not italic \*
\# Not a heading
\[Not a link\](url)
```

## 📌 Best Practices

### Do

✅ Use blank lines between elements  
✅ Be consistent with formatting  
✅ Use descriptive link text  
✅ Add alt text to all images  
✅ Keep lines under 80 characters (when possible)  
✅ Use proper heading hierarchy

### Don't

❌ Skip heading levels (H1 → H3)  
❌ Use HTML when Markdown works  
❌ Forget blank lines between elements  
❌ Use "click here" for links  
❌ Leave images without alt text  
❌ Overcomplicate simple content

## 🎯 Content-Specific Tips

### Blog Posts

```markdown
---
title: "Your Post Title"
pubDate: 2024-11-15
---

# Introduction

Your opening paragraph...

## Main Section

Content with **emphasis** and [links](url).

### Subsection

More detailed content.

## Conclusion

Wrap up and call-to-action.
```

### Events

```markdown
---
title: "Event Name"
eventStart: 2025-02-15T09:00:00
---

## About This Event

Event description...

## What You'll Learn

- Key point 1
- Key point 2
- Key point 3

## Registration

Register at [this link](url).
```

## 🆘 Common Issues

### Problem: List not rendering

❌ Wrong:
```markdown
These are items:
- Item 1
- Item 2
```

✅ Correct:
```markdown
These are items:

- Item 1
- Item 2
```
(Need blank line before list)

### Problem: Code block not formatting

❌ Wrong:
````markdown
```
code here
````

✅ Correct:
````markdown
```javascript
code here
```
````
(Specify language)

### Problem: Link not working

❌ Wrong:
```markdown
[Link] (https://example.com)
```

✅ Correct:
```markdown
[Link](https://example.com)
```
(No space before URL)

## 📚 Resources

- [Markdown Guide](https://www.markdownguide.org/)
- [CommonMark Spec](https://commonmark.org/)
- [GitHub Flavored Markdown](https://github.github.com/gfm/)