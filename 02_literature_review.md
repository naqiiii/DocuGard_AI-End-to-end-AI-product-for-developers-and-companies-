# Literature Review & Existing Solutions

## 1. Overview

This phase reviews existing research, datasets, AI/ML methods, and commercial document-processing solutions relevant to DocuGuard AI.

The review focuses on three main areas:

- Document AI and information extraction.
- Financial consistency validation.
- Document image tampering detection.

The purpose is to understand existing approaches, identify their limitations, and establish evidence-based design decisions for the proposed system.

## 2. Research Areas

### 2.1 Document AI and Information Extraction

Document AI focuses on extracting meaningful information from documents such as invoices, receipts, and forms.

Relevant tasks include:

- Optical Character Recognition (OCR).
- Key information extraction.
- Table and line-item extraction.
- Document layout understanding.
- Text and visual feature analysis.

**Relevant research and technologies:**

- LayoutLM: Combines textual and layout information for document understanding.
- LayoutLMv3: Uses text and image information for document AI tasks.
- Donut: Explores document understanding without a separate OCR pipeline.
- CORD: A public dataset for receipt information extraction.
- SROIE: A benchmark for scanned receipt OCR and information extraction.

**Design relevance:** These methods provide potential foundations for extracting invoice and receipt information before verification.

### 2.2 Financial Consistency Validation

Financial validation checks whether extracted financial information is logically and mathematically consistent.

Potential checks include:

- Line-item totals against the subtotal.
- Subtotal plus tax against the final total.
- Discount and additional-charge calculations.
- Missing or inconsistent financial fields.
- Currency and number-format consistency.

**Proposed approach:**

Use deterministic, rule-based validation after information extraction.

This component should remain separate from AI-based visual tampering detection because a mathematical inconsistency does not necessarily indicate document manipulation.

**Design relevance:** Rule-based validation can provide explainable findings that identify specific calculation or data inconsistencies.

### 2.3 Document Image Tampering Detection

Document image tampering detection focuses on identifying suspicious visual modifications in document images.

Potential manipulation scenarios include:

- Text or number alteration.
- Copy-move manipulation.
- Image splicing.
- Content insertion or removal.
- Re-saving and compression-related changes.
- Document recapture using a camera.

Potential technical approaches include:

- Image forensic analysis.
- CNN-based classification.
- Deep learning-based manipulation detection.
- Visual anomaly detection.
- Manipulation localization.

**Design relevance:** This research area provides potential methods for identifying suspicious visual regions or document-level manipulation indicators.

However, visual screening results should be treated as indicators for human review, not conclusive proof of fraud.

## 3. Existing Commercial Solutions

Several commercial platforms already provide document-processing capabilities.

| Platform | Relevant capabilities | Relevance |
|---|---|---|
| Microsoft Azure AI Document Intelligence | OCR, document analysis, field extraction | Document information extraction |
| Google Document AI | OCR, document processing, structured information extraction | Document understanding |
| Amazon Textract | Text extraction, forms, tables and document analysis | OCR and structured extraction |

These platforms demonstrate that document extraction is an established commercial application.

A detailed feature-by-feature comparison is still required before making claims about missing capabilities or product differentiation.

## 4. Initial Research Findings

The reviewed literature and existing technologies suggest the following:

- Document layouts, image quality, and document formats create challenges for reliable information extraction.
- Transformer-based document models can use textual and visual information to understand document structure.
- Rule-based financial checks can provide explainable mathematical validation.
- Image-forensic and deep-learning methods offer possible approaches for detecting visual manipulation.
- Synthetic tampering datasets may not fully represent real-world fraudulent documents.
- Document-processing systems must consider sensitive financial information and data privacy.

## 5. Potential Research Opportunity

The initial review suggests exploring a modular document-verification workflow that combines three components:

1. Document information extraction.
2. Financial consistency validation.
3. Visual tampering screening.

The findings from these components can be combined into a unified verification report for human review.

This is currently a **research opportunity hypothesis**, not a proven research gap. Further investigation and systematic comparison are required before claiming novelty.

## 6. Design Implications for DocuGuard AI

Based on the initial review, the following design decisions are proposed:

- Use an OCR and document-understanding component to extract structured information.
- Apply rule-based checks to validate financial calculations.
- Investigate image-forensic and deep-learning approaches for visual tampering screening.
- Keep financial validation and visual tampering detection as independent processing branches.
- Combine their findings into one verification report.
- Include human review for uncertain or suspicious results.
- Consider privacy, security, explainability, and limitations throughout the design.

These are proposed design decisions and have not been experimentally validated in this project.

## 7. Limitations of This Review

This phase represents an initial literature and solution review, not a systematic literature review.

The current limitations include:

- Not all relevant research papers have been examined.
- Commercial product capabilities require deeper feature-level verification.
- Dataset suitability requires further analysis.
- Research findings from benchmark datasets may not generalize to real-world fraudulent documents.
- No experimental implementation or performance evaluation has been conducted.

## 8. References

### Research Papers

- [LayoutLM: Pre-training of Text and Layout for Document Image Understanding (2019)](https://arxiv.org/abs/1911.08947)
- [LayoutLMv3: Pre-training for Document AI with Unified Text and Image Masking (2022)](https://arxiv.org/abs/2204.08387)
- [Donut: Document Understanding Transformer without OCR (2022)](https://arxiv.org/abs/2111.15664)
- [DocExtractNet: Receipt Key Information Extraction (2025)](https://doi.org/10.1016/j.ipm.2024.104046)
- [Key Information Extraction in Purchase Documents (2022)](https://aclanthology.org/anthology-files/anthology-files/pdf/pandl/2022.pandl-1.2.pdf)
- [Document Understanding Model Privacy Research (USENIX Security 2024)](https://www.usenix.org/system/files/usenixsecurity24-dentan.pdf)

### Datasets and Benchmarks

- [CORD — Consolidated Receipt Dataset](https://github.com/clovaai/cord)
- [SROIE — Scanned Receipt OCR and Information Extraction](https://rrc.cvc.uab.es/?ch=13)

### Commercial Technologies

- [Microsoft Azure AI Document Intelligence](https://azure.microsoft.com/en-us/products/ai-services/ai-document-intelligence)
- [Google Document AI](https://cloud.google.com/document-ai)
- [Amazon Textract](https://aws.amazon.com/textract/)

### Additional Resources

- [Microsoft Research — Document AI](https://www.microsoft.com/en-us/research/project/document-ai/)
- [Hugging Face — Document AI](https://huggingface.co/blog/document-ai)

---

**Research status:** Initial review completed. Detailed evidence comparison and further source verification remain necessary.


# Research Comparison

This document compares selected research papers, datasets, and technologies relevant to DocuGuard AI.

The comparison focuses on research objectives, methods, datasets, findings, limitations, and relevance to the proposed system.

## 1. Research Paper Comparison

| Research | Year | Main Focus | Method / Approach | Relevance to DocuGuard AI |
|---|---:|---|---|---|
| LayoutLM | 2019 | Document understanding | Joint text and layout representation | Provides a foundation for structured document understanding |
| LayoutLMv3 | 2022 | Multimodal document AI | Unified text and image pre-training | Relevant to combining visual and textual document information |
| Donut | 2022 | OCR-free document understanding | End-to-end document understanding transformer | Alternative approach to document information extraction |
| Key Information Extraction in Purchase Documents | 2022 | Purchase document information extraction | Document understanding and key information extraction | Relevant to extracting structured purchase information |
| DocExtractNet | 2025 | Receipt key information extraction | LayoutLMv3-based framework with multimodal features | Relevant to receipt field extraction |

## 2. Dataset Comparison

| Dataset | Document Type | Main Purpose | Potential Use |
|---|---|---|---|
| CORD | Receipts | Receipt parsing and key information extraction | Researching receipt information extraction |
| SROIE | Scanned receipts | OCR and information extraction | Evaluating receipt text and field extraction |
| FUNSD | Forms | Form understanding and entity extraction | Background research on document layout and field relationships |

**Important:** These datasets have different document types, annotations, and evaluation objectives. They should not be treated as interchangeable benchmarks.

## 3. Commercial Solution Comparison

| Platform | Main Capabilities | Potential Role |
|---|---|---|
| Azure AI Document Intelligence | OCR, layout analysis, document field extraction | Commercial document-processing reference |
| Google Document AI | Document OCR and structured information extraction | Commercial document-processing reference |
| Amazon Textract | Text, forms, and table extraction | Commercial document-processing reference |

This is a high-level comparison. It does not establish that these platforms lack financial validation or document-fraud detection features.

## 4. Comparative Analysis

### Document Information Extraction

Existing research demonstrates several approaches to document understanding.

- LayoutLM and LayoutLMv3 use textual and visual/layout information.
- Donut explores an OCR-free document-understanding approach.
- Receipt datasets provide benchmarks for evaluating information extraction.

**Implication:** DocuGuard AI should investigate both OCR-based and alternative document-understanding approaches before selecting a final extraction strategy.

### Financial Validation

Financial calculations can be checked using deterministic rules.

- Arithmetic validation is explainable.
- Specific inconsistencies can be reported.
- Extracted values must be sufficiently reliable before calculations are trusted.

**Implication:** Financial validation should be a separate component that operates on extracted structured data.

### Visual Tampering Detection

Image-forensic research explores methods for identifying manipulated visual content.

- Different manipulation techniques produce different visual traces.
- Image compression and quality changes can affect detection.
- Synthetic datasets may not represent all real-world manipulation scenarios.

**Implication:** Tampering detection should be treated as a screening component with explicit uncertainty and limitations.

## 5. Research Limitations and Open Questions

The initial comparison identifies several questions that require further investigation:

- Which extraction approach is most suitable for invoices and receipts?
- How should extraction uncertainty affect financial validation?
- Which public datasets are suitable for document tampering research?
- How can synthetic tampering data be distinguished from realistic manipulation scenarios?
- How should findings from independent verification components be combined?
- How can sensitive financial documents be processed while protecting privacy?

## 6. Initial Design Direction

The current evidence supports investigating a modular architecture:

1. Document preprocessing and information extraction.
2. Financial consistency validation.
3. Independent visual tampering screening.
4. Unified findings and human review.

This architecture is a proposed direction based on the initial review. It is not a claim of a novel or experimentally validated method.

## 7. Source Links

### Research Papers

- [LayoutLM](https://arxiv.org/abs/1911.08947)
- [LayoutLMv3](https://arxiv.org/abs/2204.08387)
- [Donut](https://arxiv.org/abs/2111.15664)
- [DocExtractNet](https://doi.org/10.1016/j.ipm.2024.104046)
- [Key Information Extraction in Purchase Documents](https://aclanthology.org/anthology-files/anthology-files/pdf/pandl/2022.pandl-1.2.pdf)
- [USENIX Security 2024 — Document Understanding Model Privacy](https://www.usenix.org/system/files/usenixsecurity24-dentan.pdf)

### Datasets

- [CORD](https://github.com/clovaai/cord)
- [SROIE](https://rrc.cvc.uab.es/?ch=13)
- [FUNSD](https://guillaumejaume.github.io/FUNSD/)

### Commercial Platforms

- [Azure AI Document Intelligence](https://azure.microsoft.com/en-us/products/ai-services/ai-document-intelligence)
- [Google Document AI](https://cloud.google.com/document-ai)
- [Amazon Textract](https://aws.amazon.com/textract/)

---

**Status:** Initial comparison. Detailed paper-level analysis, dataset suitability assessment, and product feature verification remain pending.



flowchart TD
    A["Research Papers"] --> D["Literature Analysis"]
    B["Open-Source Projects"] --> D
    C["Commercial Products"] --> E["Existing Solutions Analysis"]

    D --> F["Compare Methods and Limitations"]
    E --> F

    F --> G["Identify Potential Opportunities"]
    G --> H["Research Gap Hypothesis"]
    H --> I["Technical Design Decisions"]
