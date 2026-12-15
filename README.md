# EffiBench – LLM Code Generation and Refinement Experiment

A controlled empirical study evaluating four code-generation strategies using Qwen2.5-Coder 1.5B on the EffiBench Python programming benchmark.

## 1. Project Overview

This repository contains the experimental notebooks, implementation artifacts, generated results, statistical reports, and visualizations for an empirical study of LLM-generated Python code.

The study compares four strategies:

| Condition | Strategy | Description |
|---|---|---|
| C0 | Direct Generation | Generate a solution directly from the original problem prompt. |
| C1 | Prompt-Based Refinement | Refine the initially generated solution through additional prompting. |
| C2 | Best-of-Three | Generate three candidate solutions and select one using the defined selection procedure. |
| C3 | Runtime-Guided Refinement | Refine generated code using runtime-related feedback. |

The experiment was conducted in two sequential versions:

- **V1 – Initial Experiment:** Establishes the initial experiment, development records, and required source artifacts.
- **V2 – Held-Out Extension:** Uses the completed V1 experiment artifacts and runs the held-out evaluation, producing additional experiment records and analysis outputs.

**Both notebooks are required to understand and reproduce the complete experimental workflow. Run V1 first and V2 second.**

---

## 2. Experiment Notebooks and Execution Order

### V1 – Initial Experiment

**Notebook 1: V1 Experiment**

[Open V1 Experiment in Google Colab](https://colab.research.google.com/drive/1J2a-Sk389VQkbSdD8UNVL3-vjhN0ksVy?usp=sharing)

V1 is the first phase of the experiment. It establishes the original experimental setup and produces the development-phase records and supporting files required by the next phase.

**Execution instructions:**

1. Open the V1 notebook using the Google Colab link.
2. Connect to your Google account and mount Google Drive if prompted.
3. Execute the notebook cells in their intended order.
4. Allow the initial experiment to complete.
5. Verify that the generated experiment records, checkpoints, generation traces, and required audit files have been saved in Google Drive.
6. Preserve the generated project directory and its original filenames.
7. Do not delete or modify the source checkpoint and supporting files because V2 depends on them.

**Expected outcome:** A completed initial experiment and the source artifacts needed by V2.

### V2 – Held-Out Experiment and Extension

**Notebook 2: V2 Held-Out Extension**

[Open V2 Experiment in Google Colab](https://colab.research.google.com/drive/1eUZ1Wzl_uNslvcvzEcKujjeJmzFkcPud)

Notebook filename:

`EffiBench_Heldout_Extension_800_Record_Study.ipynb`

V2 continues the experiment using the completed V1 outputs. It creates a new Google Drive project, imports the previously completed development records, preserves the original source checkpoint, and executes the 180 frozen held-out tasks across C0, C1, C2, and C3.

The V2 notebook describes the experiment as:

- 20 development tasks.
- 180 held-out tasks.
- Four experimental conditions.
- 80 existing development task-condition records imported from the source experiment.
- 720 additional held-out task-condition records.

**Execution instructions:**

1. Complete V1 before opening V2.
2. Open the V2 notebook using the Google Colab link.
3. Mount the same Google Drive account used for V1.
4. Make sure the V1 source project and its required files are still available.
5. Run the V2 notebook from top to bottom.
6. Allow the setup cells to install the required Python dependencies and Ollama.
7. Start the Ollama server and download the Qwen2.5-Coder 1.5B model when prompted by the notebook.
8. Allow the notebook to perform its source-artifact verification and experiment preflight checks.
9. Execute the held-out generation section.
10. Allow the notebook to complete the held-out experiment and generate its reports, figures, and methodology artifacts.

**Important:** V2 creates a new project directory:

`MyDrive/EffiBench_Research_2026_v3_Heldout_Extension`

It reads the original source experiment from:

`MyDrive/EffiBench_Research_2026_v2`

The V2 notebook checks for the following V1 source files before continuing:

```text
EffiBench_Research_2026_v2/
│
├── audit/
│   ├── effibench_qwen25coder15b_c0c3_v2_harnessfix1_frozen_manifest.csv
│   ├── effibench_qwen25coder15b_c0c3_v2_harnessfix1_corrected_tests.csv
│   └── effibench_qwen25coder15b_c0c3_v2_harnessfix1_oracle_corrections.csv
│
├── checkpoints/
│   └── effibench_qwen25coder15b_c0c3_v2_harnessfix1_oraclefix1_ollamafix1_records.jsonl
│
└── logs/
    └── effibench_qwen25coder15b_c0c3_v2_harnessfix1_oraclefix1_ollamafix1_generation.jsonl
```

These are required source artifacts, not optional output files. If they are missing, V2 stops rather than creating replacement records.

### Resuming V2 after a Colab disconnection

The held-out generation process is designed to be resumable.

If the Colab session disconnects:

1. Reconnect to the runtime.
2. Rerun the setup and function-definition cells.
3. Mount Google Drive again.
4. Run the preflight and generation cells.
5. The notebook skips task-condition pairs already saved in its checkpoint and continues with the remaining work.

Do not delete the V2 checkpoint or overwrite the V1 source checkpoint when resuming.

---

## 3. Overall Experimental Workflow

```text
                Original EffiBench Benchmark
                            |
                            v
                 V1 – Initial Experiment
                            |
             Development experiment records
             Frozen manifest and corrected tests
             Generation traces and checkpoints
                            |
                            v
                  V1 Outputs Saved to Drive
                            |
                            v
                 V2 – Held-Out Extension
                            |
              Verify V1 source artifacts
                            |
              Import 80 development records
                            |
              Execute 180 held-out tasks
                            |
                Evaluate C0, C1, C2, C3
                            |
                            v
                 Generate Final Artifacts
                            |
             +--------------+--------------+
             |              |              |
           Results        Reports        Figures
             |              |              |
             +--------------+--------------+
                            |
                            v
                  Research Paper Analysis
```

---

## 4. Experimental Configuration

| Parameter | Configuration |
|---|---|
| Benchmark | EffiBench |
| Programming language | Python |
| Model | Qwen2.5-Coder 1.5B |
| Model execution framework | Ollama |
| Temperature | 0.2 |
| Generation seed | 42 |
| Maximum generation tokens | 1536 |
| Context length | 4096 |
| Development tasks | 20 |
| Held-out tasks | 180 |
| Experimental conditions | C0, C1, C2, C3 |
| Held-out task-condition records | 720 |
| Timing repetitions | 5 |

The model configuration, prompts, four experimental conditions, decoding settings, sample manifest, corrected tests, selection policy, and evaluator are kept frozen for the held-out extension. V2 focuses on execution safety, auditing, analysis, and reporting rather than tuning the methods using held-out outcomes.

---


## 6. Experiment Artifacts and Their Purpose

| Artifact | Purpose |
|---|---|
| Notebooks | Executable implementation of V1 and V2. |
| Audit files | Document the frozen sample, corrected tests, oracle corrections, and pre-model validation. |
| Checkpoints | Store task-condition records and support experiment resumption. |
| Generation logs | Preserve model generation traces and metadata. |
| Prompt files | Document the prompts and experiment protocol. |
| Results | Store consolidated task-condition results. |
| Reports | Store descriptive statistics, confidence intervals, paired statistical tests, and generation-overhead analysis. |
| Figures | Visualize correctness and runtime results for development and held-out tasks. |
| Dataset provenance | Record the source dataset path, size, and SHA-256 information. |
| Environment metadata | Document the model, decoding, runtime, and experiment configuration. |
| File inventory | Record packaged artifact filenames, sizes, and SHA-256 checksums. |

The V2 artifact bundle includes a methodology README and a file inventory. The original dataset bytes are intentionally not included in the bundle.

---

## 7. Held-Out Experimental Results

The held-out evaluation consists of 180 tasks per experimental condition.

| Condition | Correct Tasks | Accuracy |
|---|---:|---:|
| C0 – Direct Generation | 67/180 | 37.22% |
| C1 – Prompt-Based Refinement | 65/180 | 36.11% |
| C2 – Best-of-Three | 76/180 | 42.22% |
| C3 – Runtime-Guided Refinement | 66/180 | 36.67% |

C2 achieved the highest observed held-out accuracy, solving 76 tasks. However, its improvement over C0 was not statistically significant after Holm correction (adjusted p = 0.2794). The result should therefore be interpreted as an observed difference rather than evidence of statistically established superiority.

### Generation overhead

| Condition | Median Generation Time | Model Calls |
|---|---:|---:|
| C0 | 2.15 seconds | 1 |
| C1 | 7.10 seconds | 4 |
| C2 | 6.46 seconds | 3 |
| C3 | 9.86 seconds | 4 |

The refinement and candidate-selection strategies introduced additional generation overhead compared with direct generation.

---

## 8. Statistical Analysis

The experiment includes:

- Descriptive correctness and accuracy analysis.
- Wilson confidence intervals.
- Exact McNemar tests for paired correctness comparisons.
- Holm correction for multiple comparisons.
- Paired runtime comparisons.
- Paired memory analysis.
- Generation-overhead analysis using model-call counts, generation time, and token counts.

The reports are stored in the `reports/` directory.

Runtime comparisons use the paired subset of functionally correct solutions. Peak process RSS includes interpreter and test-harness overhead. Runtime results should not be interpreted as universal algorithmic complexity measurements.

---

## 10. Reproducibility Requirements

To reproduce the complete experiment, users need:

- Both V1 and V2 notebooks.
- Access to the original EffiBench dataset.
- The same Google Drive account or an equivalent correctly configured Drive environment.
- The V1 source project and all required source artifacts.
- The V2 notebook and its required inputs.
- An environment capable of running Ollama and Qwen2.5-Coder 1.5B.
- The experiment configuration, prompts, corrected tests, and frozen manifest.

The V2 notebook creates a new project and preserves the original source checkpoint. Its artifact bundle supports inspection and analysis, but the bundle alone is not a complete clean-room reproduction package because the original dataset and full source project are not included.

The study uses one model generation seed (42). Five timing repetitions are not five independent model-generation runs. The reported results must not be described as a multi-seed evaluation.

---

## 11. Limitations

- Only one model configuration and one generation seed were evaluated.
- The experiment uses a subset of algorithmic Python programming tasks.
- The Best-of-Three strategy achieved the highest observed accuracy, but its advantage over direct generation was not statistically significant after Holm correction.
- Memory measurements include interpreter and testing-harness overhead.
- Reproduction of V2 depends on the completed V1 source artifacts.
- The published artifact bundle does not independently contain every input required for a clean execution from scratch.

---

## 12. Dataset

The experiment uses the EffiBench benchmark.

Original benchmark repository:

https://github.com/huangd1999/EffiBench

---

## 13. Research Paper

The associated research paper documents the motivation, research questions, experimental methodology, four conditions, evaluation measures, statistical analysis, results, and limitations.

The two notebooks provide the implementation stages:

1. **V1:** Initial experiment and development-phase artifact generation.
2. **V2:** Held-out extension, final evaluation, and analysis artifact generation.

Both notebooks should be considered part of the same experimental workflow.

---

## 14. Repository Topics

`effibench`, `llm`, `code-generation`, `qwen2-5-coder`, `ollama`, `python`, `empirical-software-engineering`, `code-refinement`, `benchmarking`, `runtime-analysis`

## 15. Author

Hadia Sajjad  
Software Engineering  
International Islamic University, Islamabad, Pakistan
