
Homepage promotional banners with call-to-action buttons and optional countdowns.

## 📁 File Location

```
src/content/banners/
├── conference-2025.md
├── membership-drive.md
└── training-announcement.mdx
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `backgroundImage` | image | Banner background image |
| `title` | string | Main headline |
| `buttonText` | string | CTA button text |

## 🔧 Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `contentPosition` | enum | `"left"` | Position: `"left"` or `"right"` |
| `subtitle` | string | - | Text above title |
| `description` | string | - | Supporting text below title |
| `buttonLink` | string (URL) | `"#"` | Button destination |
| `buttonState` | enum | `"active"` | `"active"` or `"inactive"` |
| `showBanner` | boolean | `true` | Display banner or not |
| `countdownTarget` | date | - | Enable countdown to date |
| `draft` | boolean | `true` | Hide from production |

## 📝 Example Banners

### Basic Banner

```markdown
---
backgroundImage: "./images/conference-bg.jpg"
title: "Join Us at the Annual Conference 2025"
buttonText: "Register Now"
buttonLink: "/events/annual-conference-2025"
buttonState: "active"
showBanner: true
draft: false
---

Additional content can go here if needed.
```

### Banner with Countdown

```markdown
---
backgroundImage: "./images/training-banner.jpg"
contentPosition: "right"
subtitle: "Limited Seats Available"
title: "Professional Development Training"
description: "Master modern engineering techniques in our intensive 3-day workshop"
buttonText: "Secure Your Spot"
buttonLink: "https://forms.gle/training-registration"
buttonState: "active"
countdownTarget: 2025-02-15T09:00:00
showBanner: true
draft: false
---
```

### Announcement Banner

```markdown
---
backgroundImage: "./images/announcement-bg.jpg"
contentPosition: "left"
subtitle: "Important Update"
title: "New Membership Benefits Now Available"
description: "Check out the enhanced benefits for all NSAE members"
buttonText: "Learn More"
buttonLink: "/membership"
buttonState: "active"
showBanner: true
draft: false
---
```

## 🎨 Design Guidelines

### Background Images
- **Size**: 1920x800px recommended
- **Format**: WebP or JPG
- **Content**: Relevant to message
- **Text visibility**: Ensure readable text overlay
- **File size**: Under 500KB

### Content Position
- `left`: Content on left, image focus right
- `right`: Content on right, image focus left

### Button States
- `active`: Clickable, full color
- `inactive`: Grayed out, not clickable

## ⏱️ Countdown Feature

Automatically shows countdown timer to target date:

```markdown
---
countdownTarget: 2025-03-20T09:00:00
---
```

- Displays days, hours, minutes, seconds
- Automatically removes after date passes
- Use for events, registrations, deadlines

---


## 📚 Related Documentation

- [Image Guidelines](Image-Guidelines) - Banner image optimization
- [Markdown Reference](Markdown-Reference) - Content formatting
- [Content Best Practices](Content-Best-Practices) - Writing guidelines