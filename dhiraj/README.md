# Knowledge-Tracing-Based Adaptive Study Planner

**Comparing Bayesian and Deep Knowledge Tracing to recommend what a student should revise next, under a fixed study-time budget.**

Individual project for BSc (Hons) Computer Science.
Student: Dhiraj Rasaily (Regnum 2407589)

> **Research prototype.** This software is built for a university dissertation project. It makes no claim about improving exam results — it is evaluated on prediction accuracy and scheduling behaviour only (see Section 10 of the proposal).

## What this project is about

Study timetables are usually built around deadlines, not around the topics a student actually struggles with. This project builds a web-based study planner that uses a student's practice-question history to estimate how well they know each topic, and recommends what to revise next within the time they have available.

Two research questions drive the work:

1. **RQ1:** How do Bayesian Knowledge Tracing (BKT) and Deep Knowledge Tracing (DKT) compare when predicting a student's next-question correctness on the ASSISTments dataset?
2. **RQ2:** Under the same study-time budget, how does a mastery-based revision scheduler compare with round-robin topic selection in a controlled simulation?

## Project status (updated 10 December 2026)

| Part | Status |
|---|---|
| Proposal | Done |
| Literature review | Done (see `docs/`) |
| Requirements and system design | First draft (see `docs/`) |
| Scrum plan and logbook | Started (see `docs/`) |
| Ethics form (department) | **Outstanding — submit as early as possible** |
| ASSISTments dataset acquisition and cleaning | Planned: Sprint 1 |
| BKT implementation | Planned: Sprint 1–2 |
| DKT implementation and comparison | Planned: Sprint 2–3 |
| Adaptive scheduling algorithm | Planned: Sprint 4 |
| Web application (React + FastAPI + PostgreSQL) | Planned: Sprint 5 |
| Evaluation, testing, dissertation write-up | Planned: Sprint 6–8 |

## Folder layout

```
docs/                 proposal, literature review, requirements and design, Scrum plan, logbook
backend/              FastAPI application: API routes, services, repository layer, database models
frontend/             React application
src/                  core research code shared by the backend and notebooks: BKT, DKT and scheduler implementations
notebooks/            exploratory data analysis and model comparison experiments
data/                 instructions for obtaining the ASSISTments dataset (not committed; see Data and ethics below)
tests/                unit/, integration/ and e2e/ test suites
results/              saved metrics, tables and figures for each sprint
```

## How to run the prototype

You need Python 3.10+ and Node.js 18+.

1. **Install backend dependencies:**
   ```
   cd backend
   pip install -r requirements.txt
   ```
2. **Install frontend dependencies:**
   ```
   cd frontend
   npm install
   ```
3. **Obtain the ASSISTments dataset.** The raw interaction logs are not stored in this repository. Download the chosen release (see `docs/Requirements_and_System_Design`) from the ASSISTments open data repository and place it under `data/raw/`.
4. **Prepare the data and check for the known duplicate-row issue** in the 2009–2010 release before any modelling:
   ```
   python src/prepare_data.py --release assist2009 --out data/processed/
   ```
5. **Train and compare BKT and DKT:** open `notebooks/knowledge_tracing_comparison.ipynb` and run the cells top to bottom.
6. **Run the full application:**
   ```
   docker compose up
   ```

## Data and ethics

* Dataset: ASSISTments (public, de-identified student interaction logs). No real-time student data is collected by this project; the prototype is demonstrated using the public dataset and synthetic or self-generated activity.
* Models are trained and evaluated on historical data only; the web application does not make real-time decisions about real students during assessment.
* Predictions may be unreliable for students or topics unlike the training data — this limitation is stated in the application interface and discussed in the dissertation.
* Department ethics form: **required, outstanding** — see `docs/` once submitted.
