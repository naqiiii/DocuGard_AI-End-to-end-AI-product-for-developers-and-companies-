# Literature Review & Existing Solutions

> Exploring existing research and technologies for intelligent invoice and receipt verification.

## ◆ 1. Research Overview

DocuGuard AI focuses on three main research areas:

```mermaid
flowchart TD
    A["Invoice / Receipt"] --> B["Information Extraction"]
    A --> C["Visual Tampering Screening"]
    B --> D["Financial Validation"]
    C --> E["Visual Findings"]
    D --> F["Verification Report"]
    E --> F
    F --> G["Human Review"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B fill:#d1fae5,stroke:#059669,color:#064e3b
    style C fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style D fill:#fef3c7,stroke:#d97706,color:#78350f
    style F fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style G fill:#f3f4f6,stroke:#6b7280,color:#111827
```

### 1.1 Document Information Extraction

Extract important information from invoices and receipts.

- OCR: Convert document images into text.
- Field extraction: Identify dates, totals, taxes and vendor details.
- Layout understanding: Identify tables and line items.

**Relevant research:**
- [LayoutLM](https://arxiv.org/abs/1911.08947)
- [LayoutLMv3](https://arxiv.org/abs/2204.08387)
- [Donut](https://arxiv.org/abs/2111.15664)

### 1.2 Financial Validation

Check whether extracted financial values are mathematically consistent.

- Line items vs subtotal.
- Subtotal + tax vs final total.
- Discounts and additional charges.
- Missing or inconsistent values.

**Proposed approach:** Rule-based validation for explainable results.

### 1.3 Visual Tampering Detection

Screen document images for suspicious modifications.

- Text or number alteration.
- Copy-move manipulation.
- Image splicing.
- Content insertion or removal.

**Research direction:** Image forensics, CNNs and visual anomaly detection.

*Important: A suspicious result is an indicator for human review, not proof of fraud.*

---

## ◆ 2. Existing Technologies

| Technology | Main purpose |
|---|---|
| LayoutLM / LayoutLMv3 | Document understanding |
| Donut | OCR-free document understanding |
| CORD | Receipt information extraction |
| SROIE | Receipt OCR and information extraction |
| Azure Document Intelligence | Commercial document processing |
| Google Document AI | Commercial document processing |
| Amazon Textract | Text, forms and table extraction |

### Useful Datasets

- [CORD Dataset](https://github.com/clovaai/cord) — Receipt parsing and information extraction.
- [SROIE Dataset](https://rrc.cvc.uab.es/?ch=13) — Receipt OCR and information extraction.
- [FUNSD Dataset](https://guillaumejaume.github.io/FUNSD/) — Form understanding and entity extraction.

---

## ◆ 3. Key Research Findings

| Research area | Observation |
|---|---|
| Information extraction | Document layouts and image quality create challenges. |
| Financial validation | Mathematical rules provide explainable checks. |
| Tampering detection | Visual manipulation can be difficult to detect reliably. |
| Dataset quality | Synthetic tampering may not represent real-world fraud. |
| Privacy | Financial documents require strong data protection. |

---

## ◆ 4. Proposed Research Direction

Based on the initial review, we propose investigating a modular verification system.

```mermaid
flowchart LR
    A["Document"] --> B["Information Extraction"]
    B --> C["Structured Data"]
    C --> D["Financial Validation"]

    A --> E["Visual Analysis"]

    D --> F["Combined Findings"]
    E --> F

    F --> G["Verification Report"]
    G --> H["Human Review"]

    style B fill:#d1fae5,stroke:#059669,color:#064e3b
    style D fill:#fef3c7,stroke:#d97706,color:#78350f
    style E fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style G fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
```

**Core design principles:**

- Keep financial validation and visual screening independent.
- Combine their findings in one report.
- Include human review for uncertain results.
- Consider privacy, security and explainability.

*This is a proposed research direction, not a proven research gap or experimentally validated solution.*

---

## ◆ 5. Open Research Questions

- Which extraction method is most suitable for invoices and receipts?
- Which datasets are suitable for tampering research?
- How should uncertain extracted values be handled?
- How should findings from independent components be combined?
- How can sensitive financial documents be protected?

---

## ◆ 6. References & Further Reading

**Research Papers**

- [LayoutLM — Document Image Understanding](https://arxiv.org/abs/1911.08947)
- [LayoutLMv3 — Multimodal Document AI](https://arxiv.org/abs/2204.08387)
- [Donut — OCR-free Document Understanding](https://arxiv.org/abs/2111.15664)
- [DocExtractNet — Receipt Information Extraction](https://doi.org/10.1016/j.ipm.2024.104046)
- [Document Model Privacy — USENIX Security 2024](https://www.usenix.org/system/files/usenixsecurity24-dentan.pdf)

**Commercial Technologies**

- [Microsoft Azure Document Intelligence](https://azure.microsoft.com/en-us/products/ai-services/ai-document-intelligence)
- [Google Document AI](https://cloud.google.com/document-ai)
- [Amazon Textract](https://aws.amazon.com/textract/)

**Additional Resources**

- [Microsoft Research — Document AI](https://www.microsoft.com/en-us/research/project/document-ai/)
- [Hugging Face — Document AI](https://huggingface.co/blog/document-ai)

---

## ◆ 7. Research Status

| Activity | Status |
|---|---|
| Initial literature review | Completed |
| Existing technology identification | Completed |
| Initial research comparison | Completed |
| Detailed dataset assessment | Pending |
| Commercial feature comparison | Pending |
| Experimental validation | Not performed |

**Next Phase:** Requirements Engineering — defining the system's functional and non-functional requirements.

---

*DocuGuard AI — Research-Driven Intelligent Document Verification System*  
*Copyright © 2026 Syed Hassan Raza. All Rights Reserved.*
