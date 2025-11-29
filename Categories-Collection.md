
Content categories stored in `src/content/categories.json` as a single JSON file.

## 📁 File Location

```
src/content/categories.json
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier (used in references) |
| `title` | string | Display name |

## 🔧 Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | Category description |

## 📝 Example Categories File

```json
[
  {
    "id": "announcements",
    "title": "Announcements",
    "description": "Official announcements and important updates from NSAE"
  },
  {
    "id": "technology",
    "title": "Technology",
    "description": "Latest technology trends and innovations in engineering"
  },
  {
    "id": "events",
    "title": "Events",
    "description": "Information about upcoming and past NSAE events"
  },
  {
    "id": "training",
    "title": "Training & Development",
    "description": "Professional development and training opportunities"
  },
  {
    "id": "membership",
    "title": "Membership",
    "description": "Membership information, benefits, and updates"
  },
  {
    "id": "research",
    "title": "Research & Publications",
    "description": "Research findings and technical publications"
  },
  {
    "id": "sustainability",
    "title": "Sustainability",
    "description": "Sustainable engineering practices and environmental topics"
  }
]
```

## 🎯 Usage in Posts

Reference categories by their ID:

```markdown
---
title: "My Blog Post"
categories: ["technology", "sustainability"]
---
```

---

## 📚 Related Documentation

- [Posts Collection](Posts-Collection) - Linking categories to posts
- [Authors Collection](Authors-Collection) - Linking authors to minutes
- [Markdown Reference](Markdown-Reference) - Minutes content formatting