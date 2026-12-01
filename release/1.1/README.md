# Analyzing AI Evaluation Benchmarks Through Information Retrieval and Network Science

This release contains the data and supporting material associated with the paper **“Analyzing AI Evaluation Benchmarks Through Information Retrieval and Network Science”**, published at ECIR 2026.

## Study Overview

The study investigates the structure of large language model (LLM) evaluation benchmarks using methods from information retrieval and network science. Following Section 3.1 of the paper, we apply an extended form of Kleinberg’s HITS algorithm to a fully connected, weighted bipartite graph of models and questions. The graph uses separate row and column centered effectiveness values as directed edge weights.

Model hubness measures the tendency of a model to perform well on easy questions. Question hubness captures the extent to which a question identifies generally effective models. These scores describe relationships within the evaluation matrix rather than absolute model quality or question difficulty. We compare these measures with model effectiveness and question ease, computed as the mean correctness across questions and models, respectively. The analysis investigates how subsets of questions influence model rankings.

- Paper: https://doi.org/10.1007/978-3-032-21300-6_25
- Dataset: https://doi.org/10.17605/OSF.IO/X2H6A

## Dataset Structure

`Data/` contains the binary matrices used in the paper, model metadata, and the ordinal and TREC evaluation data used in additional analyses. `Results/` contains the original serialized analysis results. `Code/` contains a notebook for reproducing Figures 2 and 3 and a list of software dependencies.

| Component | Files | Description |
| --- | ---: | --- |
| `Data/Binary/` | 7 | Binary effectiveness matrices |
| `Data/Ordinal/Matrices/` | 7 | Ordinal evaluation matrices |
| `Data/Ordinal/Records/` | 7 | Records underlying the ordinal matrices |
| `Data/TREC/` | 5 | Average precision, derived matrices and topic cluster labels |
| `Data/models_list.csv` | 1 | Model parameter counts |
| `Results/` | 1 | Serialized analysis results |
| `Code/` | 2 | Analysis notebook and dependencies |

The root directory contains this README, `CHANGELOG.md`, `CITATION.cff`, `RIGHTS.md`, `source_manifest.json` and `SHA256SUMS`. The complete distribution contains 36 files.

## Benchmarks

The seven multiple choice question answering benchmarks used in the binary and ordinal evaluations are listed below. References follow Section 3.2 of the associated paper.

| Benchmark | Name or task | Original reference |
| --- | --- | --- |
| ARC-C | AI2 Reasoning Challenge (Challenge subset) | Clark et al. (2018), *Think You Have Solved Question Answering? Try ARC, the AI2 Reasoning Challenge*. |
| CRASS | Counterfactual reasoning | Frohberg and Binder (2022), *CRASS: A Novel Data Set and Benchmark to Test Counterfactual Reasoning of Large Language Models*. |
| HellaSwag | Sentence completion | Zellers et al. (2019), *HellaSwag: Can a Machine Really Finish Your Sentence?* |
| MMLU | Massive Multitask Language Understanding | Hendrycks et al. (2020), *Measuring Massive Multitask Language Understanding*. |
| OpenBookQA | Open book question answering | Mihaylov et al. (2018), *Can a Suit of Armor Conduct Electricity? A New Dataset for Open Book Question Answering*. |
| RACE | Reading comprehension from examinations | Lai et al. (2017), *RACE: Large-scale ReAding Comprehension Dataset From Examinations*. |
| SciQ | Multiple choice science questions | Welbl et al. (2017), *Crowdsourcing Multiple Choice Science Questions*. |

## Binary Effectiveness Data

`Data/Binary/` contains the seven matrices used in the paper. Each CSV has one row per model and one column per question. The first column, `model`, identifies the model. Each remaining column is named using the recorded question identifier. Values are 1 when the selected answer is correct and 0 otherwise. The paper uses a pool of 34 LLMs of different sizes and architectures.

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


## Models

The binary evaluation includes 34 models and is the basis of the analyses presented in the paper. The ordinal evaluation includes 40 models and supports additional analyses. The two evaluations share 33 models, giving a total of 41 distinct model identifiers across the release. The table lists all identifiers exactly as recorded in the matrices. Parameter counts are taken from `Data/models_list.csv` (fields `model` and `params_billions`). N/A indicates that no count is recorded in this file, not that the model has zero parameters. No external estimates are used.

| Model identifier | Parameters (billions) | Binary | Ordinal |
| --- | ---: | :---: | :---: |
| `aya-expanse-32b` | 32 | Yes | Yes |
| `aya-expanse-8b` | 8 | Yes | Yes |
| `bloom-560m` | 0.5 | Yes | Yes |
| `bloom-7b1` | 7 | Yes | Yes |
| `DeepSeek-R1-Distill-Llama-70B` | N/A | No | Yes |
| `DeepSeek-R1-Distill-Llama-8B` | N/A | No | Yes |
| `DeepSeek-R1-Distill-Qwen-32B` | N/A | No | Yes |
| `EuroLLM-1.7B-Instruct` | 1.7 | Yes | Yes |
| `EuroLLM-9B-Instruct` | 9 | Yes | Yes |
| `falcon-7b-instruct` | 7 | Yes | Yes |
| `gemma-1.1-2b-it` | 2.51 | Yes | Yes |
| `gemma-1.1-7b-it` | 8.54 | Yes | Yes |
| `gemma-2-27b-it` | 27.2 | Yes | Yes |
| `gemma-2-2b-it` | 2 | Yes | Yes |
| `gemma-2-9b-it` | 9.24 | Yes | Yes |
| `gemma-3-12b-it` | N/A | No | Yes |
| `gemma-3-1b-it` | N/A | No | Yes |
| `gemma-3-27b-it` | N/A | No | Yes |
| `gemma-3-4b-it` | N/A | No | Yes |
| `gemma-7b-it` | 7 | Yes | Yes |
| `gpt4omini` | N/A | Yes | No |
| `Llama-3.1-Nemotron-70B-Instruct-HF` | 70 | Yes | Yes |
| `Llama-3.2-1B-Instruct` | 1 | Yes | Yes |
| `Meta-Llama-3-8B-Instruct` | 8 | Yes | Yes |
| `Meta-Llama-3.1-70B-Instruct` | 70 | Yes | Yes |
| `Meta-Llama-3.1-8B-Instruct` | 8 | Yes | Yes |
| `Ministral-8B-Instruct-2410` | 8 | Yes | Yes |
| `Mistral-7B-Instruct-v0.1` | 7 | Yes | Yes |
| `Mistral-Large-Instruct-2411` | 123 | Yes | Yes |
| `Mistral-Nemo-Base-2407` | 12 | Yes | Yes |
| `Mistral-Nemo-Instruct-2407` | 12 | Yes | Yes |
| `Mistral-Small-Instruct-2409` | 22 | Yes | Yes |
| `Mixtral-8x7B-Instruct-v0.1` | 46 | Yes | Yes |
| `Nemotron-Mini-4B-Instruct` | 4 | Yes | Yes |
| `Phi-3-mini-128k-instruct` | 3.8 | Yes | Yes |
| `Phi-3-mini-4k-instruct` | 3.8 | Yes | Yes |
| `Pixtral-12B-2409` | 12 | Yes | Yes |
| `Qwen2-VL-2B-Instruct` | 2 | Yes | Yes |
| `Qwen2.5-72B-Instruct` | 72.7 | Yes | Yes |
| `Qwen2.5-7B-Instruct` | 7.62 | Yes | Yes |
| `zephyr-7b-beta` | 7 | Yes | Yes |

The original analysis groups sizes in billions into intervals with boundaries 0, 5, 10, 15, 50, 100 and 150. The intervals include their upper boundary; the first also includes zero. Models without a recorded size are not assigned a size category. The labels `0-5B`, `6-10B`, `11-15B`, `16-50B`, `51-100B` and `101-150B` are display labels for these intervals; parameter counts need not be integers.

## Ordinal Evaluation Data

`Data/Ordinal/Matrices/` contains seven matrices of ordinal values (0 to 3) from experiments in which models were asked to order answer options. `Data/Ordinal/Records/` contains the corresponding long format CSV exports. The columns are:

| Field | Description |
| --- | --- |
| Unnamed first column | Original CSV row index, not a question identifier |
| `model` | Model identifier |
| `dataset` | Benchmark identifier as recorded in the source |
| `question_id` | Question identifier within the benchmark |
| `answer_index` | Recorded integer value from 0 to 3 for the answer ordering experiment |

The matrices have `model` as the first column and question identifiers as the remaining columns. They are obtained by pivoting the records by model and question identifier, using `answer_index` as the value and the arithmetic mean for repeated keys. The source analysis divides the matrix values by 3 before computing means and HITS scores. The available sources do not specify the exact mapping from each integer to a rank of the correct answer or to an answer option. Do not assume a direction of preference or interpret the values as calibrated probabilities.

These experiments use 40 models, of which 33 also occur in the binary matrices. The question identifier sets match the binary matrices within each benchmark. See the Models section for the complete membership of both pools and the available parameter counts. The original analysis compares binary and ordinal scores on their common model and question identifiers.

## Known Data Characteristics

The seven ordinal matrices contain 2,129,040 cells, of which 2,120,847 contain recorded values. The seven record files contain 2,120,926 rows, including repeated keys.

The original missing values are preserved: 1,957 in MMLU and 6,236 in RACE, all for `falcon-7b-instruct`. RACE contains 79 additional records beyond the first occurrence of each model and question key. Values agree within each repeated key. All seven ordinal matrices can be reconstructed from the long format records, including the original missing entries. The original HellaSwag record field `dataset` uses the identifier `hella`. These features are retained rather than replaced or imputed. Missing matrix cells correspond to absent model and question records, not incorrect answers. The original ordinal analysis excludes missing values when calculating row and column means and replaces nonfinite centered edge weights with zero before running HITS. The release retains the original missing entries.

## TREC Evaluation Data

`Data/TREC/` contains the original Average Precision (AP) matrix (`TREC.csv`) for 129 systems and 50 topics, with topics 401 to 450, and three derived matrices. The first column of `TREC.csv`, named `AP`, contains the original system identifiers. The remaining columns identify the topics. All entries are finite and between 0 and 1. The original lab analysis uses these data to investigate the effect of discretizing continuous effectiveness values. The exact TREC collection and run provenance are not established in the supplied sources.

All thresholds are computed separately for each topic across the 129 systems. The derived matrices retain the original system and topic identifiers and order:

- `TREC_median.csv`: 1 when the score is at least the topic median, otherwise 0.
- `TREC_q3.csv`: 1 when the score is at least the topic third quartile, otherwise 0.
- `TREC_quartiles.csv`: four categories based on the 25th, 50th and 75th percentiles. Values at or below the first quartile map to 0, values above the first and at or below the second map to 1/3, values above the second and at or below the third map to 2/3, and values above the third map to 1. The source uses pandas quantiles with linear interpolation and right closed intervals.

`cluster_labels.csv` contains 50 cluster labels in the original topic column order, using a positional index starting at 0. The labels are computed using DBSCAN on the topic mean AP and topic hubness obtained from the original continuous AP matrix, after standardizing both features. The parameters are `eps=0.3` and `min_samples=5`. The value -1 denotes DBSCAN noise. The recorded labels are 0, 1, 2 and 3 for 10, 20, 6 and 5 topics, respectively, and -1 for 9 topics. The labels are not independent cluster assignments for the three discretized matrices.

The published analysis uses the binary effectiveness matrices. The ordinal and TREC data support additional analyses and are not inputs to the reproduction notebook for Figures 2 and 3.

## Analysis Results

`Results/all_data.pkl` preserves the serialized results from the original analysis. The original notebook creates a dictionary keyed by the seven benchmark identifiers in the binary data table. Each benchmark entry contains the following fields:

| Key | Description | Alignment |
| --- | --- | --- |
| `dfMAP` | Model effectiveness (mean correctness) | 34 model rows |
| `dfAAP` | Question ease (mean correctness) | Question columns |
| `hubness_m` | Model hubness | 34 model rows |
| `authority_m` | Model authority | 34 model rows |
| `hubness_a` | Question hubness | Question columns |
| `authority_a` | Question authority | Question columns |
| `model_bins` | Model size categories | 34 model rows |
| `clustering_data` | pandas DataFrame of question features and cluster labels | Question columns |

The `clustering_data` columns are `aap`, `hubness_a`, `authority_a` and `cluster_label`. The labels are the original DBSCAN labels, with -1 denoting noise. Array positions follow the row or column order of the corresponding binary CSV, not a separately stored model or question identifier. The authority scores are included in the original results but are not used in the paper's reported hubness analyses. These field descriptions follow the serialization code and are not the result of deserializing the pickle. The reproduction notebook does not require the pickle. Only deserialize pickle files from trusted sources.

## Using the Dataset

Start with `Data/Binary/` to analyze the evaluation outcomes used in the paper. Within each benchmark, use the model identifiers and question column names to identify observations. Question identifiers are local to each benchmark. Use `Data/models_list.csv` to associate models with their recorded parameter counts; an absent count is not zero.

The ordinal data use a different model pool. Keep the binary and ordinal representations distinct, and account for the documented missing values and repeated records when using the ordinal data. Refer to the original benchmark sources cited in the paper if the question texts or other original resources are needed.

## HITS and Clustering Parameters

For a binary effectiveness matrix E with r model rows and n question columns, model effectiveness is the row mean and question ease is the column mean. The original implementation calls these quantities `dfMAP` and `dfAAP`, respectively. For binary correctness, they are proportions of correct answers rather than ranked retrieval metrics.

The model to question block B is E with each row mean subtracted. The question to model block C is the transpose of E with each column mean subtracted. The full adjacency matrix has blocks `[[0, B], [C, 0]]`, with zero blocks for edges within each node type. The row and column effects are removed separately, not by subtracting both means from the same block.

The implementation initializes the hub vector uniformly with L1 norm 1 and the authority vector with ones. Each iteration computes the unnormalized authority vector using the transpose of the adjacency matrix and the previous hub vector, then computes the unnormalized hub vector using the adjacency matrix and that authority vector. Each resulting vector is normalized by its L1 norm across all model and question nodes together. Iteration stops when both L1 differences from the previous vectors are at most `1e-7`. The reproduction notebook also sets a maximum of 100,000 iterations as a safeguard and raises an error if convergence is not reached. The resulting signed scores are not probabilities and are interpreted within their benchmark and node type.

The paper analysis clusters questions using their ease and hubness, standardized with `StandardScaler`. DBSCAN uses Euclidean distance and `min_samples=5` for every benchmark.

| Benchmark | DBSCAN eps |
| --- | ---: |
| ARC-C | 0.9 |
| CRASS | 1.5 |
| HellaSwag | 0.9 |
| MMLU | 0.35 |
| OpenBookQA | 0.9 |
| RACE | 0.35 |
| SciQ | 0.9 |

The analysis reports Spearman rank correlations for model effectiveness and hubness, question ease and hubness, and the latter relationship within each of two DBSCAN clusters. Noise points are included in the overall question correlation but excluded from the cluster correlations. The reproduction notebook matches the published numbering of the clusters rather than treating the numerical DBSCAN labels as an intrinsic ordering.

## Reproducing the Analyses

The notebook `Code/HITS-Benchmark-Analysis.ipynb` reproduces the numerical results of Figures 2 and 3 directly from the binary matrices and model metadata. It retains the original HITS normalization and DBSCAN parameters, using rectangular matrix products to reduce memory requirements.

The dependencies are listed in `Code/requirements.txt`. The listed dependency versions were tested with Python 3.13.5. From the release root, activate a Python 3.13 environment and run:

```bash
python -m pip install -r Code/requirements.txt
jupyter lab
```

Open the notebook and run all cells. The notebook checks the seven matrices and compares all 28 Spearman correlation coefficients against the values printed in the paper. It redraws both figures. The layout differs from the published figures, and the model with unknown size is displayed in gray. No model inference, external data downloads, or pickle loading are needed.

This notebook reproduces the published analysis of the supplied evaluation outcomes. It does not regenerate model responses or reproduce the additional ordinal and TREC analyses. The released data do not specify the exact model prompts, inference settings or benchmark revision identifiers needed to repeat the original evaluation.

## Provenance and Integrity

`source_manifest.json` records the origin, operation, size, and SHA256 checksum of each data, code, and documentation file. The scientific files originate from the [original study repository](https://github.com/g4ix/advLab1-HITS/tree/c146130481b4d357d7d7d216a2c071d1a5ae45dc). The binary matrices, ordinal matrices and records, TREC data and serialized results retain their original Git contents. The model metadata CSV is generated from the source `model_dimensions.json`. Scientific values, identifiers and recorded missing entries are unchanged.

To verify the distribution from its root:

```bash
shasum -a 256 -c SHA256SUMS
```

See `CHANGELOG.md` for release changes and `RIGHTS.md` for information on reuse.

## Reuse

The evaluation outputs, analysis code and supporting documentation are provided for research and reproducibility. Cite the associated study and document any additional processing, filtering or transformations when reusing the materials. The original benchmark resources, model weights and external software retain their respective rights and terms. See `RIGHTS.md`.

## Citation

Simeoni, G., Soprano, M., Lunardi, R., Roitero, K., & Mizzaro, S. (2026). Analyzing AI Evaluation Benchmarks Through Information Retrieval and Network Science. In R. Campos et al. (Eds.), *Advances in Information Retrieval: 48th European Conference on Information Retrieval, ECIR 2026, Delft, The Netherlands, March 29–April 2, 2026, Proceedings, Part II* (Lecture Notes in Computer Science, vol. 16484, pp. 349–359). Springer, Cham. https://doi.org/10.1007/978-3-032-21300-6_25

When using the dataset, cite the paper and the OSF dataset project (https://doi.org/10.17605/OSF.IO/X2H6A). Machine readable citation metadata are provided in `CITATION.cff`.

## Contact

For questions about the study or the dataset, contact:

- simeoni.gaia@spes.uniud.it
- michael.soprano@uniud.it
