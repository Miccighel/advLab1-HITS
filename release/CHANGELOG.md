# Changelog

## Version 1.1

- Organized the seven binary matrices, seven ordinal matrices, seven ordinal record files, and five TREC files into separate data directories.
- Preserved the original serialized results and regenerated the model metadata CSV from the source JSON.
- Added a standalone notebook and a dependency list to reproduce Figures 2 and 3 of the paper.
- Added documentation, citation metadata, a source manifest, and SHA256 checksums.

All 28 files from version 1.0 are represented. Scientific values, model identifiers, question identifiers, missing values, and repeated records are unchanged. The 26 scientific CSV files match version 1.0 after normalization of line endings. The serialized results and regenerated model metadata CSV match version 1.0 byte for byte. The binary analysis reproduces all 28 reported Spearman coefficients at the precision printed in the paper.

## Version 1.0

Released 28 files associated with the ECIR 2026 paper: the binary and ordinal data, the TREC evaluation data, the model metadata CSV, and the serialized results.
