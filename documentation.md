# Academic Transfer Planner — Documentation

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [How to Run](#2-how-to-run)
3. [Features](#3-features)
4. [Equivalency Algorithm](#4-equivalency-algorithm)
5. [Course Data](#5-course-data)
6. [Improvement Plan — AI-Powered Syllabus Comparison](#6-improvement-plan--ai-powered-syllabus-comparison)

---

## 1. Project Overview

The **Academic Transfer Planner** is a single-file web application that helps a **Computer Science** student plan a transfer to one of three alternative engineering programs offered at the university:

- Computer Engineering
- Civil Engineering
- Electrical and Electronics Engineering

The app shows all recorded courses (passed, failed, or in progress), lets the user pick a target program from a dropdown, and generates an **equivalency table** mapping each passed CS course to its nearest counterpart in the selected program.

---

## 2. How to Run

Because the application is **one self-contained HTML file**, no server or build step is needed:

```bash
# Option A — open directly in any browser
open transfer_planner.html

# Option B — serve locally (avoids any file:// quirks)
python -m http.server 8080
# then visit http://localhost:8080/transfer_planner.html
```

> **Requirements:** Any modern browser (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+). No internet connection needed — Google Fonts are the only external resource and degrade gracefully if offline.

---

## 3. Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Course List** | Rendered on page load from a JavaScript array; shows every course with a colour-coded Yes / No badge |
| 2 | **Program Display** | Current program ("Computer Science") shown prominently in the page header |
| 3 | **Program Dropdown** | Three target programs to choose from (all programs except the current one) |
| 4 | **Transfer Button** | Triggers equivalency computation and renders a two-column result table |
| 5 | **Stats Strip** | Shows total passed courses, number matched, and number with no equivalent |

---

## 4. Equivalency Algorithm

### 4.1 Overview

Equivalency is determined through a **hand-curated lookup table** — a JavaScript object where each key is a CS course name and each value is either:

- A **string** — the name of the equivalent course in the target program, or
- `null` — meaning no reasonable equivalent exists (displayed as `N/A`).

A separate lookup table exists for each of the three target programs.

### 4.2 Matching Rules

The following criteria were used when deciding whether a course has an equivalent:

1. **Topic overlap (primary rule)**
   A course is considered equivalent if it covers at least ~70 % of the same core material. Example: *Calculus I* in CS maps directly to *Calculus I* in every engineering program because the content is identical.

2. **Prerequisite role**
   If a CS course serves the same prerequisite role in the new program (even under a different name), it is considered equivalent. Example: *Computer Organization & Architecture* (CS) maps to *Digital Logic Design* in EEE because both serve as the foundational hardware course.

3. **Scope adjustment**
   When the target program's equivalent course is slightly broader or narrower, the mapping is still made but the name in the table reflects the target program's actual course title. Example: *Probability and Statistics* maps to *Probability and Random Processes* in EEE.

4. **Domain mismatch → N/A**
   Courses that are entirely CS-specific with no structural or content parallel in the target program receive `N/A`. Example: *Compiler Design* has no counterpart in Civil Engineering.

5. **Passed-only rule**
   Only courses where `passed === true` appear in the equivalency table. Failed and in-progress courses are excluded.

### 4.3 Example Decisions

```
CS Course                         → Civil Engineering Equivalent
──────────────────────────────────────────────────────────────────
Calculus I                        → Calculus I             ✔ identical
Probability and Statistics        → Statistics for Engineers ✔ same topic
Introduction to Programming       → Introduction to Computing ✔ same role
Discrete Mathematics              → N/A  ✘ not offered / no parallel
Data Structures and Algorithms    → N/A  ✘ domain-specific
```

### 4.4 Code Structure

```javascript
const equivalencies = {
  "Computer Engineering": {
    "Calculus I": "Calculus I",
    "Operating Systems": "Operating Systems",
    "Human–Computer Interaction": null,  // no equivalent → N/A
    // ...
  },
  "Civil Engineering": { /* ... */ },
  "Electrical and Electronics Engineering": { /* ... */ },
};
```

When the user clicks **Transfer**, the app:

1. Filters `courses` to those with `passed === true`.
2. Looks up each course in `equivalencies[selectedProgram]`.
3. Renders the result; `null` values become the `N/A` cell style.

---

## 5. Course Data

The application uses the following 22 courses (17 from the standard CS curriculum + 5 added courses always marked as passed):

| Course | Passed |
|--------|--------|
| Calculus I | Yes |
| Calculus II | Yes |
| Linear Algebra | Yes |
| Discrete Mathematics | Yes |
| Introduction to Programming (Python) | Yes |
| Data Structures and Algorithms | Yes |
| Object-Oriented Programming (Java) | Yes |
| Computer Organization & Architecture | Yes |
| Operating Systems | Yes |
| Database Systems | Yes |
| Computer Networks | No |
| Software Engineering | No |
| Probability and Statistics | Yes |
| Physics I | Yes |
| Physics II | No |
| Technical English | Yes |
| Introduction to Artificial Intelligence | No |
| Theory of Computation *(added)* | Yes |
| Compiler Design *(added)* | Yes |
| Human–Computer Interaction *(added)* | Yes |
| Cybersecurity Fundamentals *(added)* | Yes |
| Machine Learning *(added)* | Yes |

---

## 6. Improvement Plan — AI-Powered Syllabus Comparison

> This chapter describes a future system where the equivalency table is generated **automatically** by an AI pipeline rather than a hand-curated lookup table.

### 6.1 Motivation

The current approach has two major limitations:

- It requires **manual maintenance** — every time a program updates its courses, the lookup table must be updated by hand.
- It captures only **surface-level similarity** (course names and rough topics), missing fine-grained content differences such as depth of coverage, mathematical prerequisites, or lab components.

An AI-powered pipeline would resolve both problems by reading the actual **course syllabi** and producing equivalency decisions automatically.

---

### 6.2 High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Syllabus Pipeline                    │
│                                                         │
│  [PDF / HTML Syllabi]                                   │
│        │                                               │
│        ▼                                               │
│  ┌──────────────┐    ┌──────────────────────────────┐  │
│  │  Text Parser │───▶│  Structured Extractor (LLM)  │  │
│  └──────────────┘    └──────────────────────────────┘  │
│                               │                        │
│                               ▼                        │
│                     ┌──────────────────┐               │
│                     │ Course Embeddings │               │
│                     │  (vector store)   │               │
│                     └──────────────────┘               │
│                               │                        │
│                  ┌────────────┴────────────┐           │
│                  │   Similarity Matching    │           │
│                  │  + LLM Reasoning Layer   │           │
│                  └────────────┬────────────┘           │
│                               │                        │
│                               ▼                        │
│                     Equivalency Table JSON              │
└─────────────────────────────────────────────────────────┘
```

---

### 6.3 Step-by-Step Algorithm

#### Step 1 — Syllabus Ingestion

Each program's syllabi are collected from the university's course catalogue (PDF, HTML, or plain text). A parser extracts the following **structured fields** per course:

```json
{
  "course_code": "CS301",
  "course_name": "Operating Systems",
  "topics": ["process management", "memory management", "file systems", "scheduling"],
  "prerequisites": ["CS201"],
  "credit_hours": 3,
  "has_lab": true
}
```

A **Large Language Model** (e.g. Claude) is used to extract these fields reliably, even when syllabus formatting is inconsistent.

#### Step 2 — Embedding Generation

Each course's combined text (`name + topics + description`) is passed through a **text embedding model** (e.g. `text-embedding-3-small`), producing a dense vector that captures semantic meaning.

```python
embedding = embed_model.encode(
    f"{course['course_name']}: {', '.join(course['topics'])}"
)
```

All embeddings are stored in a **vector database** (e.g. pgvector, Qdrant).

#### Step 3 — Candidate Retrieval

For each source-program course, the top-K most similar courses in the target program are retrieved via **cosine similarity**:

```python
candidates = vector_db.query(
    embedding=source_embedding,
    program=target_program,
    top_k=3
)
```

#### Step 4 — LLM Reasoning Layer

The top candidates are passed to an LLM together with the full syllabus texts. The model is asked to make a final equivalency decision using a structured prompt:

```
System: You are an academic advisor assessing course equivalency.

Given the following two syllabi, decide if Course B is a valid
equivalent of Course A for transfer credit purposes.

Respond in JSON:
{
  "equivalent": true | false,
  "confidence": 0.0–1.0,
  "reason": "brief explanation"
}

Course A (source): ...
Course B (candidate): ...
```

This layer catches cases where embedding similarity is high but the courses are actually dissimilar (e.g. two courses both mentioning "networks" but in completely different contexts).

#### Step 5 — Output

The pipeline outputs a structured equivalency table:

```json
[
  {
    "source_course": "Operating Systems",
    "target_course": "Embedded Systems",
    "confidence": 0.81,
    "reason": "Both cover process scheduling and memory management; target adds real-time constraints."
  },
  {
    "source_course": "Compiler Design",
    "target_course": null,
    "confidence": null,
    "reason": "No equivalent found in Civil Engineering curriculum."
  }
]
```

This JSON is then consumed directly by the web application to render the equivalency table — no manual curation needed.

---

### 6.4 Why AI is Necessary Here

| Challenge | Why AI Helps |
|-----------|--------------|
| Syllabi use different terminology for the same concepts | Embeddings capture semantic similarity beyond keyword matching |
| Course names are misleading (e.g. "Engineering Mathematics" covers many topics) | LLM reads the full syllabus, not just the title |
| Credit hours and lab components affect true equivalency | Structured extraction pulls these fields reliably |
| Programs update courses regularly | Automated pipeline re-runs whenever syllabi change |
| Human reviewers are slow and inconsistent | AI produces consistent, explainable decisions at scale |

---

### 6.5 Limitations and Mitigations

- **Hallucination risk:** The LLM may invent topic coverage. Mitigation: always ground the model on the actual syllabus text; use temperature = 0 for determinism.
- **Syllabus availability:** Not all universities publish machine-readable syllabi. Mitigation: add a PDF OCR step; allow manual upload.
- **Final authority:** AI equivalency decisions should be reviewed by a human academic advisor before official credit transfer. The system is a **decision-support tool**, not a replacement for institutional approval.

---

*Documentation written for the Academic Transfer Planner assignment.*
