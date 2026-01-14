# Document OCR

Cortex Arena's document intelligence system extracts data from any document format.

## Overview

Document OCR provides:

- **Text Extraction** — Pull text from images and PDFs
- **Data Recognition** — Identify specific fields
- **Structured Output** — JSON-formatted results
- **Batch Processing** — Handle multiple documents

## Supported Formats

| Format | Support Level |
|--------|---------------|
| PDF | ✅ Full |
| PNG/JPG | ✅ Full |
| TIFF | ✅ Full |
| WebP | ✅ Full |
| HEIC | ⚠️ Converted |
| Word (DOCX) | ✅ Full |
| Excel (XLSX) | ✅ Full |

## Use Cases

### Loan Document Processing

Extract data from lending documents:

```json
{
  "document_type": "1003_loan_application",
  "extracted_fields": {
    "borrower_name": "John Smith",
    "ssn_last_4": "1234",
    "property_address": "123 Main St, Austin, TX",
    "loan_amount": 450000,
    "loan_purpose": "Purchase"
  },
  "confidence": 0.94
}
```

### Property Documents

Process property-related files:

- Appraisals
- Rent rolls
- Tax returns
- Insurance documents
- Title documents

### Business Documents

Handle general business docs:

- Invoices
- Receipts
- Contracts
- ID verification

## API Reference

### Extract Text

```bash
POST /api/v1/ocr/extract
Content-Type: multipart/form-data

-F "document=@loan_application.pdf"
```

**Response:**
```json
{
  "success": true,
  "text": "Full extracted text...",
  "pages": 3,
  "processing_time": 2.4
}
```

### Extract Structured Data

```bash
POST /api/v1/ocr/extract-fields
Content-Type: multipart/form-data

-F "document=@1003.pdf"
-F "template=loan_application"
```

**Response:**
```json
{
  "success": true,
  "document_type": "1003_loan_application",
  "fields": {
    "borrower_name": {
      "value": "John Smith",
      "confidence": 0.98,
      "page": 1,
      "location": { "x": 100, "y": 200 }
    },
    "loan_amount": {
      "value": 450000,
      "confidence": 0.95,
      "page": 1
    }
  }
}
```

### Batch Processing

```bash
POST /api/v1/ocr/batch
Content-Type: multipart/form-data

-F "documents[]=@doc1.pdf"
-F "documents[]=@doc2.pdf"
-F "documents[]=@doc3.pdf"
```

## Integration

### MoneyMatcher Integration

Document OCR powers MoneyMatcher's automated underwriting:

1. Broker uploads loan package
2. OCR extracts all data points
3. AI validates against requirements
4. Pre-underwriting report generated

### Quest System Integration

Documents can trigger quests:

- Upload rent roll → Quest: "Verify rent roll accuracy"
- Upload appraisal → Quest: "Review property valuation"

## Best Practices

### For Best Results

1. **High-quality scans** — 300 DPI minimum
2. **Clear text** — Avoid handwritten if possible
3. **Proper orientation** — Auto-rotation available
4. **Clean documents** — No coffee stains 😄

### Document Preparation

```
✅ Good Document:
├── Clear, readable text
├── Proper orientation
├── All pages included
├── Good contrast
└── Standard format

❌ Poor Document:
├── Blurry or low resolution
├── Rotated incorrectly
├── Missing pages
├── Poor contrast
└── Unusual formatting
```

## Accuracy & Confidence

### Confidence Scores

Each extracted field includes a confidence score:

| Score | Interpretation |
|-------|----------------|
| 0.95+ | Very high confidence |
| 0.85-0.94 | High confidence |
| 0.70-0.84 | Medium confidence |
| <0.70 | Low confidence (review needed) |

### Improving Accuracy

1. **Use templates** — Pre-define expected fields
2. **Provide context** — Document type helps
3. **Validate results** — Human review for low confidence
4. **Feedback loop** — Report errors to improve

## Privacy & Security

### Data Handling

- Documents processed in memory
- No permanent storage (configurable)
- Encrypted in transit
- PII redaction available

### Compliance

- GDPR compliant
- SOC 2 Type II (in progress)
- CCPA compliant

---

{% hint style="info" %}
**Coming Soon**: AI-powered document categorization and automatic workflow routing.
{% endhint %}
