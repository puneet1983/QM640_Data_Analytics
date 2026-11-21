# System workflow: NSE financial research

The project
collects NSE financial-result filings, extracts company-quarter financial
facts, investigates next-quarter profit-after-tax (PAT) growth, and evaluates
forecasting models. It is a research pipeline, not a live forecasting service.
Most executable logic is embedded in the notebooks; there are no tracked
standalone Python source files in this checkout.

For visual architecture, acquisition and analytical workflow diagrams, see
the [workflow diagrams](workflow_diagram.md).

Outputs, sample sizes and results depend on the input files and a fresh run.
Notebook names, saved figures and historical results do not prove that the
requested period or all companies are covered.

## 1. Workflow at a glance

```text
Nifty 500 snapshot + NSE filing metadata
                 |
                 v
Nifty500 end-to-end acquisition notebook
  -> screened download manifest -> XBRL -> parsed contexts -> quarterly panel
                 |
                 v
Nifty500_Standalone_Quarterly_Available.csv
                 |
                 v
01: prepare data, explore and test statistical associations
  -> statistical_outputs/ + prepared CSV + handoff manifest
                 |
                 v
02: fit and select models using training and validation periods
  -> model_outputs/ + frozen selection manifest
                 |
                 v
03: refit frozen configurations and score the reserved test periods
  -> final_evaluation_outputs/ and RQ1-RQ4 evidence
```

### Notebook inventory

| Notebook | Responsibility | Main handoff |
| --- | --- | --- |
| [Nifty500_End_to_End_2022Q1_2025Q4_Runtime_Manifest.ipynb](../notebooks/Nifty500_End_to_End_2022Q1_2025Q4_Runtime_Manifest.ipynb) | Main acquisition: identity matching, metadata, downloading, XBRL parsing and panel creation. | `Nifty500_Standalone_Quarterly_Available.csv` and acquisition audit files. |
| [01_Data_Preparation_and_Statistical_Tests.ipynb](../notebooks/01_Data_Preparation_and_Statistical_Tests.ipynb) | Data quality, features, EDA, statistical tests and split definitions. | `statistical_outputs/`. |
| [02_Model_Training_and_Validation.ipynb](../notebooks/02_Model_Training_and_Validation.ipynb) | Model experiments, validation, diagnostics and selection freeze. | `model_outputs/`. |
| [03_Final_Model_Evaluation_and_Research_Questions.ipynb](../notebooks/03_Final_Model_Evaluation_and_Research_Questions.ipynb) | Refits frozen models and reports held-out results. | `final_evaluation_outputs/`. |

Run the three analytical notebooks **01 -> 02 -> 03**, against the same
prepared dataset. The final test must not be used to revise model choices.

### Detailed input and output inventory

The paths below are the notebook defaults, not paths that must already exist
in the repository. Colab uses Linux-style paths such as `/content/...`;
relative paths are relative to the notebook's working directory. Generated
output folders and files appear only after the relevant cells run successfully.
Some reports are conditional on data availability or selected options.

#### 1. Nifty 500 acquisition notebook

**File:** [Nifty500_End_to_End_2022Q1_2025Q4_Runtime_Manifest.ipynb](../notebooks/Nifty500_End_to_End_2022Q1_2025Q4_Runtime_Manifest.ipynb)

**Inputs required:**

| Input | Supplied or created by | How it is used |
| --- | --- | --- |
| Official Nifty 500 constituent CSV | User uploads one file; the tracked [ind_nifty500list.csv](../notebooks/nifty_input_data/ind_nifty500list.csv) is an example, not automatically loaded. | Identifies companies and their current industry labels. |
| NSE financial-result metadata CSV exports | User uploads exports when prompted with the default `METADATA_SOURCE = "upload"`; examples are in [nifty_input_data](../notebooks/nifty_input_data/). | Supplies company identities, reporting periods and XBRL links. |
| NSE XBRL XML filings | The notebook downloads selected URLs from the metadata, or reuses valid previously downloaded files. | **Reads XML** for financial facts and context. Example: `/content/nifty500_financial_research/xml/INDAS_103218_1050637_09022024080238_7b0b19ff4aa27c92.xml`, as named in the bundled results ZIP. |

**Files and folders created:** the notebook creates the root
`/content/nifty500_financial_research/`. The following paths are relative to
that root:

| Created path | Contents / purpose | Used by |
| --- | --- | --- |
| `nifty500_original_download.csv`, `nifty500_constituent_snapshot.csv` | Uploaded snapshot and normalized company list. | This notebook's identity matching and panel construction. |
| `manifest_input_combined.csv`, `Nifty500_Download_Manifest_2022_2025.csv` | Combined metadata and selected filing links. | This notebook's download and extraction stages. |
| `identity_conflicts_review.csv`, `invalid_manifest_urls.csv`, `companies_missing_from_manifest.csv`, `manifest_quarter_coverage.csv`, `missing_company_quarters.csv` | Identity, link and coverage audit reports. | User review. |
| `xml/` and `download_log.csv` | Downloaded XML files and per-file download status. Only a representative XML is shown in the input table above. | This notebook's parser and audit review. |
| `extracted/all_extracted_contexts.csv`, `extracted/extraction_issues.csv`, `extracted/filing_summary.csv`, `extracted/extraction_errors.csv` | Parsed financial contexts, quality issues, filing summaries and parsing failures. | This notebook's panel builder and user review. |
| `metadata/` | Metadata query/cache files and logs, **only when automatic metadata retrieval is attempted**. | This notebook's resumable metadata lookup and user review. |
| `Nifty500_Standalone_Quarterly_Available.csv` | Accepted available company-quarter panel. | **Notebook 01 input.** |
| `Nifty500_Complete_Quarterly_Panel.csv`, `Nifty500_Company_Coverage.csv`, `duplicate_company_quarters_review.csv` | Complete-panel subset, coverage and duplicate review. | User review; not required by Notebook 01. |

The final export cell also creates `/content/Nifty500_Financial_Results.zip`
with the default root. If `ROOT` changes, the ZIP is created in its parent.

#### 2. Notebook 01: preparation and statistical tests

**File:** [01_Data_Preparation_and_Statistical_Tests.ipynb](../notebooks/01_Data_Preparation_and_Statistical_Tests.ipynb)

**Input required:** `Nifty500_Standalone_Quarterly_Available.csv`, created by
the main acquisition notebook or extracted from the bundled
[results ZIP](../notebooks/output/Nifty500_Financial_Results.zip). Put it at
`/content/Nifty500_Standalone_Quarterly_Available.csv`, or at
`outputs/nifty500_analysis/Nifty500_Standalone_Quarterly_Available.csv`
relative to the working directory. This notebook reads the **CSV**, not XML.

**Files and folders created:** `statistical_outputs/` is created next to the
input CSV. Paths below are relative to that folder.

| Created path | Contents / purpose | Used by |
| --- | --- | --- |
| `prepared_company_quarters.csv`, `handoff_manifest.json` | Prepared panel and checksum/split/target metadata. | **Notebook 02 and Notebook 03.** |
| `provenance.json`, `source_data_dictionary.csv`, `derived_data_dictionary.csv`, `cleaning_audit.csv`, `excluded_rows.csv`, `split_manifest.csv` | Input provenance, field definitions, data quality and split audit. | Notebook handoff verification and user review. |
| `industry_summary.csv`, `sample_size_planning.csv`, `figure1_missingness.png` through `figure5_correlation.png` | Descriptive tables, planning and exploratory charts. | User review. |
| `target_sensitivity/development_target_definitions.csv`, `target_sensitivity/development_target_by_PAT_regime.csv` | Development-only target and current-PAT sensitivity summaries. | User review. |
| `feature_target_eda/` | Correlation and quantile-profile CSVs, interaction-grid CSV and associated PNG charts. | User review; individual plots depend on usable features. |
| `statistical_tests/` | RQ1-RQ4 statistical tables, regression diagnostics, VIF, findings and diagnostic chart. | User review of statistical evidence. |
| `expanded_statistical_analysis/feature_eligibility_inventory.csv` and exploratory test CSVs | Feature eligibility, additional feature tests and interaction tests. | The eligibility inventory is a **Notebook 02 input**; tests are for user review. |

The optional export cell creates `statistical_outputs.zip` in the working
directory, subject to the location caveat in section B5 below.

#### 3. Notebook 02: training and validation

**File:** [02_Model_Training_and_Validation.ipynb](../notebooks/02_Model_Training_and_Validation.ipynb)

**Inputs required:**

| Input | Created by | How it is used |
| --- | --- | --- |
| `statistical_outputs/prepared_company_quarters.csv` and `statistical_outputs/handoff_manifest.json` | Notebook 01. | Supplies the prepared data, target/split definitions and hash for integrity verification. |
| `statistical_outputs/expanded_statistical_analysis/feature_eligibility_inventory.csv` | Notebook 01. | Required feature-audit handoff. |
| `statistical_outputs.zip` | Notebook 01's optional export cell. | Optional alternative to placing the complete `statistical_outputs/` directory beside the working directory; Notebook 02's first cell extracts it. |

**Files and folders created:** `model_outputs/` is created alongside the
located `statistical_outputs/` folder. Paths below are relative to
`model_outputs/`.

| Created path | Contents / purpose | Used by |
| --- | --- | --- |
| `selection_manifest.json` | Frozen primary and comparator configurations, feature sets, split quarters, source hash and threshold. | **Notebook 03 input.** |
| `validation_trials.csv`, `validation_predictions.csv`, `model_comparison_summary.csv`, `split_summary.csv` | Validation scores, predictions, comparisons and split summary. | Selection and user review. |
| `training_feature_eligibility.csv`, `qoq_feature_eligibility.csv`, `seasonality_feature_eligibility.csv`, `seasonality_validation_comparison.csv` | Feature eligibility and seasonal comparison. | Selection audit and user review. |
| `data_splits/` | Training, validation and reserved test CSVs. | Inspection/audit; do not inspect the reserved test for selection. |
| `model_experiments/` | Per-model trials, predictions, best-by-feature-set tables, manifests and fitted pipeline files. | Development review; Notebook 03 refits the frozen configurations. |
| `walk_forward_baseline_predictions.csv`, `walk_forward_baseline_by_quarter.csv`, `walk_forward_baseline_summary.csv` | Development-only expanding-origin baseline checks. | User review. |
| `validation_diagnostics/`, `learning_curve_diagnostics/`, `expanded_tuning_diagnostics/`, `robust_pat_experiments/` | Error breakdowns, learning curves, tuning comparisons and restricted-PAT diagnostics. | User review; some output depends on data sufficiency. |
| `banking_feature_eligibility.csv`, `banking_validation_trials.csv` | Optional Financial Services feature and validation reports when the relevant conditions are met. | User review and optional Notebook 03 sector comparison. |

The optional final export cell creates `model_outputs.zip` in the working
directory, for transfer to Notebook 03.

#### 4. Notebook 03: final evaluation

**File:** [03_Final_Model_Evaluation_and_Research_Questions.ipynb](../notebooks/03_Final_Model_Evaluation_and_Research_Questions.ipynb)

**Inputs required:**

| Input | Created by | How it is used |
| --- | --- | --- |
| `statistical_outputs/prepared_company_quarters.csv` and `statistical_outputs/handoff_manifest.json` | Notebook 01. | Prepared data and checksum/split verification. |
| `model_outputs/selection_manifest.json` | Notebook 02. | Frozen model configurations, feature sets, splits and cohort threshold. |
| `model_outputs.zip` | Notebook 02's optional export cell. | Optional way to restore `model_outputs/`; the `statistical_outputs/` folder must be restored separately. |

The located `statistical_outputs/` and `model_outputs/` directories must
share a parent. **Files created** under the sibling
`final_evaluation_outputs/` directory include:

- `heldout_model_metrics.csv`, `heldout_predictions.csv` and
  `prediction_key_map.json`: frozen-model metrics, predictions and key mapping.
- `RQ1_baseline_comparison.csv`, `RQ2_permutation_importance.csv`,
  `RQ3_model_comparison.csv`, `RQ4_feature_set_comparison.csv` and
  `RQ_final_evidence_summary.csv`: research-question evidence.
- `seasonality_holdout_comparison.csv`,
  `minimum_current_PAT_secondary_comparison.csv`,
  `heldout_PAT_scale_sensitivity.csv` and `evaluation_provenance.json`:
  sensitivity analyses and run provenance.
- `banking_heldout_metrics.csv`: conditional Financial Services comparison,
  only when Notebook 02 selected it and test rows are available.

These are final reports for user interpretation, not inputs to a further
active notebook in this repository.

#### 5. Archived notebooks

Both [legacy analysis](../notebooks/backup/Nifty500_Statistical_Analysis.ipynb)
and [legacy analysis with tests](../notebooks/backup/Nifty500_Statistical_Analysis_With_Tests.ipynb)
read the same `Nifty500_Standalone_Quarterly_Available.csv` from the Colab
or local fallback locations used by Notebook 01. They create
`analysis_outputs/` next to that input, with cleaning reports, figures,
`test_metrics.csv`, `test_predictions.csv` and
`cleaned_features_and_targets.csv`. The tests variant additionally creates
`analysis_outputs/statistical_tests/`. These archived notebooks are not part
of the active handoff chain and may overwrite each other's output directory.

## 2. Inputs, environment and setup

1. Use Google Colab for the acquisition workflows, which import `google.colab`
   and may prompt for uploads or Google Drive access. Analytical notebooks also
   work in a compatible local Jupyter environment when the documented paths are
   supplied.
2. The analytical code uses Python, pandas, NumPy, SciPy, matplotlib,
   scikit-learn, joblib and IPython/Jupyter. Record the actual runtime and
   package versions when producing research results.
3. **Dependency caveat:** the tracked [requirements.txt](../requirements.txt)
   and [requirements-agent.txt](../requirements-agent.txt) reference
   `ai/requirements.txt`, which is not tracked on this `main` checkout.
   The documented `ai/` agent code, tests and README are also absent. Do not
   assume those files or the agent are available; provision the analytical
   dependencies in your environment separately.
4. For a fresh acquisition, prepare an official Nifty 500 constituent CSV and
   the necessary NSE financial-result metadata exports. The tracked
   [nifty_input_data](../notebooks/nifty_input_data/) folder contains example
   annual metadata CSVs and an index list; their presence does not make the
   notebook read them automatically.
5. To reuse an existing extract rather than reacquire it, the tracked
   [Nifty500_Financial_Results.zip](../notebooks/output/Nifty500_Financial_Results.zip)
   contains `Nifty500_Standalone_Quarterly_Available.csv`. Review its scope,
   provenance, quality and data-use terms before using or redistributing it.

The [pipeline.yaml](../configs/pipeline.yaml) describes an older
April 2022-December 2024 study configuration and Drive paths. The active
notebooks do **not** load it automatically. Set operational choices in each
notebook, and record them for the actual run.

## 3. Step A: acquire and build the company-quarter panel

**Notebook:** [Nifty500 end-to-end acquisition](../notebooks/Nifty500_End_to_End_2022Q1_2025Q4_Runtime_Manifest.ipynb).

### A1. Configure the run

1. Open the notebook in Colab. Its default root is
   `/content/nifty500_financial_research`; use a mounted Drive location if
   files must survive a runtime reset.
2. The configured acquisition and panel range is calendar **2022Q1-2025Q4**
   (16 quarters). `REQUIRED_FIELDS` defaults to `["PAT"]`. More required
   fields can be added if the research protocol requires them.
3. The code sets `USE_UPLOADED_INDEX = True`, so upload exactly one official
   index CSV when prompted. The notebook keeps both the original downloaded
   bytes and a normalized constituent snapshot. It uses a current snapshot,
   **not verified historical membership**.
4. The code defaults to `METADATA_SOURCE = "upload"` and
   `ADD_SOURCE_EXPORTS = False`. Supply the necessary NSE exports for the
   intended period, including Integrated Filing exports where applicable.
   The nearby prose describes other defaults; the assignments in the code
   determine what actually happens. `auto` or `nse` can attempt the legacy
   metadata endpoint, but access failures or partial results must not be
   treated as complete coverage.
5. The notebook defines `MAX_DOWNLOADS` and `PAUSE_SECONDS` at the top, but
   the download call currently passes `max_downloads=None` and
   `pause_seconds=2` directly. For a small pilot or another pace, change the
   **call arguments**, not just the top-level constants.

### A2. Discover and screen filings

The notebook normalizes index and metadata fields, matches filing identities
to the snapshot, screens standalone/non-cumulative quarterly candidates and
limits the configured quarter range. It rejects unsupported XBRL URLs and
reports ambiguous identities and company/quarter gaps. A metadata link is
only a candidate: it does not demonstrate that a usable filing was downloaded
or that the filing contains a valid quarter's facts.

Key outputs under the configured root include:

- `nifty500_constituent_snapshot.csv` and `manifest_input_combined.csv`.
- `Nifty500_Download_Manifest_2022_2025.csv`.
- `identity_conflicts_review.csv`, `invalid_manifest_urls.csv`,
  `companies_missing_from_manifest.csv`, `manifest_quarter_coverage.csv` and
  `missing_company_quarters.csv`.

### A3. Download and parse XBRL

The downloader writes XML to `xml/`, records attempt status in
`download_log.csv`, reuses validated cached XML and stops on access restriction
responses such as HTTP 401, 403 or 429. Use the source according to applicable
terms; a valid XML document does not guarantee complete accounting data.

The embedded parser interprets XBRL contexts, reporting periods, facts,
declared units and explicitly mapped financial tags. It records provenance
and quality issues, keeps banking-specific concepts distinct, and does not
automatically manufacture missing values or convert cumulative values into
quarterly values. Examples of outputs in `extracted/` are
`all_extracted_contexts.csv`, `filing_summary.csv`, `extraction_issues.csv`
and `extraction_errors.csv`. A tag or context flag is a screening aid, not
proof that every extracted amount is economically comparable.

### A4. Build and inspect the panel

The panel builder retains strict standalone quarter candidates whose context
dates match the manifest and whose company identity passes its screen. It
excludes all conflicting company-quarter candidates for review rather than
silently choosing a revision. It writes:

- `Nifty500_Standalone_Quarterly_Available.csv`: available accepted rows and
  the analytical input for Notebook 01. This panel can be unbalanced.
- `Nifty500_Complete_Quarterly_Panel.csv`: rows for companies with every
  configured quarter and nonmissing configured required fields.
- `Nifty500_Company_Coverage.csv` and
  `duplicate_company_quarters_review.csv`: coverage and conflicts to inspect.

The main notebook's default 16-quarter/PAT-only completeness rule is different
from the 11-quarter/multiple-field default described in
[methodology.md](methodology.md). These are not interchangeable. The notebook
also offers descriptive summaries and a downloadable ZIP of its output,
including XML and logs; check redistribution terms first.

## 4. Step B: prepare data and conduct statistical analysis

**Notebook:** [01 Data Preparation and Statistical Tests](../notebooks/01_Data_Preparation_and_Statistical_Tests.ipynb).

### B1. Load and audit

In Colab, place the canonical input at
`/content/Nifty500_Standalone_Quarterly_Available.csv`. The local fallback is
`outputs/nifty500_analysis/Nifty500_Standalone_Quarterly_Available.csv` relative
to the notebook's working directory; the parent must already exist. Outputs
are written to `statistical_outputs/` next to that input.

The notebook hashes the input, records runtime information and a data
dictionary, removes exact duplicate records, and quarantines ambiguous
company-period rows. It screens for standalone INR strict-quarter candidates
with 80-100-day durations and no reported dimensions. Missing predictors
remain missing; the notebook flags rather than automatically deletes outliers.
Inspect `cleaning_audit.csv`, `excluded_rows.csv`, the source tags and units.

### B2. Construct the target and features

For company `i` and calendar quarter `q`, the primary target is:

```text
target_growth_pct = 100 * (PAT[i,q+1] - PAT[i,q]) / abs(PAT[i,q])
```

The next and previous observations must be **exact adjacent calendar
quarters**, so a missing quarter is not treated as an adjacent one. The
primary target is unavailable when next-quarter PAT is missing or current PAT
is zero. Current and lagged PAT, revenue and EPS help form growth features;
the notebook also computes PAT margin, finance-cost-to-income and
expense-to-income ratios and a negative-base indicator. Ratios require valid
denominators. Calendar quarters are not labelled as Indian fiscal quarters.

Values near zero and sign changes can make percentage growth extreme or
difficult to interpret. Development-only sensitivity tables compare the
primary definition with bounded symmetric PAT change and positive-only log
growth, and report regimes defined using a training-derived 5th percentile
of nonzero absolute PAT. These are descriptive alternatives, not a replacement
for the primary target.

### B3. Explore and reserve periods

The notebook creates missingness and company-coverage charts, distribution and
outlier summaries, correlations, industry summaries, company-bootstrap
uncertainty and sample-size planning benchmarks. It sorts eligible target
quarters and assigns the last two to test, the previous two to validation and
all earlier quarters to training, requiring at least seven target quarters.
Actual dates and counts are exported to `split_manifest.csv`.

**Important holdout limitation:** some early descriptive cells, including
target distribution, industry summaries and the bootstrap, run on the full
`model` data *before* this split. They therefore display reserved-test target
information. Later feature-target EDA and statistical inference explicitly
use train plus validation. Avoid inspecting the early full-sample target
outputs before freezing decisions if a strictly untouched holdout is required;
the code does not enforce that separation for those early cells.

### B4. Investigate RQ1-RQ4 statistically

- **RQ1:** test the joint association of PAT, revenue, finance costs, basic
  EPS and other income with growth, controlling for industry and target quarter.
- **RQ2:** inspect the individual coefficients, company-clustered uncertainty
  and Holm-adjusted p-values; quarter and two-way clustering are sensitivity
  calculations.
- **RQ3:** inspect temporal and residual suitability diagnostics. These do
  **not** rank predictive models.
- **RQ4:** compare nested linear specifications on matched development rows
  using a company-clustered joint test for engineered features.

The notebook also produces development-only feature-target correlations,
quantile profiles, selected interaction grids and expanded exploratory tests.
The regression diagnostics include VIF, residual plots and a conventional
Breusch-Pagan reference. Associations and p-values are not causal conclusions
or proof of future forecast accuracy.

### B5. Export the handoff

Important paths under `statistical_outputs/`:

- `prepared_company_quarters.csv`: cleaned panel with split labels, current
  and next PAT, target and features. Rows without an eligible target are
  retained with a `no_target` label.
- `handoff_manifest.json`: input/prepared-data hashes, target rule, split
  quarters and counts.
- `statistical_tests/`, `feature_target_eda/`, `target_sensitivity/` and
  `expanded_statistical_analysis/`: diagnostic tables and figures.

The final Colab cell can package `statistical_outputs.zip`. Its directory
lookup expects `statistical_outputs/` in the working directory or
`/content/statistical_outputs/`; if the local fallback wrote it beside the
input under `outputs/nifty500_analysis/`, copy the complete folder to one of
those locations before using that export cell.

## 5. Step C: train, validate and freeze models

**Notebook:** [02 Model Training and Validation](../notebooks/02_Model_Training_and_Validation.ipynb).

1. Place `statistical_outputs/` beside the notebook's working directory or in
   `/content/`. The first cell can extract `statistical_outputs.zip` in the
   working directory. Do not mix handoffs from different runs.
2. The notebook verifies the prepared CSV's SHA-256 against Notebook 01's
   handoff manifest, checks split membership, and generates exact prior-quarter
   changes and same-quarter-last-year features from source values. Quarter
   sine/cosine encodings are also generated.
3. It builds reported-only, reported-plus-engineered and seasonal feature
   sets. Eligibility is checked on training data; numeric values are
   median-imputed and scaled inside model pipelines, and industry/quarter
   categories are encoded.
4. It independently evaluates historical-median and zero-growth baselines,
   linear regression, Ridge, Random Forest, Gradient Boosting, absolute-error
   Gradient Boosting and Huber regression. Configurations are scored on the
   validation period with MAE, RMSE and R².
5. The primary selection is the lowest validation MAE, with RMSE and key as
   tie-breakers. The notebook freezes the selected configuration and
   feature sets, plus comparison candidates, in `selection_manifest.json`.
   It does not choose the primary model using final-test scores.
6. Additional development diagnostics include expanding-origin baseline
   checks, errors by quarter and industry, learning curves, expanding-window
   tuning comparisons, and a minimum-current-PAT sensitivity cohort. The
   extra tuning and restricted-population experiments are diagnostics, not
   automatic replacements for the primary selection.
7. An optional Financial Services-only Ridge comparison is saved when its
   data sufficiency conditions are met. The Financial Services category is
   broader than banks and should not be assumed to contain only banks.

Key outputs in `model_outputs/` include `validation_trials.csv`,
`validation_predictions.csv`, `model_comparison_summary.csv`, training
feature eligibility reports, per-model experiment folders, walk-forward
baseline tables and `selection_manifest.json`. Run the final export cell for
`model_outputs.zip` when transferring the handoff to another Colab session.
The output includes reserved-test rows in a split CSV; they are not used in
the Notebook 02 model-selection procedure, but should be protected from
manual inspection during development.

## 6. Step D: evaluate frozen models and answer the research questions

**Notebook:** [03 Final Model Evaluation and Research Questions](../notebooks/03_Final_Model_Evaluation_and_Research_Questions.ipynb).

1. Make both complete `statistical_outputs/` and `model_outputs/` folders
   available under the same parent directory. Notebook 03 can extract
   `model_outputs.zip`; restore `statistical_outputs/` separately if needed.
2. The notebook verifies the prepared-data hash, feature configuration and
   frozen split labels against the manifests.
3. It refits the frozen candidate configurations on training plus validation,
   predicts the reserved test quarters and writes
   `heldout_model_metrics.csv`, `heldout_predictions.csv` and
   `prediction_key_map.json`. Test-set rankings are descriptive and must not
   replace the validation-selected primary model.
4. It creates the following evidence:

| Question or check | What the notebook does | Principal output |
| --- | --- | --- |
| RQ1: predictive usefulness | Compares the frozen primary forecast with historical median using paired company-block bootstrap MAE differences. | `RQ1_baseline_comparison.csv` |
| RQ2: model reliance | Calculates test-set permutation importance for the selected model; when the primary is historical median it uses a frozen nonconstant secondary model. | `RQ2_permutation_importance.csv` |
| RQ3: candidate models | Reports metrics and baseline comparisons for frozen candidates, including zero growth. | `RQ3_model_comparison.csv` |
| RQ4: engineered features | Compares reported-only versus engineered feature sets within the predeclared absolute-error Gradient Boosting family. | `RQ4_feature_set_comparison.csv` |
| Seasonal and sector checks | Reports a matched seasonal-feature comparison and, if selected and feasible, a Financial Services-only comparison. | `seasonality_holdout_comparison.csv`, optionally `banking_heldout_metrics.csv` |
| PAT sensitivity | Compares models on a training-defined minimum-PAT cohort and converts predicted growth back to next-quarter PAT for magnitude, symmetric error, direction and base-regime summaries. | `minimum_current_PAT_secondary_comparison.csv`, `heldout_PAT_scale_sensitivity.csv` |

`RQ_final_evidence_summary.csv` and `evaluation_provenance.json` summarize the
run. Company-block intervals are exploratory: a small number of held-out
quarters means they do not capture common time shocks well. Permutation
importance measures a model's reliance on a feature, not causation. The
implementation switches to a secondary importance model only when the primary
is **historical median**; a zero-growth winner is also constant, so its
importance requires special caution and separate review.

## 7. Legacy, support files and scope boundaries

- [Legacy statistical analysis](../notebooks/backup/Nifty500_Statistical_Analysis.ipynb)
  and [legacy analysis with tests](../notebooks/backup/Nifty500_Statistical_Analysis_With_Tests.ipynb)
  are archived combined workflows. They are references, not extra mandatory
  stages in the active 01-02-03 workflow.
- The [selected-filing download notebook](../notebooks/backup/Download_Selected_NSE_XML_2022_2024.ipynb)
  is also archived and is not part of the actual workflow.
- [data_dictionary.md](data_dictionary.md) describes key source fields and
  provenance. [data/README.md](../data/README.md) describes intended storage.
- The project README contains historical instructions for notebooks
  `02_extract_financials`, `03_validate_and_review_scope` and
  `04_build_research_panel`; those notebooks are not present in the current
  tracked notebook folder.
- [company_classification_agent.md](company_classification_agent.md) points to
  missing AI code. No tracked agent implementation is available to document
  or execute from this checkout.
- [tests/README.md](../tests/README.md) states that automated research tests
  are not bundled. Saved notebook outputs are not a substitute for a fresh,
  reproducible run.

## 8. Interpretation and operational checklist

Before reporting or using results:

1. Confirm actual company and quarter coverage, exclusion counts, currencies,
   XBRL tags, accounting units and industry classifications.
2. Verify filing publication/availability dates and restatements against the
   intended forecast origin. Quarter-end order alone does not establish that
   a financial result was known at prediction time.
3. Document current-index selection bias, missing filings, revisions,
   company identity changes, extreme denominators and comparability between
   financial and nonfinancial firms.
4. Preserve source files, input hashes, notebook settings, environment,
   selection manifest and output tables. Do not commit credentials.
5. Treat the two-quarter final holdout and company-only bootstrap as limited
   temporal evidence. Do not reselect models after examining test results;
   allocate a new untouched holdout if development continues.
6. Distinguish descriptive association, statistical inference, predictive
   performance and causal claims. None of these notebooks alone establishes
   a production-ready or causal decision system.
