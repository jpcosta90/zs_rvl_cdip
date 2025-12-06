# ZS-RVL-CDIP (Zero-Shot RVL-CDIP)

## Overview

ZS-RVL-CDIP is a dataset configuration tailored for **Zero-Shot Document Image Classification (ZS-DIC)**. It utilizes the standard RVL-CDIP dataset images but organizes them into specific splits designed to evaluate Zero-Shot Learning (ZSL) and Generalized Zero-Shot Learning (GZSL) capabilities, as proposed in the CICA framework.

Unlike the original RVL-CDIP usage which is typically supervised, this dataset configuration defines specific "unseen" classes for testing, allowing researchers to benchmark models on their ability to generalize to new document types.

## Dataset Statistics

- **Total Documents**: ~3,200 (Subset of RVL-CDIP)
- **Total Classes**: 16
- **Source**: RVL-CDIP dataset.
- **Class Types**: Purpose-based (e.g., emails, letters, invoices).

## Key Features

- **Standard Benchmark**: Uses the widely recognized RVL-CDIP classes.
- **Zero-Shot Splits**: Implements the "Sequential Splits" proposed in the CICA paper, ensuring every class serves as an "unseen" class in at least one split.
- **Protocol Compatibility**: Structured to be compatible with the evaluation protocols used in LA-CDIP.

## Evaluation Protocols

The dataset supports two distinct protocols based on the CICA paper's methodology:

### 1. Zero-Shot Learning (ZSL)
*   **Definition**: Training is performed only on "seen" classes. Evaluation is performed strictly on "unseen" classes.
*   **Split Strategy**: The 16 classes are divided into 4 splits. In each split, 4 classes are designated as "unseen" (test) and the remaining 12 as "seen" (train). This ensures comprehensive coverage where every class is tested as unseen.

### 2. Generalized Zero-Shot Learning (GZSL)
*   **Definition**: Training is performed on "seen" classes. Evaluation is performed on a mix of "seen" and "unseen" classes, simulating a more realistic scenario where the model must distinguish between known and novel document types.
*   **Split Strategy**: Uses the same class divisions as ZSL, but the test set includes samples from both seen and unseen categories.

## Dataset Structure & Metadata

The dataset includes two key CSV files that define the structure and evaluation protocols:

### `splits.csv`
This file maps each document to its class and defines its assignment across the different splits.
*   **Columns**:
    *   `class_name`: The name of the document class.
    *   `class_number`: Numeric identifier for the class.
    *   `doc_path`: Relative path to the document image.
    *   `doc_id`: Unique filename of the document.
    *   `zsl_split`: The split assignment (0-3) for the Zero-Shot Learning protocol.
    *   `gzsl_split`: The split assignment (0-3) for the Generalized Zero-Shot Learning protocol.
    *   `subset`: Indicates if the file belongs to the original 'train' or 'val' subset.

### `protocol.csv`
This file defines the specific pairs used for evaluation (Visual Document Matching task) to ensure consistency.
*   **Columns**:
    *   `split_mode`: Indicates the protocol (`zsl_split` or `gzsl_split`).
    *   `split_number`: The specific split identifier.
    *   `file_a_name` / `file_b_name`: Filenames of the two documents being compared.
    *   `is_equal`: Binary label indicating if the documents belong to the same class (`1`) or not (`0`).

## Citation

If you use this dataset configuration, please refer to the paper:
*CICA: Content-Injected Contrastive Alignment for Zero-Shot Document Image Classification* (arXiv 2024).
