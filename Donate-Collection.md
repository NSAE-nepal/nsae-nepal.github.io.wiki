
Donation information stored in `src/content/donate.json` as a single JSON file.

## 📁 File Location

```
src/content/donate.json
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `heroImage` | string | Header image path/URL |
| `impactAreas` | array | Areas donations support |
| `bankDetails` | object | Bank transfer information |

## 📝 Example Donate File

```json
[
  {
    "id": "general-donation",
    "heroImage": "/images/donate-hero.jpg",
    
    "impactAreas": [
       {
        "title": "Engineering Professional Development",
        "icon": "School",
        "description": "Conducting varios activities for professional development of agricultural engineers."
      },
      {
        "title": "Research and Development",
        "icon": "Microscope",
        "description": "Conducting research for the development of agriculture and engineering to solve the problem of society."
      },
      {
        "title": "Community Outreach",
        "icon": "Users",
        "description": "Organizing workshops and technical training for farmers in rural areas."
      }
    ],
    
    "bankDetails": {
      "bankName": "Agricultural Development Bank limited",
      "accountName": "Nepalese Society of Agricultural Engineers",
      "accountNumber": "0211600180212012",
      "branch": "Lagankhel, Lalitpur",
      "swift": "",
      "accountQRCode": "./images/qr-code.png"
    }
  }
]
```

## 🎨 Impact Area Icons

Available icons:
- `School` - School
- `Microscope` - Microscope
- `Users` - Users


## 📋 Bank Details

All fields in `bankDetails` object:

```json
{
  "bankName": "Bank Name",
  "accountName": "Account Holder Name",
  "accountNumber": "Account Number",
  "branch": "Branch Name",
  "swift": "SWIFT/BIC Code (optional)",
  "accountQRCode": "path/to/qr-code-image.png"
}
```

## 🖼️ QR Code Image

- Size: 400x400px minimum
- Format: PNG with transparency
- Content: Payment QR code
- Location: `src/assets/images/qr-code.png`

---