# Prompt Engineering Lab 2

## How to Run

### 1. Clone or download this repository
Place all files in the same folder on your machine.

### 2. Install dependencies
Open a terminal in the project folder and run:
```bash
pip install cohere python-dotenv
```

### 3. Set up your API key
Create a `.env` file in the same folder as the notebook:
```
CO_API_KEY=your-cohere-api-key-here
```
Get a free key at [dashboard.cohere.com](https://dashboard.cohere.com/api-keys).

> ⚠️ Never share or commit your `.env` file. Add it to `.gitignore`.

### 4. Open the notebook
Launch Jupyter and open the notebook:
```bash
jupyter notebook prompt_engineering_lab2_clean.ipynb
```

### 5. Run cells in order
Always run from top to bottom. If you see a `NameError`, restart the kernel and run all cells again from Cell 1.

> **Note:** The Cohere free tier is limited to 20 API calls per minute. Cells that run prompts multiple times include automatic delays to stay within this limit.

---

## File Map

```
/
├── prompt_engineering_lab2_clean.ipynb   # Main lab notebook
├── README.md                             # This file — how to run and file map
├── lab_summary.md                        # Narrative summary of findings
└── .env                                  # Your API key (never commit this)
```

---

## Notebook Structure

| Part | Steps | What it covers |
|---|---|---|
| Part 1 — Setup | — | Install libraries, load API key, define all helper functions |
| Part 2 — Initial Prompts | Steps 1–2 | Write and test one zero-shot prompt per task |
| Part 3 — Diagnosing Failures | Steps 3–5 | Run each prompt 5, 10, and 15 times to find inconsistencies |
| Part 4 — Improving Prompts | Steps 6–8 | Rewrite prompts with clearer instructions, format rules, and constraints |
| Part 5 — Advanced Techniques | Steps 9–11 | Add few-shot examples and chain-of-thought reasoning |
| Part 6 — Variations | Step 12 | Test best prompts on new inputs to find edge cases |

---

## Tasks Covered

- **Sentiment Analysis** — classify customer messages as Positive, Negative, or Neutral
- **Product Description** — generate structured e-commerce copy from a product name and price
- **Data Extraction** — extract structured fields from unstructured customer feedback

---

## Requirements

| Tool | Version |
|---|---|
| Python | 3.10+ |
| Jupyter Notebook | Any recent version |
| cohere | 6.1.0+ |
| python-dotenv | 1.0.0+ |
