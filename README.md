**AI Assistance Declaration:** ChatGPT (GPT-6.2), December 9, 2026, assisted with documentation structure, wording, formatting and local Markdown preview. Actual requests and key responses are recorded in the AI Prompt Appendix. No analysis calculations were performed. Student review and confirmation remain outstanding; this statement does not certify personal verification.

# Pharmacy Workload Documentation

## Overview
This proposed R project describes daily inpatient pharmacy workload using fictional operational records. Its purpose is to make the analysis workflow understandable and reproducible. No patient identifiers or real hospital records are used.

## Installation
- Install R from [CRAN](https://cran.r-project.org/).
- Use RStudio or Posit Cloud to open the R Markdown document.
- The proposed script uses base R; the documentation requires the `rmarkdown` package for HTML knitting.

## Project files
- [analysis_documentation.Rmd](analysis_documentation.Rmd): purpose, inputs, outputs and example syntax.
- [Reflection.md](Reflection.md): reflection draft.
- [AI_Prompt_Appendix.md](AI_Prompt_Appendix.md): AI assistance and validation record.

## Example usage
The example below illustrates how a reader could inspect the structure of an R data frame named `workload`. It is an example of code formatting, not a completed analysis.

```r
str(workload)
```

## Inputs and outputs
The proposed input is a synthetic daily workload table with `date`, `shift` and `orders_reviewed` fields. The intended output is a documented workload summary by shift. No observed results or calculated values are claimed.

## License
Educational coursework; no public redistribution license has been selected.

## AI Assistance Disclosure
ChatGPT (GPT-6.2, December 9, 2026) assisted with drafting and formatting. The actual request was to prepare the Markdown Buddy assignment and its submission files. Refinements include clearer headings, a distinct inputs/outputs section, a syntax-highlighted example and explicit separation of proposed and completed work. Local Markdown rendering was checked with Pandoc during earlier preparation. Student review, live GitHub visual preview and RStudio knitting are not yet verified.
