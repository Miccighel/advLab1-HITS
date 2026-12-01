# Analyzing AI Evaluation Benchmarks Through Information Retrieval and Network Science

This release contains the data and supporting material associated with the paper **“Analyzing AI Evaluation Benchmarks Through Information Retrieval and Network Science”**, published at ECIR 2026.

## Study Overview

The study investigates the structure of large language model (LLM) evaluation benchmarks using methods from information retrieval and network science. We apply Kleinberg’s HITS algorithm to a weighted bipartite graph connecting models and questions.

Model hubness measures the tendency of a model to perform well on easy questions. Question hubness measures the ability of a question to discriminate between more and less effective models. We compare these measures with model effectiveness and question ease, computed as the mean correctness across questions and models, respectively. The analysis investigates how subsets of questions influence model rankings.

- Paper: https://doi.org/10.1007/978-3-032-21300-6_25
- Dataset: https://doi.org/10.17605/OSF.IO/X2H6A

## Dataset Structure

`Data/` contains the binary matrices used in the paper, model metadata, and supplementary ordinal and TREC data. `Results/` contains the original serialized analysis results. `Code/` contains a notebook for reproducing Figures 2 and 3 and its software dependencies.

## Binary Effectiveness Matrices

`Data/Binary/` contains the seven matrices used in the paper. Each CSV has one row per model and one column per question. The first column, `model`, identifies the model. Values are 1 for a correct answer and 0 for an incorrect answer.

| Benchmark | File | Models | Questions |
|---|---|---:|---:|
| ARC-C | arcc.csv | 34 | 2,566 |
| CRASS | crass.csv | 34 | 273 |
| HellaSwag | hellaswag.csv | 34 | 15,011 |
| MMLU | mmlu.csv | 34 | 18,955 |
| OpenBookQA | openbookqa.csv | 34 | 1,487 |
| RACE | race.csv | 34 | 11,938 |
| SciQ | sciq.csv | 34 | 2,996 |
| Total | | 34 distinct models | 53,226 |

The matrices contain 1,809,684 correctness values, with no missing entries. Question identifiers are specific to each benchmark. The release contains evaluation outcomes, not the original question texts, answer options, or model weights.

`Data/models_list.csv` contains the fields `model` and `params_billions`. It reports parameter counts for 33 models. The identifier `gpt4omini` (GPT-4o mini) is present in the binary matrices but has no parameter count in the source metadata. Together, the CSV and this additional model identify the full pool of 34 models. The parameter counts are retained as recorded in the study.

## Supplementary Ordinal Data

`Data/Ordinal/Matrices/` contains seven matrices of ordinal values (0 to 3) from additional experiments. `Data/Ordinal/Records/` contains their corresponding records with the fields `model`, `dataset`, `question_id`, and `answer_index`, plus the original CSV index. The matrices were obtained by pivoting the records by model and question identifier.

These experiments use 40 models, of which 33 also occur in the binary matrices. The question identifier sets match the binary matrices within each benchmark. The two model pools are not identical.

## Known Data Characteristics

The original missing values are preserved: 1,957 in MMLU and 6,236 in RACE, all for `falcon-7b-instruct`. RACE contains 79 repeated records with identical values for the same model and question. The original HellaSwag record field `dataset` uses the identifier `hella`. These features are retained rather than replaced or imputed. The ordinal values should not be interpreted as binary correctness or probabilities.

## Supplementary TREC Data

`Data/TREC/` contains the original Average Precision (AP) matrix (`TREC.csv`) for 129 systems and 50 topics, with topics 401 to 450, and three derived matrices:

- `TREC_median.csv`: 1 when the score is at least the topic median, otherwise 0.
- `TREC_q3.csv`: 1 when the score is at least the topic third quartile, otherwise 0.
- `TREC_quartiles.csv`: four quartile categories encoded as 0, 1/3, 2/3, and 1.

`cluster_labels.csv` contains 50 cluster labels in the original topic column order, using a positional index starting at 0. The value -1 denotes DBSCAN noise.

The ordinal and TREC materials are supplementary. They are not inputs to the reproduction notebook for Figures 2 and 3.

## Results

`Results/all_data.pkl` preserves the serialized results from the original analysis. The source notebook stores model effectiveness, question ease, hubness and authority scores, model size bins, and question clustering data for each benchmark in this bundle. The reproduction notebook does not require the pickle. Only deserialize pickle files from trusted sources.

## Using the Dataset

Start with `Data/Binary/` to analyze the evaluation outcomes used in the paper. Within each benchmark, use the model identifiers and question column names to identify observations. Question identifiers are local to each benchmark. Use `Data/models_list.csv` to associate models with their recorded parameter counts; an absent count is not zero.

The supplementary ordinal data use a different model pool. Keep the binary and ordinal representations distinct, and account for the documented missing values and repeated records when using the ordinal data. Refer to the original benchmark sources cited in the paper if the question texts or other original resources are needed.

## Reproducing the Analyses

The notebook `Code/HITS-Benchmark-Analysis.ipynb` reproduces the numerical results of Figures 2 and 3 directly from the binary matrices and model metadata. It retains the original HITS normalization and DBSCAN parameters, using rectangular matrix products to reduce memory requirements.

The dependencies are listed in `Code/requirements.txt`. From the release root, use an environment with Python 3.13:

```bash
python -m pip install -r Code/requirements.txt
jupyter lab
```

Open the notebook and run all cells. The notebook checks the seven matrices and compares all 28 Spearman correlation coefficients against the values printed in the paper. It redraws both figures. The layout differs from the published figures, and the model with unknown size is displayed in gray. No model inference, external data downloads, or pickle loading are needed.

This notebook reproduces the analysis of the supplied evaluation outcomes. It does not regenerate the original model responses or the supplementary experiments.

## Provenance and Integrity

`source_manifest.json` records the origin, operation, size, and SHA256 checksum of each data, code, and documentation file. The scientific data are copied from the original Git source, and the model metadata CSV is generated from the source JSON. The scientific values have not been changed.

To verify the distribution from its root:

```bash
shasum -a 256 -c SHA256SUMS
```

See `CHANGELOG.md` for release changes and `RIGHTS.md` for information on reuse.

## Reuse

The evaluation outputs, analysis code and supporting documentation are provided for research and reproducibility. Cite the associated study and document any additional processing, filtering or transformations when reusing the materials. The original benchmark resources, model weights and external software retain their respective rights and terms. See `RIGHTS.md`.

## Citation

Simeoni, G., Soprano, M., Lunardi, R., Roitero, K., & Mizzaro, S. (2026). Analyzing AI Evaluation Benchmarks Through Information Retrieval and Network Science. In R. Campos et al. (Eds.), *Advances in Information Retrieval: 48th European Conference on Information Retrieval, ECIR 2026, Delft, The Netherlands, March 29–April 2, 2026, Proceedings, Part II* (Lecture Notes in Computer Science, vol. 16484, pp. 349–359). Springer, Cham. https://doi.org/10.1007/978-3-032-21300-6_25

When using the dataset, cite the paper and include the dataset DOI: https://doi.org/10.17605/OSF.IO/X2H6A. Machine readable citation metadata are provided in `CITATION.cff`.

## Contact

For questions about the study or the dataset, contact:

- simeoni.gaia@spes.uniud.it
- michael.soprano@uniud.it
