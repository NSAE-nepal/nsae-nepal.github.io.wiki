The Authors Collection manages profiles of content creators, contributors, and members who publish on the website. Files are stored in `src/content/authors/` as JSON files.

## 📁 File Location

```
src/content/authors/
├── john-doe.json
├── jane-smith.json
└── dr-rajesh-kumar.json
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Full name of the author |

## 🔧 Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `position` | string | Job title or role |
| `prefix` | array | Name prefixes (Er, Dr, Prof Dr, Mr, Ms) |
| `profileImage` | image/URL | Author's photo |
| `company` | string | Organization or company name |
| `neaRegNo` | string | NEA registration number |
| `necRegNo` | string | NEC registration number |
| `bio` | string | Short biography |
| `portfolio` | string (URL) | Personal website or portfolio |
| `socials` | object | Social media profiles |

## 📝 Example Author Profiles

### Basic Author

```json
{
  "name": "John Doe",
  "position": "Structural Engineer",
  "bio": "Passionate about sustainable building design with 10 years of experience in the field."
}
```

### Complete Author Profile

```json
{
  "name": "Rajesh Kumar Sharma",
  "prefix": ["er", "mr"],
  "position": "Senior Civil Engineer",
  "company": "NSAE Engineering Consultancy",
  "neaRegNo": "NEA-12345",
  "necRegNo": "NEC-A-67890",
  "profileImage": "https://example.com/photos/rajesh-kumar.jpg",
  "bio": "Experienced civil engineer specializing in infrastructure development and project management. Over 15 years of experience in large-scale construction projects across Nepal.",
  "portfolio": "https://rajeshkumar.engineer",
  "socials": {
    "linkedin": {
      "handle": "rajeshkumar-engineer",
      "link": "https://linkedin.com/in/rajeshkumar-engineer"
    },
    "x": {
      "handle": "rajesh_engineer",
      "link": "https://x.com/rajesh_engineer"
    },
    "facebook": {
      "handle": "rajesh.kumar.engineer",
      "link": "https://facebook.com/rajesh.kumar.engineer"
    }
  }
}
```

### Academic Author

```json
{
  "name": "Sarah Wilson",
  "prefix": ["prof_dr", "ms"],
  "position": "Professor of Environmental Engineering",
  "company": "Engineering University",
  "profileImage": "./images/sarah-wilson.jpg",
  "bio": "Leading researcher in environmental sustainability and water resource management. Published over 50 peer-reviewed papers.",
  "portfolio": "https://university.edu/faculty/wilson",
  "socials": {
    "linkedin": {
      "handle": "dr-sarah-wilson",
      "link": "https://linkedin.com/in/dr-sarah-wilson"
    },
    "youtube": {
      "handle": "@profwilson",
      "link": "https://youtube.com/@profwilson"
    }
  }
}
```

### Industry Professional

```json
{
  "name": "Michael Chen",
  "prefix": ["er"],
  "position": "Chief Technology Officer",
  "company": "BuildTech Solutions",
  "neaRegNo": "NEA-54321",
  "profileImage": "https://buildtech.example/team/michael-chen.jpg",
  "bio": "Technology leader driving digital transformation in the construction industry.",
  "portfolio": "https://michaelchen.tech",
  "socials": {
    "linkedin": {
      "handle": "michael-chen-cto",
      "link": "https://linkedin.com/in/michael-chen-cto"
    },
    "x": {
      "handle": "mchen_tech",
      "link": "https://x.com/mchen_tech"
    },
    "bluesky": {
      "handle": "mchen.tech",
      "link": "https://bsky.app/profile/mchen.tech"
    }
  }
}
```

## 👤 Name Prefixes

Available prefix options (can use multiple):

| Prefix | Usage |
|--------|-------|
| `er` | Engineer (Er.) |
| `dr` | Doctor (Dr.) |
| `prof_dr` | Professor Doctor (Prof. Dr.) |
| `mr` | Mister (Mr.) |
| `ms` | Ms. (Ms.) |

### Prefix Examples

```json
// Single prefix
"prefix": ["er"]

// Multiple prefixes
"prefix": ["er", "mr"]
"prefix": ["prof_dr", "ms"]
"prefix": ["dr", "ms"]
```

Display examples:
- `["er", "mr"]` → "Er. Mr. Rajesh Kumar"
- `["prof_dr"]` → "Prof. Dr. Sarah Wilson"
- `["dr", "ms"]` → "Dr. Ms. Jane Smith"

## 🖼️ Profile Images

Two ways to add profile images:

### 1. Local Image (Relative Path)

```json
{
  "profileImage": "./images/author-name.jpg"
}
```

Store in: `src/assets/authors/images/author-name.jpg`

### 2. External URL

```json
{
  "profileImage": "https://example.com/photos/author.jpg"
}
```

### Image Guidelines

- **Size**: 400x400px minimum (square)
- **Format**: WebP, JPG, or PNG
- **File size**: Under 500KB
- **Content**: Professional headshot
- **Background**: Clean, uncluttered
- **Quality**: High resolution for retina displays

## 📱 Social Media Configuration

Supported platforms: LinkedIn, X (Twitter), Facebook, YouTube, Bluesky

### Format

```json
{
  "socials": {
    "platform_name": {
      "handle": "username",  // Optional: display handle
      "link": "https://full-url.com"  // Required: full URL
    }
  }
}
```

### Complete Example

```json
{
  "socials": {
    "linkedin": {
      "handle": "johndoe-engineer",
      "link": "https://linkedin.com/in/johndoe-engineer"
    },
    "x": {
      "handle": "johndoe",
      "link": "https://x.com/johndoe"
    },
    "facebook": {
      "handle": "john.doe.engineer",
      "link": "https://facebook.com/john.doe.engineer"
    },
    "youtube": {
      "handle": "@johndoe",
      "link": "https://youtube.com/@johndoe"
    },
    "bluesky": {
      "handle": "johndoe.bsky.social",
      "link": "https://bsky.app/profile/johndoe.bsky.social"
    }
  }
}
```

### Platform-Specific Guidelines

**LinkedIn**
- Use profile URL: `linkedin.com/in/username`
- Handle: just the username part

**X (Twitter)**
- Use profile URL: `x.com/username`
- Handle: without @ symbol

**Facebook**
- Use profile or page URL
- Personal: `facebook.com/profile.name`
- Page: `facebook.com/PageName`

**YouTube**
- Use channel URL: `youtube.com/@handle` or `youtube.com/c/ChannelName`
- Handle: include @ if using handle

**Bluesky**
- Use profile URL: `bsky.app/profile/handle.domain`
- Handle: full handle including domain

## 🔧 Professional Registration Numbers

For registered engineers in Nepal:

```json
{
  "neaRegNo": "NEA-12345",  // Nepal Engineering Association
  "necRegNo": "NEC-A-67890" // Nepal Engineering Council
}
```

Guidelines:
- Include prefix (NEA-, NEC-)
- Use official format from certificates
- Verify accuracy before publishing

## ✍️ Bio Guidelines

### Best Practices

- **Length**: 50-200 characters optimal
- **Focus**: Key expertise and experience
- **Tone**: Professional but approachable
- **Include**: Years of experience, specializations, achievements
- **Avoid**: First-person pronouns, excessive jargon

### Good Examples

✅ "Experienced structural engineer with 15+ years in sustainable design. Led 50+ major infrastructure projects across Nepal."

✅ "Professor of Environmental Engineering specializing in water resources. Published researcher with 70+ papers in peer-reviewed journals."

✅ "Technology leader driving innovation in construction tech. Former CTO of BuildTech, passionate about digital transformation."

### Poor Examples

❌ "I am an engineer." (Too brief, lacks detail)

❌ "John is a really great engineer who loves his job and works very hard every day at being the best engineer he can be." (Too wordy, unprofessional)

❌ "Expert in HVAC, MEP, BIM, CAD, FEM, CFD, and many other technical things." (Acronym overload)

## 📄 File Naming

Author files should be named using kebab-case (lowercase with hyphens):

✅ Good:
- `john-doe.json`
- `dr-rajesh-kumar.json`
- `sarah-wilson-phd.json`

❌ Bad:
- `JohnDoe.json` (capitals)
- `john_doe.json` (underscores)
- `Dr. Rajesh Kumar.json` (spaces and special characters)

The filename becomes the author ID used in references:

```markdown
---
authors: ["john-doe", "sarah-wilson-phd"]
---
```

## 🔗 Linking Authors to Content

### In Posts

```markdown
---
title: "My Blog Post"
authors: ["john-doe", "jane-smith"]
---
```

### In Events (as Instructors)

```yaml
instructors:
  - instructorType: "nsae_member"
    nsaeMember: "dr-rajesh-kumar"
```

### In Minutes

```markdown
---
recordedBy: "jane-smith"
---
```

## ⚠️ Common Mistakes

1. **Inconsistent naming** - Use same format as filename
2. **Missing name field** - Only required field, must be present
3. **Invalid URLs** - Must be complete URLs with https://
4. **Wrong prefix format** - Use array even for single prefix
5. **Broken image links** - Verify image URLs work
6. **Long bios** - Keep concise and relevant
7. **Social links without handle** - Link is required, handle is optional
8. **Using JSON syntax incorrectly** - Validate JSON format

## ✅ JSON Validation

Always validate your JSON:

```bash
# Using Node.js
node -e "JSON.parse(require('fs').readFileSync('john-doe.json'))"

# Using online validators
# https://jsonlint.com
```

Common JSON errors:
- Missing commas between fields
- Trailing commas (not allowed in JSON)
- Unquoted field names
- Single quotes instead of double quotes
- Missing closing brackets

## 🎨 Best Practices

### Profile Completeness

**Minimum** (for basic listing):
```json
{
  "name": "John Doe",
  "position": "Engineer",
  "bio": "Brief description"
}
```

**Recommended** (for full profile):
```json
{
  "name": "John Doe",
  "prefix": ["er"],
  "position": "Senior Engineer",
  "company": "Company Name",
  "profileImage": "./images/john-doe.jpg",
  "bio": "Detailed professional summary",
  "socials": {
    "linkedin": {
      "link": "https://linkedin.com/in/johndoe"
    }
  }
}
```

### Update Frequency

- Review profiles quarterly
- Update when roles change
- Keep social links current
- Refresh photos every 2-3 years
- Update bio with new achievements

### Privacy Considerations

- Get consent before adding personal information
- Respect privacy preferences for social media
- Use professional email addresses
- Don't include sensitive personal data
- Allow authors to request profile removal

## 🚀 Publishing Checklist

- [ ] Name is complete and correctly spelled
- [ ] JSON syntax is valid (no errors)
- [ ] Filename uses kebab-case
- [ ] Profile image is optimized (if included)
- [ ] Bio is concise and professional
- [ ] All URLs are valid and working
- [ ] Social media links are correct
- [ ] Registration numbers are accurate (if applicable)
- [ ] Prefixes are in array format
- [ ] No sensitive personal information included

## 📚 Related Documentation

- [Posts Collection](Posts-Collection) - Linking authors to posts
- [Events Collection](Events-Collection) - Authors as event instructors
- [Committee Collection](Committee-Collection) - Committee member profiles
- [Image Guidelines](Image-Guidelines) - Profile image optimization