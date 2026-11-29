# WEEK 6 – LLM Evaluation using Golden Set and Baseline Results

## 1. Aim

To evaluate Large Language Model responses using a Golden Set dataset, keyword matching, evaluation scores and baseline results.

## 2. Technologies Used

- Python
- JSON
- CSV
- Requests
- Ollama
- Llama 3.2
- Keyword Matching

## 3. Project Structure

```text
WEEK 6/
├── main.py
├── golden_set.json
├── requirements.txt
├── baseline_results.csv
└── README.md
```

## 4. Installation

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

## 5. Golden Set

The Golden Set contains 30 evaluation questions. Each question includes:

- Question ID
- Question
- Expected Answer
- Keywords
- Source Reference

## 6. Model Configuration

- Model: Llama 3.2
- Runtime: Ollama
- Release Version: v0.1
- Temperature: 0

## 7. Implementation

1. Load the Golden Set from JSON.
2. Send questions to the Llama 3.2 model through Ollama.
3. Generate answers for each question.
4. Compare generated answers with expected keywords.
5. Identify matched and missing keywords.
6. Calculate keyword coverage scores.
7. Assign PASS or REVIEW status.
8. Save evaluation results in CSV format.
9. Generate a baseline evaluation summary.

## 8. Execution

Run the evaluation:

```powershell
python main.py
```

The program automatically generates:

```text
baseline_results.csv
```

## 9. Baseline Evaluation Results

**Release Version:** v0.1

| Metric | Result |
|---|---:|
| Total Questions | 30 |
| Successful Responses | 30 |
| Passed Questions | 16 |
| Questions for Review | 14 |
| Failed Requests | 0 |
| Average Keyword Coverage | 57.56% |

## 10. Result

Successfully implemented and executed an LLM baseline evaluation system using the Golden Set and Llama 3.2. All 30 questions were processed successfully, and the evaluation results were saved in `baseline_results.csv` under Release v0.1.