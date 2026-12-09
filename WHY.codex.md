<!--
Document : WHY.codex.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.0.0
Date : 2026-05-04 04:34
-->

# Why this project exists

This repository exists to turn exported AI conversations into a repeatable CLI analysis workflow instead of handling each export manually.

The main script, `analyse_conversations_merged.py`, exists to load JSON exports from multiple providers, extract their message content, apply a reusable prompt strategy, and save structured results for later review.

---

## Main goals

- Analyze exported conversations from ChatGPT, Claude, and LeChat/Mistral.
- Reuse prompts stored in repository files or passed directly on the command line.
- Produce structured output in CSV, JSON, TXT, or Markdown.
- Support batch processing through file patterns and optional recursive search.
- Provide simulation mode for dry-run testing without a live API call.
- Record logs and file-loading reports during execution.
- Provide local installation and prerequisite checks for the Python environment.

---

## Operational value

The repository provides repeatability by turning conversation analysis into a documented command-line workflow with explicit arguments, reusable prompts, and predictable output formats.

It provides traceability through per-run logs, file-loading reports, structured result files, and stable module boundaries between extraction, execution, formatting, and installation.

It provides automation value by handling multiple exported files, auto-detecting supported formats, parallelizing prompt execution, and generating output files without manual reformatting.

It provides diagnostic and documentation value through example data, built-in help, advanced help text, and a functional test script that documents expected behavior even though those tests were not executed in this task.

---

## Design intent

The repository is structured around one main CLI script supported by focused helper modules:

- `analyse_conversations_merged.py` orchestrates the workflow.
- `extractors.py` isolates source-format detection and message extraction.
- `prompt_executor.py` separates prompt loading, variable substitution, and API execution.
- `result_formatter.py` isolates export formatting.
- `install.py` handles environment setup and prerequisite checks.
- `help.py` and `help_advanced.txt` centralize command documentation.

The current design also shows explicit separation between installation (`--install`), prerequisite validation (`--prerequis`), help output (`--help`, `--help-adv`, `--changelog`), execution (`--exec`), and non-destructive simulation (`--simulate`).

Logs and result directories are configurable through `--target-logs` and `--target-results`, which suggests the repository is intended for repeated operational runs rather than one-off manual analysis.

---

## Safety rationale

- The repository includes a simulation mode so the main workflow can be checked without contacting the API.
- The main execution path can send conversation content to the Mistral API, which matters for confidentiality.
- Installation is isolated into a local virtual environment directory named `.venv_analyse`.
- `install.py` includes a deletion helper that creates a timestamped backup before removing a file.
- Duplicate detection, split filtering, and explicit output directories suggest an attempt to make processing more controlled and traceable.

---

## Current scope

The repository currently covers CLI-based analysis of exported JSON conversations, prompt-driven processing, multi-format result export, help/documentation files, example input data, and a local test script.

The repository is not minimal, but some parts remain unclear from static inspection alone. In particular, runtime behavior against the live API, actual output quality, and the practical state of documented examples were not verified here.

---

## Non-goals

- No explicit non-goals were identified from the inspected repository content.
