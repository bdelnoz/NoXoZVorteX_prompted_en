<!--
Document : README.codex.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.0.0
Date : 2026-05-04 04:34
-->

# analyse_conversations_merged.py

> **Version**: v3.0.2  
> **Date**: 2026-05-04  
> **Author**: Bruno DELNOZ <bruno.delnoz@protonmail.com>

---

## Description

This repository contains a Python CLI workflow for analyzing exported AI conversations with reusable prompts and exporting the results in multiple report formats.

The main script is `analyse_conversations_merged.py`. It loads JSON exports, detects or forces the source format, extracts messages, optionally filters or splits large conversations, runs a prompt through the Mistral API or simulation mode, and saves logs and formatted results.

Supporting modules present in the repository handle configuration (`config.py`), source extraction (`extractors.py`), prompt loading and execution (`prompt_executor.py`), result export (`result_formatter.py`), utilities (`utils.py`), installation and prerequisite checks (`install.py`), help output (`help.py` and `help_advanced.txt`), and functional tests (`test_features.py`).

---

## Main workflow

1. Install dependencies with `--install` if needed.
2. Check prerequisites with `--prerequis`.
3. Select input JSON files with `--fichier`.
4. Choose a prompt with `--prompt-file` or `--prompt-text`.
5. Run `--exec` with either auto-detection (`--aiall` / `--auto`) or a forced source format.
6. The script loads files, detects duplicates unless `--no-dedup` is used, splits oversized conversations when needed, and applies optional filters such as `--cnbr`, `--only-split`, `--not-split`, or `--max-big-conv`.
7. Results are written to the selected results directory, and logs plus a file-loading report are written to the selected logs directory.

---

## Quick start

```bash
python3 analyse_conversations_merged.py --install
python3 analyse_conversations_merged.py --prerequis

export MISTRAL_API_KEY='your_api_key'

python3 analyse_conversations_merged.py --prompt-list

python3 analyse_conversations_merged.py --exec \
  --simulate \
  --aiall \
  --fichier ./data_example/*.json \
  --prompt-file example_security_prompt \
  --target-logs ./logs_example \
  --target-results ./results_example \
  --format markdown
```

---

## CLI arguments

| Argument | Short | Scope | Description | Default |
|---|---|---|---|---|
| `--help` |  | General | Display standard help | None |
| `--help-adv` |  | General | Display advanced help | None |
| `--exec` |  | General | Start the analysis workflow | None |
| `--install` |  | Environment | Create the local virtual environment and install Python dependencies | None |
| `--prerequis` |  | Environment | Check system prerequisites and Python dependencies | None |
| `--changelog` |  | General | Display the changelog through the help module | None |
| `--chatgpt` |  | Source format | Force ChatGPT export handling | `False` |
| `--lechat` |  | Source format | Force LeChat/Mistral export handling | `False` |
| `--claude` |  | Source format | Force Claude export handling | `False` |
| `--aiall` / `--auto` |  | Source format | Auto-detect supported source formats | `False` |
| `--fichier` | `-F` | Input | One or more input file patterns | `[]` |
| `--recursive` |  | Input | Expand file search recursively | `False` |
| `--prompt-file` | `-p` | Prompt | Load `prompts/prompt_<name>.txt` | None |
| `--prompt-list` |  | Prompt | List available prompt files matching `prompt_*.txt` | None |
| `--prompt-text` | `-pt` | Prompt | Use an inline prompt string | None |
| `--simulate` |  | Execution | Run without an API call | `False` |
| `--model` | `-m` | Execution | Mistral model name | `pixtral-large-latest` |
| `--workers` | `-w` | Execution | Number of parallel workers | `5` |
| `--delay` | `-d` | Execution | Delay between requests in seconds | `0.5` |
| `--cnbr` |  | Filtering | Process only one conversation index | None |
| `--only-split` |  | Filtering | Keep only conversations split because of token size | `False` |
| `--not-split` |  | Filtering | Keep only conversations that were not split | `False` |
| `--max-big-conv` |  | Filtering | Keep only the N largest conversations per AI format | None |
| `--no-dedup` |  | Filtering | Disable duplicate detection | `False` |
| `--format` |  | Output | Output format: `csv`, `json`, `txt`, or `markdown` | `csv` |
| `--output` | `-o` | Output | Custom output filename | None |
| `--target-logs` |  | Output | Logs directory | `./` |
| `--target-results` |  | Output | Results directory | `./` |

---

## Generated files

| Artifact | Pattern / Location |
|---|---|
| Local virtual environment | `./.venv_analyse/` |
| Main execution log | `<target-logs>/log.prompt_executor.v3.0.2.log` |
| File loading report | `<target-logs>/files_report_YYYYMMDD_HHMMSS.txt` |
| Default analysis result | `<target-results>/results_<prompt-name-or-custom>_YYYYMMDD_HHMMSS.csv` |
| JSON result | `<target-results>/results_<prompt-name-or-custom>_YYYYMMDD_HHMMSS.json` |
| TXT result | `<target-results>/results_<prompt-name-or-custom>_YYYYMMDD_HHMMSS.txt` |
| Markdown result | `<target-results>/results_<prompt-name-or-custom>_YYYYMMDD_HHMMSS.md` |
| Backup created by the deletion helper in `install.py` | `<file>.backup.YYYYMMDD_HHMMSS` |

---

## Repository files

- `analyse_conversations_merged.py`: main CLI entry point.
- `config.py`: version, defaults, API URL, dependency list, and token limit.
- `extractors.py`: source-format detection and message extraction.
- `prompt_executor.py`: prompt loading, formatting, and API execution.
- `result_formatter.py`: CSV, JSON, TXT, and Markdown result writers.
- `install.py`: virtual environment, dependency checks, and file deletion helper with backup.
- `help.py` and `help_advanced.txt`: standard and advanced help content.
- `utils.py`: token counting, text cleanup, and output-name helper.
- `test_features.py`: functional test runner.
- `prompts/`: prompt files present in the repository.
- `data_example/`: example input exports for ChatGPT, Claude, and LeChat.
- `README.md`, `WHY.md`, `INSTALL.md`, `CHANGELOG.md`, `EXECUTABLE_FILES_GUIDE.md`, `LICENSE`: repository documentation and license files.

---

## Safety notes

- The normal execution path can send conversation content to the Mistral API through `https://api.mistral.ai/v1/chat/completions`.
- `--simulate` avoids the remote API call.
- `--install` creates a local virtual environment and installs Python packages with `pip`.
- The main workflow creates output directories if they do not already exist.
- `install.py` contains a helper that can delete a file after creating a timestamped backup.
- The repository processes exported conversation data, so input files may contain sensitive content.

---

## Current limitations

- The repository was inspected statically only; commands and tests were not executed during this task.
- The main flow depends on `MISTRAL_API_KEY` and network access unless `--simulate` is used.
- `help.py` references `STRUCTURE.md`, but that file is not present in the current repository listing.
- The integrated advanced help mentions default prompt names such as `resume`, `extract_topics`, and `questions`, but the prompt files currently present under `prompts/` are example-oriented names such as `prompt_example_security_prompt.txt`.
- No packaging metadata such as `pyproject.toml` or `setup.py` is present in the inspected repository root.

---

## Author

Bruno DELNOZ  
bruno.delnoz@protonmail.com
