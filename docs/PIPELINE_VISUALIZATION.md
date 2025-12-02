# Code Transformation (Modernization) Pipeline Visualization

This document analyzes and visualizes the pipeline used for modernizing COBOL code to Python within this project.

## Overview

The modernization process is orchestrated by the `evals/codebleu/modernize_and_evaluate.py` script. This script manages the discovery of legacy COBOL files, invokes the `Atlas` tool to perform the conversion, and then evaluates the quality of the generated Python code using the CodeBLEU metric.

## 1. Overall Orchestration Pipeline

The high-level workflow matches COBOL files with groundtruth Python files, runs the modernization, and evaluates the results.

```ascii
                                    [ Data Directory ]
                                   (Recursive Search)
                                           |
                                           v
                             +-----------------------------+
                             | modernize_and_evaluate.py   |
                             +-----------------------------+
                                           |
                    +----------------------+----------------------+
                    |                                             |
         [ Discovery Phase ]                              [ Evaluation Phase ]
                    |                                             |
    1. Find *.cbl files                                4. Find generated *.py
    2. Find groundtruth *.py                           5. Find groundtruth *.py
                    |                                             |
                    v                                             v
          [ Processing Loop ] <-----------------------+  [ CodeBLEU Evaluator ]
                    |                                 |           |
          (For each COBOL file)                       |           v
                    |                                 |    +----------------+
        3. Run Atlas CLI                              |    | Comparison     |
           ("Convert ...")                            |    | - N-gram       |
                    |                                 |    | - Syntax       |
                    v                                 |    | - Dataflow     |
            [ Atlas Core ]                            |    +----------------+
                    |                                 |           |
                    v                                 |           v
           [ Generated Python ] ----------------------+      [ Results ]
                                                                  |
                                                                  v
                                                           [ Final Report ]
                                                          (JSON / Summary)
```

## 2. Atlas Internal Pipeline

The `Atlas` tool handles the actual code conversion. Depending on the configuration and prompt, it can operate in **Single-Agent Mode** or **Multi-Agent Mode**.

### A. Single-Agent Mode (Active Pipeline)

This is the mode currently used by the modernization script. It uses the `"Convert ..."` prompt to strictly trigger a direct conversion using a single coder (e.g., `EditBlockCoder` or `UnifiedDiffCoder` depending on the model).

**Characteristics:**
- **Trigger:** Message "Convert this COBOL file to Python..."
- **Goal:** Direct translation/rewrite.
- **Latency:** Lower (Single round-trip usually).
- **Complexity:** Low.

```ascii
      [ modernize_and_evaluate.py ]
                   |
                   v
              [ Atlas CLI ]
                   |
                   v
 +-------------------------------------+
 |            Atlas Core               |
 |                                     |
 |  1. [ Coder Selection ]             |
 |     (e.g., Diff/Whole)              |
 |                                     |
 |  2. [ Context Gathering ]           |
 |     (Read COBOL file)               |
 |                                     |
 |  3. [ Prompt Construction ]         |
 |     ("Convert ...")                 |
 |             |                       |
 |             v                       |
 |      +-------------+                |
 |      |     LLM     |                |
 |      |  (GPT-4o)   |                |
 |      +-------------+                |
 |             |                       |
 |             v                       |
 |  4. [ Response Parsing ]            |
 |     (Extract code/diffs)            |
 |                                     |
 |  5. [ Apply Edits ]                 |
 |     (Write to filesystem)           |
 +-------------------------------------+
                   |
                   v
          [ Generated .py File ]
```

### B. Multi-Agent Mode (Architect Workflow)

This mode is available in Atlas (e.g., using `o1-preview` model or specific configurations) but is explicitly avoided in the current script to prevent overhead. It involves an "Architect" agent that plans the changes and an "Editor" agent that implements them.

**Characteristics:**
- **Trigger:** Message "Modernize..." (heuristically) or Model defaults (e.g., `o1-preview`).
- **Goal:** Complex refactoring or architectural changes.
- **Latency:** Higher (Multiple round-trips).
- **Complexity:** High.

```ascii
            [ User / Script ]
                   |
                   v
              [ Atlas CLI ]
                   |
                   v
 +---------------------------------------+
 |           Atlas Core                  |
 |                                       |
 |        [ ArchitectCoder ]             |
 |                 |                     |
 |                 v                     |
 |      +---------------------+          |
 |      |    Architect LLM    |          |
 |      | (Analyze & Plan)    |          |
 |      +---------------------+          |
 |                 |                     |
 |                 v                     |
 |      [ Plan / Architecture ]          |
 |                 |                     |
 |      (User Approval / Auto)           |
 |                 |                     |
 |                 v                     |
 |         [ EditorCoder ]               |
 |            (Spawned)                  |
 |                 |                     |
 |                 v                     |
 |      +---------------------+          |
 |      |     Editor LLM      |          |
 |      | (Implement Plan)    |          |
 |      +---------------------+          |
 |                 |                     |
 |                 v                     |
 |          [ Apply Edits ]              |
 +---------------------------------------+
                   |
                   v
          [ Generated .py File ]
```

## Summary of Configuration

The project currently forces **Single-Agent Mode** via the following configuration in `evals/codebleu/atlas_helpers.py`:

1.  **Message:** Uses `"Convert ..."` instead of `"Modernize ..."`.
2.  **Flags:**
    *   `--yes-always`: Non-interactive mode.
    *   `--no-stream`: Disables streaming for cleaner output capture.
    *   `--no-cache-prompts`: Ensures fresh context.
    *   `--map-refresh manual`: Disables automatic repo map updates for speed.
