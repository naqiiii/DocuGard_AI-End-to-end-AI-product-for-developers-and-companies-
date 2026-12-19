# Dataset & Data Engineering Strategy

> Identifying data sources and designing the data preparation pipeline for DocuGuard AI.

## ◆ 1. Overview

DocuGuard AI requires document data for two main research tasks:

- Invoice and receipt information extraction.
- Visual document tampering detection.

Financial validation will operate on the structured information extracted from documents.

## ◆ 2. Dataset Categories

```mermaid
flowchart TD
    A["Document Data"] --> B["Authentic Documents"]
    A --> C["Manipulated Documents"]

    B --> D["Information Extraction"]
    B --> E["Financial Validation"]

    C --> F["Tampering Detection"]

    D --> G["Research and Evaluation"]
    E --> G
    F --> G

    style B fill:#d1fae5,stroke:#059669,color:#064e3b
    style C fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style G fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
```

## ◆ 3. Potential Public Datasets

| Dataset | Data Type | Main Purpose | Research Area |
|---|---|---|---|
| [CORD](https://github.com/clovaai/cord) | Receipts | Receipt information extraction | Document AI |
| [SROIE](https://rrc.cvc.uab.es/?ch=13) | Scanned receipts | OCR and field extraction | Document AI |
| [FUNSD](https://guillaumejaume.github.io/FUNSD/) | Forms | Layout and entity extraction | Document AI |
| [DocTamper](https://github.com/freedom95/DocTamper) | Tampered document images | Document manipulation detection | Tampering detection |

**Important:** These datasets serve different research purposes. Their suitability for invoices, receipts and real-world fraud detection must be evaluated separately.

## ◆ 4. Data Preparation Pipeline

Before documents can be used for research, they require appropriate preparation.

```mermaid
flowchart TD
    A["Dataset Collection"] --> B["Data Inspection"]
    B --> C["Remove Invalid Samples"]
    C --> D["Format Standardization"]
    D --> E["Annotation Verification"]
    E --> F["Data Organization"]
    F --> G["Train / Validation / Test Split"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
    style G fill:#d1fae5,stroke:#059669,color:#064e3b
```

### Preparation Steps

- Inspect file formats and document quality.
- Identify missing or incorrect annotations.
- Standardize image dimensions and formats where appropriate.
- Check duplicate and corrupted samples.
- Organize labels and extracted fields.
- Separate training, validation and testing data where required.

## ◆ 5. Data Organization

A proposed dataset structure:

```text
dataset/
├── extraction/
│   ├── images/
│   ├── annotations/
│   └── metadata/
│
├── tampering/
│   ├── authentic/
│   ├── manipulated/
│   └── annotations/
│
└── evaluation/
    ├── test_samples/
    └── evaluation_metadata/
```

This is a logical organization plan, not a requirement to download or store all datasets in the repository.

## ◆ 6. Data Quality and Leakage Prevention

Reliable evaluation depends on data quality.

Key considerations:

- Check annotation accuracy.
- Avoid duplicate documents across data splits.
- Keep related versions of the same document in the same split.
- Avoid using test data during model development.
- Document dataset limitations and licensing conditions.
- Investigate whether synthetic manipulations represent realistic scenarios.

## ◆ 7. Dataset Evaluation Criteria

| Criterion | What to Examine |
|---|---|
| Relevance | Does the dataset contain invoices or receipts? |
| Size | How many usable samples are available? |
| Annotation | Are labels and field annotations provided? |
| Quality | Are images readable and sufficiently diverse? |
| Diversity | Are layouts and document sources varied? |
| Licensing | Are research and commercial uses permitted? |
| Limitations | Does the dataset represent real-world documents? |

## ◆ 8. Privacy and Licensing

- Review each dataset's license before use.
- Do not assume publicly available data is free for commercial use.
- Avoid exposing sensitive personal or financial information.
- Document dataset sources and attribution requirements.
- Define retention and deletion policies for uploaded documents.

## ◆ 9. Current Research Decisions

| Area | Proposed Direction |
|---|---|
| Receipt extraction | Investigate CORD and SROIE |
| Form understanding | Use FUNSD as a supplementary reference |
| Tampering detection | Investigate DocTamper |
| Financial validation | Derive structured values from extracted fields |
| Data splitting | Prevent duplicate and related-document leakage |
| Dataset storage | Keep external datasets outside the public repository unless licensing permits redistribution |

## ◆ 10. Open Questions

- Which datasets provide the best coverage of invoices?
- Are available tampering datasets sufficiently realistic?
- Can different datasets support a consistent evaluation strategy?
- How should missing or unreliable annotations be handled?
- Which datasets permit commercial use?

## ◆ 11. Phase Summary

**Deliverables:**
- Potential dataset sources.
- Dataset evaluation criteria.
- Data preparation workflow.
- Proposed data organization.
- Data quality and privacy considerations.

**Status:** Dataset strategy proposed. Detailed dataset inspection and suitability verification remain pending.

**Next Phase:** AI/ML Component Research & Design.

---

*DocuGuard AI — Research-Driven Intelligent Document Verification System*  
*Copyright © 2026 Syed Hassan Raza. All Rights Reserved.*
