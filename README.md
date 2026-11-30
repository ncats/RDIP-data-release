# Rare Disease Informatics Platform (RDIP) — Data Releases

## Overview

The Rare Disease Informatics Platform (RDIP) integrates, harmonizes, and standardizes rare disease information from multiple biomedical knowledge resources to support research, data integration, and the Genetic and Rare Diseases (GARD) Information Center.

This repository provides versioned, downloadable RDIP-curated datasets to facilitate rare disease research, cross-resource interoperability, and data quality assessment.

**[Browse data releases](https://github.com/ncats/RDIP-data-release/releases)**

## Available Data

RDIP data releases cover the following areas. The availability and structure of individual tables may vary by release.

| Data category | Description |
| --- | --- |
| Rare disease list | Rare disease identifiers and associated disease information. |
| Disease labels | Disease names, alternative labels, and normalized labels. |
| Disease mappings | Cross-resource disease identifier mappings and mapping relationships. |
| Disease classifications | Disease classification and grouping information. |
| Gene associations | Reported disease–gene relationships. |
| Phenotypes | Disease-associated phenotypic features and available supporting annotations. |
| Onset | Disease onset information. |
| Inheritance | Disease inheritance information. |
| Inheritance qualifiers | Additional qualifiers associated with inheritance information. |

RDIP integrates information from resources including MONDO, Orphanet, OMIM, MedGen, the Human Phenotype Ontology (HPO), and HGNC. Consult each release's documentation for applicable sources, processing rules, and limitations.

## Release Types

| Release series | Tag format | Intended use |
| --- | --- | --- |
| General Research | `general-vYYYY-MM-DD` | General rare disease research and data integration. |
| GARD Team | `gard-vYYYY-MM-DD` | Data prepared for GARD-specific workflows. |

Preview releases use the `-preview` suffix and are intended for data quality assessment, schema review, and feedback. Preview data may change in subsequent releases and should not be treated as finalized.

Both release series are publicly downloadable when published. The GARD designation indicates intended use, not restricted access.

## Download and Use the Data

1. Visit the [Releases page](https://github.com/ncats/RDIP-data-release/releases).
2. Select the appropriate release type and version.
3. Expand **Assets** and download the desired TSV files and accompanying `README.md`, when available.
4. Review the release-specific documentation before using the data.

No GitHub account or access token is required to download public release assets. The automatically generated source code archives are not the published datasets.

### Access with Python

```python
import pandas as pd

# Replace with the exact tag and asset filename of a published release.
tag = "general-vYYYY-MM-DD"
filename = "rare_disease_list.tsv"
url = (
    "https://github.com/ncats/RDIP-data-release/releases/download/"
    f"{tag}/{filename}"
)

df = pd.read_csv(url, sep="\t", encoding="utf-8-sig", dtype=str, keep_default_na=False)
print(df.head())
```

TSV assets preserve the original UTF-8 source bytes (with or without BOM). Reading identifiers as strings helps preserve their original formatting.

## Data Documentation

Each documented release includes a release-specific README describing its datasets, schema, RDIP-derived fields, and relevant interpretation rules. Always use the documentation accompanying the version you download.

RDIP-derived fields may describe source provenance, mapping cardinality, shared labels, or disease–gene association cardinality. These fields support data integration and quality review, but do not independently establish clinical validity or biological causality.

## Research Use and Data Quality

Potential applications include cross-resource disease identifier harmonization, rare disease knowledge graph development, phenotype and gene association analysis, and identification of ambiguous mappings for further review.

The datasets reflect available source information and RDIP processing rules at the time of release. Source coverage, evidence, and mapping relationships may differ across resources. Missing information does not necessarily indicate the absence of a biological or clinical relationship. These datasets are not intended as a substitute for clinical judgment.

## Versioning and Reproducibility

- Use the full release tag and exact asset filenames in analyses.
- Retain the corresponding release-specific README and local copies or checksums of the data used.
- Do not assume that schemas or processing rules remain unchanged across releases.
- GitHub's **Latest** label is repository-wide; check the release prefix to identify the appropriate series.

## Feedback and Questions

Feedback on data quality, mappings, annotations, and documentation is welcome. Use the repository's [Issues page](https://github.com/ncats/RDIP-data-release/issues), if enabled, or the contact information provided in the release notes.

When reporting an issue, include the release tag, table name, relevant identifiers or column names, and a brief description of the observed and expected behavior. Do not include sensitive or patient-identifiable information.

## Citation and Data Use

When referencing these datasets, include the project name, release tag, repository URL, and access date. Follow any applicable repository license, release-specific terms, and original knowledge-resource attribution requirements. Public availability does not by itself establish unrestricted reuse rights.

## Related Resources

- [National Center for Advancing Translational Sciences (NCATS)](https://ncats.nih.gov/)
- [Genetic and Rare Diseases Information Center (GARD)](https://rarediseases.info.nih.gov/)
- [RDIP Data Releases](https://github.com/ncats/RDIP-data-release/releases)
