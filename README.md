# Instant AI Diploma & Applied Training Portfolio (`MT-33-H`)

Academic coursework, Python exercises, and Google Colab notebooks completed during the **Instant Software Solutions Artificial Intelligence Diploma (170 Hours)** and **One-Month Applied AI Training Program**.

> **Attribution & Scope Note:** This repository is a structured **academic learning portfolio** preserving original training assignments and Colab links. It represents structured coursework and guided hands-on exercises rather than professional employment.

## Table of Contents
1. [Learning Objectives](#learning-objectives)
2. [Repository Structure & Navigation](#repository-structure--navigation)
3. [Environment Setup & Execution](#environment-setup--execution)
4. [Datasets & Reproducibility Notes](#datasets--reproducibility-notes)
5. [License & Attribution](#license--attribution)

---

## Learning Objectives
- Practice core Python programming, control flow, data structures, and scripting fundamentals (`task_1.py`).
- Build hands-on familiarity with supervised/unsupervised machine learning, neural networks, CNNs, and NLP workflows via reproducible Google Colab notebooks (`task_1_colab.txt` – `task_4_colab.txt`).
- Maintain clean version control, automated syntax CI checks (`.github/workflows/ci.yml`), and pinned Python dependencies (`requirements.txt`).

---

## Repository Structure & Navigation

| File | Category | Description |
|---|---|---|
| `task_1.py` | Python Script | Local Python assignment implementation |
| `task_1_assignment.pdf` / `.docx` | Assignment Spec | Original Task 1 problem statement and reference document |
| `task_1_colab.txt` | Colab Reference | Task 1 Google Colab notebook link |
| `task_2_colab.txt` | Colab Reference | Task 2 Google Colab notebook link |
| `task_3_colab.txt` | Colab Reference | Task 3 Google Colab notebook link |
| `task_4_colab.txt` | Colab Reference | Task 4 Google Colab notebook link |
| `requirements.txt` | Dependencies | Core Python packages for local execution |
| `.github/workflows/ci.yml` | CI | Automated syntax and hygiene verification |

---

## Environment Setup & Execution

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python task_1.py
```

For Tasks 1–4 hosted on Google Colab, open the corresponding `task_*_colab.txt` URL in Google Colab and run cells sequentially (`Runtime -> Restart session and run all`).

---

## Datasets & Reproducibility Notes
- Coursework exercises rely on standard public teaching datasets loaded directly inside the Colab notebooks (no large raw datasets or private credentials are committed to this repository).
- For production-style end-to-end ML repositories with tracked evaluation artifacts, unit tests, and Docker containers, see the main portfolio at [eslammohammedd.github.io/portfolio](https://eslammohammedd.github.io/portfolio/).

---

## License & Attribution
Coursework assignments completed by **Eslam Mohammed Abdullah** under the **Instant Software Solutions** AI Diploma curriculum. Licensed under the repository `LICENSE`.
