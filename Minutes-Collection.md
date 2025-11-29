

Meeting minutes and records stored in `src/content/minutes/` as Markdown or MDX files.

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Meeting topic/title (not empty) |
| `pubDate` | date | Meeting date |

## 🔧 Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `updatedDate` | date | - | Last updated date |
| `type` | enum | `"general"` | Meeting type |
| `location` | string | `"Virtual/Remote"` | Meeting location |
| `chairperson` | string | - | Meeting chair |
| `secretary` | string | - | Meeting secretary |
| `attendees` | array | - | List of attendees |
| `absent` | array | - | List of absentees |
| `downloadUrl` | string (URL) | - | PDF download link |
| `draft` | boolean | `false` | Hide from production |
| `recordedBy` | reference | - | Author who recorded |

## 🎭 Meeting Types

- `agm` - Annual General Meeting
- `executive` - Executive Committee Meeting
- `general` - General Meeting
- `emergency` - Emergency Meeting
- `sub-committee` - Sub-committee Meeting
- `other` - Other meeting types

## 📝 Example Minutes

```markdown
---
title: "Executive Committee Meeting - November 2024"
pubDate: 2024-11-15
type: "executive"
location: "NSAE Office, Butwal"
chairperson: "Er. Rajesh Kumar Sharma"
secretary: "Er. Prakash Adhikari"
attendees:
  - "Er. Rajesh Kumar Sharma"
  - "Er. Sita Devi Thapa"
  - "Er. Prakash Adhikari"
  - "Er. Ram Prasad Pandey"
absent:
  - "Er. Krishna Bahadur KC"
downloadUrl: "https://example.com/minutes/nov-2024.pdf"
recordedBy: "prakash-adhikari"
draft: false
---

## Meeting Called to Order

The meeting was called to order at 10:00 AM by President Er. Rajesh Kumar Sharma.

## Agenda Items

### 1. Approval of Previous Minutes

Motion to approve the minutes from October 2024 meeting. **Approved unanimously.**

### 2. Financial Report

Treasurer presented the financial report for Q3 2024:
- Total revenue: NPR 1,500,000
- Total expenses: NPR 1,200,000
- Net surplus: NPR 300,000

**Motion to accept the financial report. Approved.**

### 3. Upcoming Events

Discussion on the Annual Conference 2025:
- Dates: March 20-22, 2025
- Venue: Grand Hotel, Kathmandu
- Budget allocation: NPR 800,000

**Action Item**: Event committee to finalize speakers by December 15.

### 4. Membership Drive

Proposal to launch membership drive in January 2025.

**Decision**: Approved with budget of NPR 50,000 for promotional materials.

## Action Items

1. Secretary to circulate approved minutes - **Due: Nov 22**
2. Event committee to confirm speakers - **Due: Dec 15**
3. Treasurer to prepare membership drive budget - **Due: Dec 1**

## Next Meeting

**Date**: December 20, 2024  
**Time**: 10:00 AM  
**Location**: NSAE Office

## Adjournment

Meeting adjourned at 12:30 PM.
```

---
## 📚 Related Documentation

- [Posts Collection](Posts-Collection) - Linking categories to posts
- [Authors Collection](Authors-Collection) - Linking authors to minutes
- [Markdown Reference](Markdown-Reference) - Minutes content formatting