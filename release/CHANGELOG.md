# Changelog

## Curated distribution

- Organized the seven binary matrices, seven ordinal matrices, seven ordinal record files, and five TREC files into separate data directories.
- Preserved the original serialized results and regenerated the model metadata CSV from the source JSON.
- Added a standalone notebook and a dependency list to reproduce Figures 2 and 3 of the paper.
- Added documentation, citation metadata, a source manifest, and SHA256 checksums.

All 28 files in the original distribution are represented. Scientific values, model identifiers, question identifiers, missing values, and repeated records are unchanged. CSV line endings follow the original Git files rather than the previous OSF export. The binary analysis reproduces all 28 reported Spearman coefficients at the precision printed in the paper.

## Original distribution

The original OSF distribution contained 28 files: the binary and ordinal data, the supplementary TREC data, the model metadata CSV, and the serialized results.
