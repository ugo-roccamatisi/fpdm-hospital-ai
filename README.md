# FPDM: AI for hospital patient-flow prediction

A hospital generates thousands of clinical reports, prescriptions and notes, but most of it lives in free-text fields no system can query. Over 18 months, a team of 12 students at Centrale Lille built a tool that reads these unstructured records, indexes them with a locally-run LLM, triages patients by criticality and predicts length of stay, for CHU de Lille and SIB (now part of Numih France), editor of the Sillage patient-record software used in 80% of French hospitals.

**This is a project showcase repository: source code is not redistributed here because it was produced with hospital and academic partners.** The figures and the two project reports (French) below document the work. Any source code that may exist in a separate team repository remains governed by that repository's owners and permissions.

![End-to-end demo: clinical text in, predicted length of stay out](docs/chu-prediction.png)

## My role

I led the length-of-stay prediction team: turning raw clinical data into forecasts useful to caregivers, and contributing to the scientific writing.

## What the system does

1. **Extraction**: a local LLM (OpenHermes 2.5, Mistral 7B via llama.cpp) turns free-text medical reports into structured JSON records. Larger open models such as Llama 3 70B were also tested through an API, on synthetic text.
2. **Prediction**: an XGBoost classifier (with PCA reduction), trained on 300,000 patients from the MIMIC-IV database, predicts length of stay in 7 categories with per-category probabilities, benchmarked against a TensorFlow recurrent network at equal overall accuracy.
3. **Triage**: rule-based and AI-assisted triage of incoming patients, plus an API and interface for hospital staff.

## Results

- Overall accuracy of 73% on 7-category length-of-stay classification (XGBoost, evaluated on 26,950 stays).
- Tool delivered to the hospital for production use, after 10 iterations with medical staff and over 1,800 hours of cumulative work.
- Project approach published at the IEEE SMC international conference: Bensafir et al., "A Large Language Model-enhanced expert system for patient triage in Emergency Department and a Machine Learning Classifier for hospital admissions forecasting", IEEE SMC, Vienna, 2025. [Open access on HAL](https://hal.science/hal-05289706).

## Figures

| | |
|---|---|
| ![LLM structured extraction](docs/chu-llm.png) | ![MIMIC-IV data preparation](docs/chu-mimic.png) |
| ![Prediction dataset pipeline](docs/chu-dataset.png) | ![Per-class evaluation](docs/chu-results.png) |
| ![System architecture](docs/chu-archi.png) | |

## Demos

Short screen captures of the tool in action: length-of-stay prediction from the form and from free text (including extraction-error handling), patient triage, multi-report extraction, and the interface.

## Reports

- [User report](report/rapport-utilisateur.pdf) (French)
- [Technical report](report/rapport-technique.pdf) (French)

## Rights and attribution

The reports and figures are shared for portfolio and academic-review purposes. Copyright remains with their respective authors and partner institutions; no reuse licence is granted for those materials.

## Team and context

A Centrale Lille group project (2023 to 2025, 12 students) with CHU de Lille and SIB (now part of Numih France). Data: MIMIC-IV under the PhysioNet credentialed data use agreement; no patient data is included in this repository. More on my [portfolio](https://ugo-roccamatisi.github.io).
