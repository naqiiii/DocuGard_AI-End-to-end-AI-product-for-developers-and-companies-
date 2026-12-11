# Phase 7 — Evaluation & Testing Strategy

## ◆ 1. Overview

Evaluation is necessary to determine whether DocuGuard AI performs reliably on invoices and receipts.

This phase defines how each major component should be tested:

- Document information extraction.
- Financial consistency validation.
- Visual tampering screening.
- Findings integration and report generation.

**Important:** No experiments or model evaluations have been conducted. All metrics and acceptance criteria below are proposed evaluation plans, not achieved results.

## ◆ 2. Evaluation Workflow

```mermaid
flowchart TD
    A["Evaluation Dataset"] --> B["Data Quality Checks"]
    B --> C["Document Extraction Evaluation"]
    B --> D["Financial Validation Tests"]
    B --> E["Tampering Screening Evaluation"]

    C --> F["Component-Level Results"]
    D --> F
    E --> F

    F --> G["System Integration Tests"]
    G --> H["Error and Security Tests"]
    H --> I["Evaluation Report"]
```

## ◆ 3. Document Extraction Evaluation

The extraction component should be tested on different invoice and receipt layouts.

### Evaluation targets

- Invoice number.
- Document date.
- Vendor name.
- Subtotal.
- Tax amount.
- Discount.
- Final total.
- Line-item descriptions and amounts.

### Proposed metrics

| Metric | Purpose |
|---|---|
| Character Error Rate (CER) | Measures character recognition errors |
| Word Error Rate (WER) | Measures word recognition errors |
| Precision | Measures correctness of extracted predictions |
| Recall | Measures how many required fields were extracted |
| F1-score | Balances precision and recall |
| Exact Match | Measures whether extracted field values exactly match the reference |

Field-level evaluation should be reported separately. A high OCR score does not necessarily mean that financial fields were extracted correctly.

## ◆ 4. Financial Validation Evaluation

Financial validation should be tested using documents with known expected values.

### Proposed test cases

| Test case | Expected behavior |
|---|---|
| Correct line-item calculations | No arithmetic discrepancy |
| Incorrect subtotal | Report subtotal mismatch |
| Incorrect tax amount | Report tax inconsistency |
| Incorrect final total | Report total mismatch |
| Missing financial field | Report missing information |
| Rounding difference | Apply defined tolerance |
| OCR extraction error | Identify unreliable input where possible |

### Evaluation criteria

- Rule correctness.
- Detection of known inconsistencies.
- False-positive rate.
- False-negative rate.
- Handling of rounding and currency formats.

Financial rules should be tested independently from OCR so that extraction errors do not hide problems in the validation logic.

## ◆ 5. Visual Tampering Screening Evaluation

The tampering component should be evaluated using authentic and manipulated document images.

### Proposed manipulation categories

- Text or number alteration.
- Copy-move manipulation.
- Image splicing.
- Content insertion or removal.
- Compression and re-saving after editing.

### Proposed metrics

| Metric | Purpose |
|---|---|
| Accuracy | Overall classification correctness |
| Precision | Reliability of positive tampering predictions |
| Recall | Ability to detect manipulated documents |
| F1-score | Balance between precision and recall |
| ROC-AUC | Measures classification discrimination |
| IoU | Measures overlap between predicted and reference manipulated regions |

IoU is relevant only if the dataset provides suitable region-level annotations.

### Important evaluation risks

- Synthetic manipulations may not represent real-world fraud.
- Models may learn dataset-specific artifacts instead of manipulation evidence.
- Compression, scanning and lighting changes may cause false alarms.
- Unseen manipulation methods may reduce model performance.

Evaluation should include both manipulated and authentic documents with realistic image-quality variations.

## ◆ 6. Integration and System Testing

Individual components may work correctly while the complete system still fails.

The integrated system should be tested for:

- Successful document upload and validation.
- Correct processing of supported file types.
- Correct transfer of extracted fields to financial validation.
- Independent execution of visual screening.
- Correct integration of both branches.
- Accurate report generation.
- Handling of failed or incomplete component outputs.
- Secure document access and deletion.

### Proposed integration workflow

```mermaid
flowchart TD
    A["Upload Test Document"] --> B["Document Processing"]
    B --> C["Extraction Branch"]
    B --> D["Tampering Branch"]

    C --> E["Financial Validation"]
    E --> F["Findings Integration"]
    D --> F

    F --> G["Report Generation"]
    G --> H["Verify Expected Output"]
```

## ◆ 7. Security and Reliability Testing

The system may process confidential financial documents. Security testing is therefore essential.

| Test area | What to verify |
|---|---|
| File validation | Reject unsupported or invalid files |
| Access control | Prevent unauthorized document access |
| Data protection | Protect documents during storage and transfer |
| File deletion | Confirm deletion according to retention policy |
| Error handling | Avoid exposing sensitive information in error messages |
| Reliability | Handle processing failures safely |
| Resource limits | Prevent excessively large uploads from exhausting resources |

## ◆ 8. Dataset Splitting and Leakage Prevention

Evaluation data must be separated from training and development data.

Proposed principles:

- Keep evaluation documents separate from training data.
- Avoid placing duplicate or near-duplicate documents across splits.
- Where possible, separate documents by vendor or template.
- Prevent manipulated versions of the same original document from appearing across training and test sets.
- Keep a final test set untouched during model selection.

A random split alone may produce misleading results when similar document templates appear in multiple splits.

## ◆ 9. Proposed Acceptance Criteria

The following are suggested project targets, not measured results or industry guarantees.

| Component | Proposed acceptance criterion |
|---|---|
| Document extraction | Meet predefined field-level accuracy targets |
| Financial validation | Correctly detect all defined rule-based test cases |
| Tampering screening | Meet predefined precision and recall targets on the selected evaluation dataset |
| Region localization | Evaluate only where ground-truth region annotations exist |
| Integration | Produce a complete report for supported test scenarios |
| Security | Pass defined access-control and file-handling tests |
| Reliability | Handle component failures without producing misleading reports |

Numeric thresholds should be finalized after dataset inspection and baseline evaluation. Setting arbitrary targets now would create false confidence.

## ◆ 10. Reporting Evaluation Results

The final evaluation report should include:

- Dataset name, version and license.
- Number of documents and manipulation categories.
- Data split methodology.
- Model and software versions.
- Evaluation metrics and results.
- Error analysis and failure examples.
- Limitations and possible sources of bias.
- Comparison against baseline approaches.

Results should clearly distinguish between measured performance and assumptions.

## ◆ 11. Phase Summary

This phase defines a proposed evaluation framework for:

- Document information extraction.
- Financial consistency validation.
- Visual tampering screening.
- System integration, security and reliability.

**Current status:** Evaluation strategy proposed. No experiments, benchmarks or acceptance tests have been executed.

**Next phase:** Phase 8 — Infrastructure & Deployment Blueprint.

---

**Copyright © 2026 Syed Hassan Raza. All Rights Reserved.**

Original documentation and system-design materials may not be reproduced, modified, redistributed or commercially used without prior written permission. Third-party research, datasets, models and tools remain subject to their respective licenses.
