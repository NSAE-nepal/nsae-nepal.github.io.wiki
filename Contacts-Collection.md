
Contact information stored in `src/content/contacts.json` as a single JSON file.

## 📁 File Location

```
src/content/contacts.json
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |

## 🔧 Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | string | Physical address |
| `addressLink` | string (URL) | Google Maps link |
| `phoneNumbers` | array | Phone numbers |
| `emails` | array | Email addresses (valid format) |
| `socials` | object | Social media links |

## 📝 Example Contacts File

```json
[
  {
    "id": "main-office",
    "address": "Engineering Complex, Butwal-5, Lumbini Province, Nepal",
    "addressLink": "https://maps.google.com/?q=NSAE+Office+Butwal",
    "phoneNumbers": [
      "+977-71-123456",
      "+977-9812345678"
    ],
    "emails": [
      "info@nsae.org.np",
      "contact@nsae.org.np"
    ],
    "socials": {
      "facebook": {
        "handle": "nsae.official",
        "link": "https://facebook.com/nsae.official"
      },
      "linkedin": {
        "handle": "nsae-nepal",
        "link": "https://linkedin.com/company/nsae-nepal"
      },
      "x": {
        "handle": "nsae_nepal",
        "link": "https://x.com/nsae_nepal"
      },
      "youtube": {
        "handle": "@nsaenepal",
        "link": "https://youtube.com/@nsaenepal"
      }
    }
  }
]
```

---