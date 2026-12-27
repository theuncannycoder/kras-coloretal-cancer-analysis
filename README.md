# kras-coloretal-cancer-analysis
Exploratory bioinformatics analysis of KRAS alterations and overall-survival patterns in colorectal cancer using cBioPortal.
# KRAS Alterations in Colorectal Cancer

### A Bioinformatics Mini-Project

## Project Overview

This project explores KRAS alterations and overall-survival patterns in a publicly available colorectal cancer cohort using cBioPortal, a web-based platform for cancer genomic data exploration.

The aim was to examine the frequency of KRAS alterations and compare survival outcomes between samples classified as KRAS-altered and KRAS-unaffected.

## Research Questions

- How frequently are KRAS alterations reported in the selected colorectal cancer cohort?
- Do KRAS-altered and KRAS-unaffected groups show different overall-survival patterns?

## Dataset

- **Study:** Colorectal Adenocarcinoma (TCGA, PanCancer Atlas)
- **Data portal:** cBioPortal for Cancer Genomics
- **Total samples:** 594
- **KRAS-altered samples:** 222
- **KRAS-unaffected samples:** 372

## Tools and Resources

- cBioPortal — genomic data exploration and survival analysis
- PubMed — scientific literature review
- Spreadsheet software — organisation and presentation of results

## Methodology

1. Selected the TCGA Colorectal Adenocarcinoma PanCancer Atlas study in cBioPortal.
2. Queried KRAS and examined the reported alteration frequency.
3. Calculated the percentage of samples with reported KRAS alterations.
4. Compared overall-survival curves between KRAS-altered and KRAS-unaffected groups.
5. Examined the log-rank p-value, hazard ratio, confidence interval and median overall survival where available.
6. Interpreted the findings while considering missing survival information and study limitations.

## Key Findings

### KRAS Alteration Frequency

KRAS alterations were reported in 222 of 594 samples, corresponding to approximately **37.4%**.

### Overall Survival

The survival analysis included 590 patients:

| Measurement | KRAS-altered | KRAS-unaffected |
|---|---:|---:|
| Cases | 221 | 369 |
| Events | 46 | 74 |
| Median overall survival | Not reached | 65.85 months |

The log-rank p-value was **0.632**. The hazard ratio for the KRAS-unaffected group relative to the KRAS-altered group was **0.914 (95% CI: 0.635–1.317)**.

No statistically significant difference in overall-survival patterns was detected in this comparison.

## Limitations

- This is an exploratory analysis of one public cancer cohort.
- The survival analysis included fewer cases than the original cohort.
- The results do not establish causation or account for every potential clinical confounder.
- cBioPortal displayed a temporary service limitation during the analysis. Individual variant annotations require independent verification.
- These findings should not be interpreted as a clinical prediction or generalised to every colorectal cancer patient.

## Learning Outcomes

This project provided practical exposure to cancer genomic data exploration, mutation-frequency calculations, Kaplan–Meier survival curves, hazard ratios, confidence intervals and interpretation of statistical findings.

## References

- cBioPortal for Cancer Genomics: https://www.cbioportal.org/
- TCGA Colorectal Adenocarcinoma (PanCancer Atlas) study, accessed through cBioPortal.
- Relevant peer-reviewed publications to be added after literature review.

## Disclaimer

This project is for educational purposes and does not provide clinical advice or a validated prognostic test.

