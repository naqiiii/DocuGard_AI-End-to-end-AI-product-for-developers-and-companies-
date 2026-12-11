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
