# Changelog

## Version 1.1

- Organized the seven binary matrices, seven ordinal matrices, seven ordinal record files and five TREC files into separate data directories.
- Preserved the original serialized results and regenerated the model metadata CSV from the source JSON.
- Retained all 28 files from version 1.0 without changing scientific values, model identifiers, question identifiers, missing values or repeated records.
- Verified that the 26 scientific CSV files match version 1.0 after normalization of line endings and that the serialized results and model metadata CSV match byte for byte.
- Added a standalone notebook and a dependency list to reproduce Figures 2 and 3 of the paper.
- Verified all 28 reported Spearman correlation coefficients at the precision printed in the paper.
- Added documentation, citation metadata, a source manifest and SHA256 checksums.

## Version 1.0

- Released 28 files associated with the ECIR 2026 paper, including the binary and ordinal data, TREC evaluation data, model metadata CSV and serialized results.
