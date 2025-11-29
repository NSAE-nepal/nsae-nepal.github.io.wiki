The Committee Collection manages organizational committee structures and member information. Files are stored in `src/content/committee/` as JSON files.

## 📁 File Location

```
src/content/committee/
├── committee-40.json
├── committee-39.json
└── committee-38.json
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Committee name/title |
| `committeeIteration` | number | Committee number (1-40) |
| `committeeMembers` | array | List of all committee members |

## 🔧 Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `draft` | boolean | `false` | Hide from production if true |

## 👥 Committee Member Fields

Each committee member requires:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `position` | enum | ✅ Yes | Role in committee (see positions below) |
| `name` | string | ✅ Yes | Full name of member |
| `membership` | enum | No | Type of membership |
| `prefix` | array | No | Name prefixes (Er, Dr, etc.) |
| `profileImage` | image | No | Member photo |
| `portfolio` | string (URL) | No | Personal website |
| `neaRegNo` | string | No | NEA registration number |
| `necRegNo` | string | No | NEC registration number |

## 📝 Committee Positions

### Core Positions (Must have exactly ONE of each)

| Position | Code | Description |
|----------|------|-------------|
| President | `president` | Committee head |
| Vice President | `vice-president` | Deputy head |
| Secretary | `secretary` | Main secretary |
| Joint Secretary | `joint-secretary` | Assistant secretary |
| Treasurer | `treasurer` | Financial officer |

### Other Positions (Can have multiple)

| Position | Code | Description |
|----------|------|-------------|
| Member | `member` | General committee member |
| Corporate Member | `corporate-member` | Corporate/organization representative |

## 🎫 Membership Types

| Type | Code | Description |
|------|------|-------------|
| Life Member | `life-member` | Lifetime membership |
| General Member | `general-member` | Standard membership |
| Honorary Member | `honorary-member` | Special recognition |
| Student Member | `student-member` | Student category |
| Associate Member | `associate-member` | Associate status |
| Corporate Member | `corporate-member` | Organization membership |

## 📝 Example Committee Files

### Basic Committee

```json
{
  "title": "Executive Committee 40th Iteration",
  "draft": false,
  "committeeIteration": 40,
  "committeeMembers": [
    {
      "position": "president",
      "name": "Rajesh Kumar Sharma",
      "prefix": ["er", "mr"],
      "membership": "life-member",
      "neaRegNo": "NEA-12345"
    },
    {
      "position": "vice-president",
      "name": "Sita Devi Thapa",
      "prefix": ["er", "ms"],
      "membership": "life-member",
      "neaRegNo": "NEA-23456"
    },
    {
      "position": "secretary",
      "name": "Prakash Adhikari",
      "prefix": ["er"],
      "membership": "general-member"
    },
    {
      "position": "joint-secretary",
      "name": "Sunita Karki",
      "prefix": ["er", "ms"],
      "membership": "general-member"
    },
    {
      "position": "treasurer",
      "name": "Ram Prasad Pandey",
      "prefix": ["er", "mr"],
      "membership": "life-member"
    },
    {
      "position": "member",
      "name": "Krishna Bahadur KC",
      "prefix": ["er"],
      "membership": "general-member"
    },
    {
      "position": "member",
      "name": "Gita Kumari Shrestha",
      "prefix": ["ms"],
      "membership": "associate-member"
    }
  ]
}
```

### Complete Committee with Photos

```json
{
  "title": "NSAE Executive Committee - 40th Iteration (2024-2026)",
  "draft": false,
  "committeeIteration": 40,
  "committeeMembers": [
    {
      "position": "president",
      "name": "Rajesh Kumar Sharma",
      "prefix": ["er", "mr"],
      "membership": "life-member",
      "profileImage": "./images/committee/rajesh-sharma.jpg",
      "portfolio": "https://rajeshkumar.engineer",
      "neaRegNo": "NEA-12345",
      "necRegNo": "NEC-A-67890"
    },
    {
      "position": "vice-president",
      "name": "Sita Devi Thapa",
      "prefix": ["er", "ms"],
      "membership": "life-member",
      "profileImage": "./images/committee/sita-thapa.jpg",
      "neaRegNo": "NEA-23456"
    },
    {
      "position": "secretary",
      "name": "Prakash Adhikari",
      "prefix": ["er", "mr"],
      "membership": "general-member",
      "profileImage": "./images/committee/prakash-adhikari.jpg",
      "portfolio": "https://linkedin.com/in/prakash-adhikari"
    },
    {
      "position": "joint-secretary",
      "name": "Sunita Karki",
      "prefix": ["er", "ms"],
      "membership": "general-member",
      "profileImage": "./images/committee/sunita-karki.jpg"
    },
    {
      "position": "treasurer",
      "name": "Ram Prasad Pandey",
      "prefix": ["dr", "mr"],
      "membership": "life-member",
      "profileImage": "./images/committee/ram-pandey.jpg",
      "neaRegNo": "NEA-34567",
      "necRegNo": "NEC-A-12345"
    },
    {
      "position": "member",
      "name": "Krishna Bahadur KC",
      "prefix": ["er"],
      "membership": "general-member",
      "profileImage": "./images/committee/krishna-kc.jpg"
    },
    {
      "position": "member",
      "name": "Gita Kumari Shrestha",
      "prefix": ["ms"],
      "membership": "associate-member",
      "profileImage": "./images/committee/gita-shrestha.jpg"
    },
    {
      "position": "member",
      "name": "Dipak Sharma",
      "prefix": ["er"],
      "membership": "student-member"
    },
    {
      "position": "corporate-member",
      "name": "TechBuild Engineering Pvt. Ltd.",
      "membership": "corporate-member",
      "portfolio": "https://techbuild.com.np"
    }
  ]
}
```

## ⚖️ Validation Rules

The system enforces these rules:

### 1. Unique Core Positions

Each committee **MUST** have exactly ONE of each:
- President
- Vice President
- Secretary
- Joint Secretary
- Treasurer

❌ **Invalid** (missing treasurer):
```json
{
  "committeeMembers": [
    {"position": "president", "name": "John"},
    {"position": "vice-president", "name": "Jane"},
    {"position": "secretary", "name": "Bob"},
    {"position": "joint-secretary", "name": "Alice"}
    // Missing treasurer - validation error!
  ]
}
```

❌ **Invalid** (two presidents):
```json
{
  "committeeMembers": [
    {"position": "president", "name": "John"},
    {"position": "president", "name": "Jane"},  // Error: only one allowed!
    // ... other members
  ]
}
```

### 2. Committee Iteration Range

- Must be between 1 and 40
- Use integer numbers only
- Typically increments by 1 for each term

## 📄 File Naming Convention

Use descriptive names with iteration number:

✅ Good:
- `committee-40.json`
- `executive-committee-40.json`
- `nsae-committee-2024-2026.json`

❌ Bad:
- `committee.json` (not specific)
- `Committee40.json` (wrong case)
- `40.json` (not descriptive)

## 🖼️ Profile Images

Store committee member photos:

```
src/assets/committee/images/
├── rajesh-sharma.jpg
├── sita-thapa.jpg
└── prakash-adhikari.jpg
```

Reference in JSON:
```json
{
  "profileImage": "./images/committee/rajesh-sharma.jpg"
}
```

### Image Guidelines

- **Size**: 400x400px (square)
- **Format**: WebP or JPG
- **Quality**: Professional headshots
- **Consistency**: Same style/background for all members
- **File size**: Under 300KB each

## 🎨 Best Practices

### Ordering Members

Recommended order in the array:

1. President
2. Vice President
3. Secretary
4. Joint Secretary
5. Treasurer
6. Members (alphabetically or by seniority)
7. Corporate Members

```json
{
  "committeeMembers": [
    {"position": "president", ...},
    {"position": "vice-president", ...},
    {"position": "secretary", ...},
    {"position": "joint-secretary", ...},
    {"position": "treasurer", ...},
    {"position": "member", ...},
    {"position": "member", ...},
    {"position": "corporate-member", ...}
  ]
}
```

### Name Formatting

- Use full legal names
- Include middle names if commonly used
- Be consistent with prefix usage
- Match official records

Examples:
- ✅ "Rajesh Kumar Sharma"
- ✅ "Dr. Sita Devi Thapa"
- ❌ "R.K. Sharma" (too abbreviated)
- ❌ "rajesh sharma" (wrong case)

### Corporate Members

For organizations:

```json
{
  "position": "corporate-member",
  "name": "Company Name Pvt. Ltd.",
  "membership": "corporate-member",
  "portfolio": "https://company-website.com"
}
```

- Use official registered company name
- Include legal suffix (Pvt. Ltd., etc.)
- Provide company website if available
- No personal prefixes for companies

## 📅 Committee Tenure

### Document Multiple Committees

Keep historical records:

```
src/content/committee/
├── committee-40.json  (Current: 2024-2026)
├── committee-39.json  (2022-2024)
├── committee-38.json  (2020-2022)
└── committee-37.json  (2018-2020)
```

### Title Suggestions

Include term years in title:

```json
{
  "title": "Executive Committee 40th Iteration (2024-2026)",
  "committeeIteration": 40
}
```

### Transitioning Committees

When a new committee forms:

1. Set previous committee to `draft: false` (keep published)
2. Create new committee file with incremented iteration
3. Update website to display current committee
4. Archive old committee for historical reference

## ⚠️ Common Mistakes

1. **Missing core positions** - Must have all 5 core roles
2. **Duplicate core positions** - Only one of each core role
3. **Invalid iteration number** - Must be 1-40
4. **Wrong position codes** - Use exact codes from documentation
5. **Inconsistent naming** - Maintain same format throughout
6. **Missing member names** - Name is required for all members
7. **Invalid JSON syntax** - Validate before committing
8. **Broken image paths** - Verify all images exist

## 🔍 Validation Examples

### ✅ Valid Committee

```json
{
  "title": "Committee 40",
  "committeeIteration": 40,
  "committeeMembers": [
    {"position": "president", "name": "John Doe"},
    {"position": "vice-president", "name": "Jane Smith"},
    {"position": "secretary", "name": "Bob Johnson"},
    {"position": "joint-secretary", "name": "Alice Brown"},
    {"position": "treasurer", "name": "Charlie Wilson"},
    {"position": "member", "name": "David Lee"}
  ]
}
```

### ❌ Invalid - Missing Secretary

```json
{
  "committeeMembers": [
    {"position": "president", "name": "John Doe"},
    {"position": "vice-president", "name": "Jane Smith"},
    // Missing secretary!
    {"position": "joint-secretary", "name": "Alice Brown"},
    {"position": "treasurer", "name": "Charlie Wilson"}
  ]
}
```

Error: "Committee must have exactly one 'secretary'. None found."

### ❌ Invalid - Duplicate President

```json
{
  "committeeMembers": [
    {"position": "president", "name": "John Doe"},
    {"position": "president", "name": "Jane Smith"},  // Duplicate!
    {"position": "secretary", "name": "Bob Johnson"},
    {"position": "joint-secretary", "name": "Alice Brown"},
    {"position": "treasurer", "name": "Charlie Wilson"}
  ]
}
```

Error: "Committee can only have one 'president'. Found 2."

## 🚀 Publishing Checklist

- [ ] Title includes iteration number and term years
- [ ] Committee iteration is correct (1-40)
- [ ] All 5 core positions present (exactly one each)
- [ ] All member names are complete and correct
- [ ] Prefixes are in array format
- [ ] Profile images are optimized (if included)
- [ ] Image paths are correct
- [ ] Registration numbers are accurate
- [ ] JSON syntax is valid
- [ ] Portfolio URLs work (if included)
- [ ] Draft is set to false
- [ ] Previous committee is archived appropriately

## 📊 Member Statistics

Track membership diversity:

```json
{
  "committeeMembers": [
    // 1 President (life-member)
    // 1 Vice President (life-member)
    // 1 Secretary (general-member)
    // 1 Joint Secretary (general-member)
    // 1 Treasurer (life-member)
    // 5 Members (mix of general/associate/student)
    // 2 Corporate Members
    // Total: 12 members
  ]
}
```

## 📚 Related Documentation

- [Authors Collection](Authors-Collection) - Similar structure for content authors
- [Image Guidelines](Image-Guidelines) - Profile photo optimization
- [Content Best Practices](Content-Best-Practices) - General guidelines