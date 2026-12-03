# Cancer Reporting App – Survey Analysis

Analysis of the user evaluation survey for the Cancer Reporting App prototype
(CS548 / CS981 Design of Usable Systems, University of Strathclyde).

Four participants tested the high-fidelity prototype using one of four personas
(two doctors, two patients) and then completed a survey adapted from the
Health Information Technology Usability Evaluation Scale (Health-ITUES).

## Contents

| File | Description |
|---|---|
| `survey_responses.xlsx` | Survey data: `responses` (one row per participant) and `questions` (codebook) |
| `survey_analysis.ipynb` | Notebook that loads the data, summarises the results and creates the charts |
| `survey_analysis.html` | Exported copy of the notebook with outputs |
| `figures/` | Charts used in the report |
| `requirements.txt` | Python dependencies |

## Setup

Requires Python 3.10 or later.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

```bash
jupyter notebook survey_analysis.ipynb
```

Run all cells. The charts are saved to `figures/`.

## Data

- Rating questions use a 1–5 scale. Answers marked N/A are left blank.
- The `notes` column records anything unclear on the paper forms.
- Responses are anonymous. Participants are identified only by ID (P1–P4) and persona.
- All survey data will be deleted after 31 December 2026, as stated in the consent form.

## Author

Niklas Lange