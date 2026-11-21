# NSE financial research: system workflow diagrams

These diagrams describe the notebook-based research workflow on `main`. They
show the implemented paths, handoffs and important limitations; they do not
represent a production service or a point-in-time validated forecasting system.
For exact inputs, output files, configuration and execution instructions, see
the [detailed system workflow and inventory](system_workflow.md).

## 1. End-to-end architecture

```mermaid
flowchart LR
    classDef source fill:#e8f1fb,stroke:#265b8f,color:#142d46,stroke-width:1px
    classDef process fill:#e8f5ee,stroke:#24744d,color:#153c29,stroke-width:1px
    classDef artifact fill:#f4f6f8,stroke:#5f6b78,color:#222f3a,stroke-width:1px
    classDef review fill:#fff3dc,stroke:#b06b13,color:#503307,stroke-width:1px
    classDef output fill:#eee9fa,stroke:#6f4ca0,color:#312049,stroke-width:1px

    subgraph S["External inputs and existing extract"]
        direction TB
        INDEX["Nifty 500 constituent CSV<br/>User uploads current snapshot"]:::source
        META["NSE financial-result metadata<br/>CSV uploads by default"]:::source
        SAMPLE["Existing research ZIP<br/>Optional prebuilt quarterly CSV"]:::source
    end

    subgraph A["Acquisition and panel construction"]
        direction TB
        ACQ["Nifty500 end-to-end notebook<br/>Screen filings, download and read XML,<br/>parse contexts and build panel"]:::process
        AUDIT["Download, extraction, identity,<br/>duplicate and coverage reports"]:::review
        PANEL[("Nifty500_Standalone_<br/>Quarterly_Available.csv")]:::artifact
        ACQ --> AUDIT
        ACQ --> PANEL
    end

    subgraph D["Research and evaluation"]
        direction TB
        N01["Notebook 01<br/>Quality, target, EDA,<br/>statistical tests and split"]:::process
        STAT[("statistical_outputs/<br/>Prepared CSV + handoff manifest<br/>+ analytical reports")]:::artifact
        N02["Notebook 02<br/>Train and validate candidates;<br/>freeze selection"]:::process
        MODEL[("model_outputs/<br/>Selection manifest + validation<br/>reports and fitted pipelines")]:::artifact
        N03["Notebook 03<br/>Refit frozen configurations;<br/>evaluate reserved test quarters"]:::process
        FINAL[("final_evaluation_outputs/<br/>RQ evidence, predictions,<br/>metrics and sensitivity reports")]:::output
        N01 --> STAT --> N02 --> MODEL --> N03 --> FINAL
        STAT --> N03
    end

    INDEX --> ACQ
    META --> ACQ
    PANEL -->|"User places CSV in Notebook 01 input location"| N01
    SAMPLE -->|"User extracts and supplies CSV"| N01

```

**Reading the diagram:** blue boxes are inputs, green boxes are notebook
processing, grey cylinders are generated handoffs, purple is final reporting,
and amber boxes highlight review or a limitation. An arrow represents a data
flow or user-provided handoff; it does not imply deployment automation.

## 2. Acquisition and data-quality flow

```mermaid
flowchart TB
    classDef source fill:#e8f1fb,stroke:#265b8f,color:#142d46
    classDef process fill:#e8f5ee,stroke:#24744d,color:#153c29
    classDef artifact fill:#f4f6f8,stroke:#5f6b78,color:#222f3a
    classDef control fill:#fff3dc,stroke:#b06b13,color:#503307

    subgraph INPUTS["Inputs and configuration"]
        direction LR
        I1["Constituent CSV<br/>Default: user upload"]:::source
        I2["NSE metadata CSV exports<br/>Default: user upload"]:::source
        CFG["Notebook settings<br/>2022Q1-2025Q4; required field PAT<br/>Current constituent snapshot"]:::control
    end

    subgraph DISCOVERY["Main acquisition notebook: discover and screen"]
        direction TB
        NORM["Normalize metadata and index fields;<br/>match company identities"]:::process
        SCREEN["Screen standalone, non-cumulative<br/>quarterly candidates and valid URLs"]:::process
        MAN[("Selected download manifest")]:::artifact
        EXCEPT[("Identity conflicts, invalid URLs,<br/>company and quarter coverage reports")]:::control
        NORM --> SCREEN --> MAN
        SCREEN --> EXCEPT
    end

    subgraph DOWNLOAD["Download and parse"]
        direction TB
        GET["Download selected NSE links;<br/>reuse valid cached XML; log status"]:::process
        HTTP{"Access restriction<br/>401, 403 or 429?"}:::control
        STOP["Stop batch and review<br/>download log; do not bypass restrictions"]:::control
        VALID{"Downloaded or<br/>cached valid XML?"}:::control
        FAIL["Record failure or unattempted status;<br/>excluded from extraction"]:::control
        XML[("XML folder + download log<br/>Example XML path in notes below")]:::artifact
        PARSE["Read XML contexts, units and mapped facts;<br/>retain source provenance and issues"]:::process
        PARSEOUT[("Extracted contexts, filing summary,<br/>extraction issues and errors")]:::artifact
        GET --> HTTP
        HTTP -->|"Yes"| STOP
        HTTP -->|"No"| VALID
        VALID -->|"Yes"| XML --> PARSE --> PARSEOUT
        VALID -->|"No"| FAIL
    end

    subgraph PANEL["Panel and review"]
        direction TB
        FILTER["Screen defined strict standalone contexts;<br/>match metadata period and identity"]:::process
        DUP{"Multiple candidates for<br/>company and quarter?"}:::control
        QUAR["Exclude conflicting candidates;<br/>write duplicate review"]:::control
        AVAILABLE[("Available quarterly panel<br/>Notebook 01 input")]:::artifact
        COMPLETE[("Complete panel + coverage report<br/>Configured quarters and required fields")]:::artifact
        FILTER --> DUP
        DUP -->|"Yes"| QUAR
        DUP -->|"No"| AVAILABLE
        AVAILABLE --> COMPLETE
    end

    I1 --> NORM
    I2 --> NORM
    CFG --> SCREEN
    MAN --> GET
    PARSEOUT --> FILTER
```

- Representative main-route XML:
  `/content/nifty500_financial_research/xml/INDAS_103218_1050637_09022024080238_7b0b19ff4aa27c92.xml`.
  The notebook downloads or reuses files and then **reads XML**; this is one
  example, not a list of the downloaded files.
- The complete panel is a separate coverage-derived output. Notebook 01 uses
  the **available** panel. A screen is not proof of correct accounting values,
  historical index membership or filing availability at a forecast date.
- The code's download call currently uses explicit `max_downloads=None` and
  `pause_seconds=2`; changing only the similarly named top-level settings
  does not alter that call.

## 3. Analysis, model selection and holdout evaluation

```mermaid
flowchart TB
    classDef process fill:#e8f5ee,stroke:#24744d,color:#153c29
    classDef artifact fill:#f4f6f8,stroke:#5f6b78,color:#222f3a
    classDef warning fill:#fff3dc,stroke:#b06b13,color:#503307
    classDef output fill:#eee9fa,stroke:#6f4ca0,color:#312049

    INPUT[("Quarterly available CSV<br/>Place in Notebook 01 input path")]:::artifact

    subgraph PREP["Notebook 01: preparation and statistical evidence"]
        direction TB
        QC["Audit input and remove exact duplicates;<br/>quarantine ambiguous rows;<br/>screen standalone INR strict quarters"]:::process
        TARGET["Join exact adjacent quarters;<br/>construct next-quarter PAT growth<br/>and current / lagged features"]:::process
        EARLY["Early descriptive summaries and<br/>bootstrap use full eligible model data<br/>before the split"]:::warning
        SPLIT["Sort target quarters:<br/>earlier quarters = training;<br/>previous 2 = validation; last 2 = test"]:::process
        TESTWARN["Holdout visibility limitation:<br/>early full-sample summaries expose<br/>test target information"]:::warning
        DEV["Train + validation:<br/>target sensitivity, feature EDA,<br/>clustered RQ1-RQ4 statistical tests"]:::process
        HANDOFF[("statistical_outputs/<br/>prepared_company_quarters.csv<br/>handoff_manifest.json<br/>feature eligibility + reports")]:::artifact
        QC --> TARGET --> EARLY --> SPLIT
        EARLY -.-> TESTWARN
        SPLIT --> DEV --> HANDOFF
        SPLIT --> HANDOFF
    end

    subgraph TRAIN["Notebook 02: development and freeze"]
        direction TB
        CHECK02["Verify prepared-data SHA-256<br/>and split membership"]:::process
        FEAT["Generate exact quarter and seasonal features;<br/>select eligible features from training only;<br/>fit preprocessing within pipelines"]:::process
        FIT["Fit baseline, linear, Ridge,<br/>forest, boosting and Huber candidates<br/>on training observations"]:::process
        VAL["Score validation periods;<br/>select lowest MAE, then RMSE / key"]:::process
        DIAG["Development diagnostics:<br/>walk-forward baselines, learning curves,<br/>tuning and PAT-cohort sensitivity"]:::process
        FREEZE[("model_outputs/selection_manifest.json<br/>Frozen model keys, features, source hash,<br/>split quarters and PAT threshold")]:::artifact
        CHECK02 --> FEAT --> FIT --> VAL --> FREEZE
        VAL --> DIAG
    end

    subgraph EVAL["Notebook 03: frozen held-out evaluation"]
        direction TB
        CHECK03["Verify handoff hash, frozen features<br/>and train / validation / test labels"]:::process
        REFIT["Refit frozen candidates on<br/>training + validation"]:::process
        SCORE["Score reserved test quarters;<br/>do not reselect after test results"]:::process
        RQ["RQ1 baseline comparison<br/>RQ2 permutation importance<br/>RQ3 frozen model comparison<br/>RQ4 matched feature-set comparison"]:::process
        SENS["PAT-scale / regime, seasonal,<br/>restricted-PAT and optional sector checks"]:::process
        FINAL[("final_evaluation_outputs/<br/>Held-out predictions and metrics,<br/>RQ evidence and provenance")]:::output
        CHECK03 --> REFIT --> SCORE
        SCORE --> RQ --> FINAL
        SCORE --> SENS --> FINAL
    end

    INPUT --> QC
    HANDOFF --> CHECK02
    HANDOFF --> CHECK03
    FREEZE --> CHECK03
```

The handoff manifests record hashes and configuration; they do not establish
filing publication dates or remove the early holdout-visibility issue.
Company-block bootstrap intervals do not account for shared time shocks.
Permutation importance is model reliance, not a causal effect. If a
zero-growth model is selected as primary, it is constant and the current
Notebook 03 fallback only explicitly handles a historical-median primary.

## 4. File handoff and operational responsibilities

| Step | Notebook / actor | Required input | Main output | Next consumer |
| --- | --- | --- | --- | --- |
| 1 | User / NSE | Index snapshot and filing metadata exports | Uploads or source links | Main acquisition notebook |
| 2 | Main acquisition notebook | Snapshot, metadata and downloaded or cached XML | Quarterly available CSV and audit reports | User reviews reports; Notebook 01 reads CSV |
| 3 | Notebook 01 | Quarterly available CSV | `statistical_outputs/` and optional ZIP | Notebooks 02 and 03 |
| 4 | Notebook 02 | Complete `statistical_outputs/` handoff | `model_outputs/` and optional ZIP | Notebook 03 |
| 5 | Notebook 03 | Matching statistical and model handoffs | `final_evaluation_outputs/` | Researcher reviews and reports results |

Reviewing coverage, identity conflicts, XBRL mappings, units, filing dates and
revisions is a **researcher responsibility**. The diagrams do not imply an
automated approval gate or automatic transfer between Colab sessions. Persist
outputs outside temporary runtime storage and keep the data, code and manifest
versions together.
