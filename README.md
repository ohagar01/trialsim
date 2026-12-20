# TrialSim

Open-source LLM multi-agent simulation of clinical trials, with a benchmark (TrialSim-Bench) that checks simulations against real posted trial results.

**Status:** pre-release. Design complete; code in development; first public release planned for spring 2027.

## What it does

LLM agents play the roles in a clinical trial. Patient agents are sampled from published baseline data and decide whether to consent, adhere, report symptoms, or drop out. Investigator agents apply eligibility criteria, grade adverse events (CTCAE), and record endpoints. Coordinator agents handle scheduling, visit windows, and protocol deviations. An orchestrator runs the protocol visit by visit.

## Validation

We re-run 20-30 completed trials (starting with dermatologic surgery and skin oncology) from ClinicalTrials.gov and published results, and compare simulated enrollment, dropout, adverse events, and endpoint direction with what was reported. Targets: r >= 0.6 for enrollment and dropout; >= 75% endpoint-direction concordance; standardized mean difference < 0.1 for cohort baselines.

## TrialSim-Bench

Each task is one completed trial. The model receives the registered protocol with results withheld and predicts the baseline population, dropout rate and reasons, adverse-event rates, and the primary-endpoint effect with an uncertainty interval. Grading is automatic against posted results, with a rolling holdout of trials whose results posted after model training cutoffs.

## Data

Public data only (ClinicalTrials.gov, published trial reports, SEER aggregates). No patient-level or protected health information.

## Planned stack

Open-weight models (Llama, Qwen, Gemma; 8B-70B) served with vLLM, plus frontier API models for comparison; LoRA SFT and RL to make patient agents realistically non-compliant; seeded, config-driven runs for reproducibility.

## People

Ross O'Hagan, MD (Icahn School of Medicine at Mount Sinai; incoming Mohs Surgery & Dermatologic Oncology Fellow, Houston Methodist). Clinical mentor: Leonard H. Goldberg, MD (Houston Methodist).

## License

MIT
