Frequently Asked Questions stored in `src/content/faq.json` as a single JSON file.

## 📁 File Location

```
src/content/faq.json
```

## 📋 Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `question` | string | The question |
| `answer` | string | The answer |

## 📝 Example FAQ File

```json
[
  {
    "id": "membership-types",
    "question": "What types of membership does NSAE offer?",
    "answer": "NSAE offers Life Membership, General Membership, Honorary Membership, Student Membership, Associate Membership, and Corporate Membership. Each category has specific eligibility criteria and benefits."
  },
  {
    "id": "how-to-join",
    "question": "How do I become a member?",
    "answer": "You can apply for membership by filling out the online application form available in the Resources section. Submit required documents including your engineering license, academic certificates, and ID proof. Applications are typically processed within 5-7 business days."
  },
  {
    "id": "membership-benefits",
    "question": "What are the benefits of NSAE membership?",
    "answer": "Members enjoy access to professional development programs, networking events, technical resources, discounted training fees, certification support, and representation in industry matters."
  },
  {
    "id": "annual-fees",
    "question": "What are the annual membership fees?",
    "answer": "Membership fees vary by category. Life Members pay a one-time fee. General Members pay annual dues. Student Members receive discounted rates. Contact us for current fee structure."
  },
  {
    "id": "event-registration",
    "question": "How do I register for NSAE events?",
    "answer": "Event registration links are available on each event page. Members receive priority registration and discounted fees. Some events may have limited capacity, so early registration is recommended."
  }
]
```

## 🎨 Best Practices

- Keep answers concise but complete
- Use simple, clear language
- Update regularly based on common inquiries
- Order by importance or frequency
- Include contact info for complex questions

---

## 📚 Related Documentation

- [Posts Collection](Posts-Collection) - Linking categories to posts
- [Authors Collection](Authors-Collection) - Linking authors to minutes
- [Markdown Reference](Markdown-Reference) - Minutes content formatting