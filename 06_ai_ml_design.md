# Phase 6 — AI/ML Component Research & Design

## ◆ 1. Overview

This phase defines the proposed AI/ML components of DocuGuard AI.

The system has three main technical areas:

- Document information extraction.
- Financial consistency validation.
- Visual document tampering screening.

The goal is to select suitable candidate methods based on published research, available tools, and project requirements.

**Important:** This document presents a proposed design. No models have been trained, tested, or validated as part of this project.

## ◆ 2. Proposed AI/ML Workflow

```mermaid
flowchart TD
    A["Invoice / Receipt Image"] --> B["Image Preprocessing"]

    B --> C["OCR and Document Extraction"]
    B --> D["Visual Tampering Screening"]

    C --> E["Structured Financial Fields"]
    E --> F["Financial Rule Validation"]

    F --> G["Financial Findings"]
    D --> H["Visual Findings"]

    G --> I["Findings Integration"]
    H --> I

    I --> J["Verification Report"]
    J --> K["Human Review"]
```

The two main branches operate independently:

- Information extraction identifies document fields and supports financial checks.
- Visual screening examines the document image for possible manipulation.
- Their findings are combined in one report.

## ◆ 3. Document Information Extraction

Document information extraction converts an invoice or receipt image into structured information.

### Main processing steps

- Image preprocessing: improve image quality and orientation.
- OCR: identify text in the document.
- Field extraction: identify values such as invoice number, date, subtotal, tax and total.
- Structured output: organize extracted fields for further processing.

### Candidate technologies and models

| Technology | Main purpose | Advantages | Limitations |
|---|---|---|---|
| Tesseract OCR | Text recognition | Open-source and accessible | Limited document-layout understanding |
| PaddleOCR | Text detection and recognition | Practical OCR pipeline | Requires additional field extraction |
| LayoutLMv3 | Document understanding | Combines text, layout and visual information | Requires suitable annotations and model adaptation |
| Donut | OCR-free document understanding | Direct document-to-structured-output approach | May require task-specific fine-tuning |

### Proposed direction

- Evaluate PaddleOCR as an initial OCR candidate.
- Investigate LayoutLMv3 for layout-aware information extraction.
- Consider Donut as an alternative approach.
- Compare extraction quality, computational requirements, complexity and licensing before selecting a final approach.

## ◆ 4. Financial Consistency Validation

Financial validation checks whether extracted financial values are internally consistent.

**Proposed approach: deterministic rule-based validation.**

An ML model is not necessary for basic arithmetic checks.

### Example validation rules

| Check | Validation |
|---|---|
| Line-item calculation | Quantity × unit price |
| Subtotal | Sum of line-item amounts |
| Tax | Check tax amount against the stated rate |
| Final total | Subtotal + tax − discount + additional charges |
| Required fields | Check whether important values are missing |
| Currency | Check consistency of currency representation |

### Example workflow

```mermaid
flowchart TD
    A["Extracted Financial Fields"] --> B["Validate Line Items"]
    B --> C["Check Subtotal"]
    C --> D["Check Tax and Discounts"]
    D --> E["Check Final Total"]
    E --> F["Generate Financial Findings"]
```

### Important limitation

A mismatch does not automatically mean fraud.

Possible explanations include:
- OCR extraction errors.
- Rounding differences.
- Missing line items.
- Incorrect or unusual document formatting.
- Genuine financial inconsistencies.

The system should report the discrepancy and allow human review.

## ◆ 5. Visual Document Tampering Screening

Visual tampering screening examines document images for possible signs of manipulation.

### Potential manipulation types

- Text or number alteration.
- Copy-move manipulation.
- Image splicing.
- Insertion or removal of document content.
- Editing followed by image compression or re-saving.

### Candidate approaches

| Approach | Purpose | Main limitation |
|---|---|---|
| Image forensic features | Identify inconsistencies in image characteristics | Sensitive to compression and image quality |
| CNN-based models | Learn visual manipulation patterns | May not generalize to unseen manipulation methods |
| Vision Transformers | Learn broader visual relationships | Can require substantial data and computation |
| Localization models | Highlight suspicious image regions | Accurate pixel-level annotations may be difficult to obtain |

### Proposed direction

Investigate a combination of:

- Image forensic analysis.
- Deep-learning-based manipulation screening.
- Suspicious-region localization, where suitable annotations are available.

The system should return a screening result and, where possible, a suspicious-region indication.

**Important:** A visual anomaly is not proof of document tampering. Image compression, scanning, resizing and poor lighting can also produce unusual visual patterns.

## ◆ 6. Findings Integration

The financial and visual branches should produce separate findings before being combined.

### Proposed report structure

| Output | Description |
|---|---|
| Extraction results | Recognized document fields |
| Financial findings | Arithmetic errors or inconsistencies |
| Visual findings | Possible image manipulation indicators |
| Evidence | Relevant values or suspicious image regions |
| Review status | Pending, reviewed or requires attention |

### Integration workflow

```mermaid
flowchart TD
    A["Financial Findings"] --> C["Findings Integration"]
    B["Visual Findings"] --> C
    C --> D["Unified Verification Report"]
    D --> E["Human Review"]
    E --> F["Final Review Decision"]
```

The system should avoid producing a definitive fraud verdict. It should communicate evidence, uncertainty and possible issues to a human reviewer.

## ◆ 7. Proposed Component Architecture

| Component | Proposed candidate | Role |
|---|---|---|
| Image preprocessing | OpenCV | Image preparation |
| OCR | PaddleOCR / Tesseract | Text recognition |
| Document understanding | LayoutLMv3 / Donut | Field extraction |
| Financial validation | Python rule engine | Arithmetic and consistency checks |
| Visual screening | CNN / Vision Transformer / image forensics | Manipulation screening |
| Region localization | Suitable localization model | Highlight suspicious areas |
| Findings integration | Backend processing layer | Combine component outputs |

These are candidate technologies, not final selections.

## ◆ 8. Model Selection Criteria

Candidate models and tools should be assessed using:

- Extraction or detection quality.
- Availability of suitable training and evaluation datasets.
- Generalization to different invoice and receipt formats.
- Computational requirements.
- Inference speed.
- Explainability and localization capabilities.
- Maintenance and integration complexity.
- Model and dataset licensing.
- Privacy and security requirements.

### Privacy and licensing considerations

- Verify dataset licenses before using any dataset.
- Check model licenses separately from software licenses.
- Do not assume that publicly available models or datasets permit commercial use.
- Avoid sending confidential financial documents to external services without appropriate authorization.
- Define document retention, access control and deletion policies.
- Keep sensitive document data out of public repositories.

## ◆ 9. Research Evidence vs Proposed Design

| Category | Current status |
|---|---|
| OCR and document understanding | Existing research and tools are available |
| Layout-aware extraction | Established research direction |
| Rule-based financial validation | Proposed deterministic approach |
| Deep-learning tampering screening | Existing research direction requiring domain-specific evaluation |
| Combined verification report | Proposed system design |
| Commercial reliability | Not established |
| Model performance | Not measured in this project |

The proposed architecture is a research-informed design, not an experimentally validated system.

## ◆ 10. Phase Summary

This phase defines the proposed AI/ML components for DocuGuard AI:

- OCR and document understanding for information extraction.
- Rule-based processing for financial consistency.
- Image forensics and deep learning for visual tampering screening.
- Independent processing branches combined into a human-review report.

**Current status:** Component research and proposed design. No implementation, training or experimental validation has been performed.

**Next phase:** Phase 7 — Evaluation & Testing Strategy.

---

**Copyright © 2026 Syed Hassan Raza. All Rights Reserved.**

Original documentation and system-design materials may not be reproduced, modified, redistributed or commercially used without prior written permission. Third-party research, datasets, models and tools remain subject to their respective licenses.
