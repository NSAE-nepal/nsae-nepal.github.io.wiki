Job postings and career opportunities at the organization.

## 📁 File Location

```
src/content/careers/
├── senior-engineer-2024.md
├── project-manager.md
└── intern-position.mdx
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Job title (not empty) |
| `type` | enum | Employment type |
| `postedDate` | date | When posted |

## 🔧 Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `location` | string | `"Remote"` | Job location |
| `closingDate` | date | - | Application deadline |
| `draft` | boolean | `false` | Hide from production |
| `description` | string | - | Brief meta description (max 160 chars) |
| `status` | enum | `"open"` | `"open"` or `"closed"` |
| `company` | object | - | Company details |

## 💼 Employment Types

- `Full-time` - Full-time position
- `Part-time` - Part-time position
- `Contract` - Contract-based work
- `Internship` - Internship program

## 📝 Example Job Postings

### Basic Job Posting

```markdown
---
title: "Senior Structural Engineer"
location: "Butwal, Nepal"
type: "Full-time"
postedDate: 2024-11-15
status: "open"
draft: false
---

## About the Role

We are seeking an experienced structural engineer to join our team...

## Responsibilities

- Lead structural design projects
- Review and approve engineering drawings
- Mentor junior engineers

## Requirements

- Bachelor's degree in Civil Engineering
- 5+ years of experience
- NEA/NEC registration
- Proficiency in AutoCAD and structural analysis software

## Benefits

- Competitive salary
- Health insurance
- Professional development opportunities

## How to Apply

Send your resume to careers@nsae.org.np
```

### Complete Job Posting with Company

```markdown
---
title: "Project Manager - Infrastructure Development"
location: "Kathmandu"
type: "Full-time"
postedDate: 2024-11-20
closingDate: 2024-12-20
status: "open"
description: "Lead infrastructure projects for a growing engineering consultancy"
draft: false

company:
  name: "BuildTech Engineering Consultancy"
  logo: "https://buildtech.example/logo.png"
  website: "https://buildtech.example"
---

## About BuildTech

BuildTech Engineering Consultancy is a leading firm specializing in infrastructure development across Nepal.

## Position Overview

We're looking for an experienced Project Manager to oversee multiple infrastructure projects...

## Key Responsibilities

- Manage project timelines and budgets
- Coordinate with clients and stakeholders
- Lead project teams
- Ensure quality and compliance

## Required Qualifications

- Bachelor's degree in Civil Engineering
- PMP certification preferred
- 7+ years of project management experience
- Strong leadership skills

## What We Offer

- Salary: Negotiable based on experience
- Performance bonuses
- Health and life insurance
- Flexible working arrangements
- Training and development budget

## Application Process

1. Submit your CV and cover letter
2. Initial screening call
3. Technical interview
4. Final interview with management

**Application Deadline**: December 20, 2024

## Contact

Email: hr@buildtech.example  
Phone: +977-01-1234567
```

### Internship Posting

```markdown
---
title: "Engineering Intern - Summer 2025"
location: "Butwal / Remote"
type: "Internship"
postedDate: 2024-12-01
closingDate: 2025-01-31
status: "open"
description: "Hands-on engineering internship for undergraduate students"
draft: false
---

## Internship Program

Join our summer internship program and gain practical engineering experience!

## Duration

10-12 weeks (June - August 2025)

## What You'll Learn

- Real-world engineering projects
- CAD and design software
- Site visits and fieldwork
- Professional development workshops

## Eligibility

- Currently enrolled in engineering program
- Completed at least 2 years of study
- Strong academic record
- Interest in structural/civil engineering

## Stipend

Monthly stipend provided

## How to Apply

Send the following to internships@nsae.org.np:
- Resume/CV
- Cover letter
- Academic transcripts
- Letter of recommendation (optional)
```

## 🏢 Company Object

```yaml
company:
  name: "Company Name Pvt. Ltd."  # Required if company object used
  logo: "https://example.com/logo.png"  # Optional
  website: "https://example.com"  # Optional (must be valid URL)
```

## ⚖️ Validation Rules

### Closing Date Logic

If `closingDate` is provided, it must be **after** `postedDate`:

❌ Invalid:
```yaml
postedDate: 2024-12-01
closingDate: 2024-11-15  # Before posted date!
```

✅ Valid:
```yaml
postedDate: 2024-11-15
closingDate: 2024-12-15  # After posted date
```

## 🎯 Status Management

### Open Positions

```yaml
status: "open"
draft: false
```

Active job posting visible on website.

### Closed Positions

```yaml
status: "closed"
draft: false
```

Marks position as closed but keeps listing (for reference).

### Removed Positions

```yaml
draft: true
```

Hides completely from production build.

## 📅 Date Management

### Posting Date
```yaml
postedDate: 2024-11-15
```

### Optional Deadline
```yaml
closingDate: 2024-12-31
```

### Auto-close Feature
Consider closing positions after deadline:
- Manually update `status: "closed"`
- Or set `draft: true` to remove

## 🎨 Best Practices

### Job Titles
- Be specific and clear
- Use standard industry terms
- Include seniority level
- Examples:
  - ✅ "Senior Structural Engineer"
  - ✅ "Project Manager - Civil Engineering"
  - ❌ "Engineer Needed"
  - ❌ "Job Opening"

### Descriptions (Meta)
- 150-160 characters
- Include key requirements
- Mention location/type
- Example: "Lead infrastructure projects in Kathmandu. 5+ years experience required. Full-time position with competitive benefits."

### Job Content
Structure your job posting:

1. **About the Role** - Overview
2. **Responsibilities** - What they'll do
3. **Requirements** - Must-have qualifications
4. **Nice to Have** - Preferred skills
5. **Benefits** - What you offer
6. **Application Process** - How to apply

### Location Formatting
- Be specific: "Butwal, Lumbini Province"
- For remote: "Remote" or "Remote (Nepal only)"
- For hybrid: "Kathmandu (Hybrid)"
- Multiple locations: "Kathmandu / Butwal"

## ⚠️ Common Mistakes

1. **Empty title** - Must have descriptive title
2. **Wrong date order** - Closing before posting
3. **Invalid company URL** - Must be complete URL
4. **Too long description** - Keep meta under 160 chars
5. **Missing employment type** - Required field
6. **Unclear location** - Be specific
7. **No contact information** - Include how to apply

## 🚀 Publishing Checklist

### Banners
- [ ] Background image is optimized
- [ ] Title is compelling
- [ ] Button text is action-oriented
- [ ] Button link is correct and working
- [ ] Countdown date is correct (if used)
- [ ] Content position suits design
- [ ] Draft is set to false
- [ ] showBanner is true

### Careers
- [ ] Job title is specific and clear
- [ ] Employment type is correct
- [ ] Location is specified
- [ ] Posted date is current
- [ ] Closing date is after posted date (if used)
- [ ] Status is "open"
- [ ] Description is concise (under 160 chars)
- [ ] Content includes all key information
- [ ] Contact/application method is clear
- [ ] Company details are accurate (if included)
- [ ] Draft is set to false

## 📚 Related Documentation

- [Image Guidelines](Image-Guidelines) - Banner image optimization
- [Markdown Reference](Markdown-Reference) - Content formatting
- [Content Best Practices](Content-Best-Practices) - Writing guidelines