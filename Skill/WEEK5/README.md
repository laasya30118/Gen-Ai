# WEEK 5 – Token Economics: Cost and Rate-Limit Budgeting

## 1. Aim

To develop a Python budgeting application that estimates token consumption, calculates API costs, checks provider rate limits, and evaluates daily and monthly budget constraints.

## 2. Technologies Used

- Python
- Python-dotenv
- Environment Variables (.env)
- Dataclasses
- Unit Testing (unittest)

## 3. Project Structure

```text
WEEK 5/
├── budget.py
├── test_budget.py
├── requirements.txt
├── .env
└── README.md
```

## 4. Installation

Install the required dependency:

```bash
pip install -r requirements.txt
```

## 5. Configuration

The `.env` file contains configurable planning values:

- Input and output token prices
- Requests per day
- Average input and output tokens
- Peak requests per minute
- RPM and TPM limits
- Daily and monthly budgets
- Safety margin percentage

## 6. Implementation

1. Load configuration values from `.env`.
2. Create the `FeatureBudget` class.
3. Calculate daily input and output tokens.
4. Estimate daily and monthly API costs.
5. Calculate peak RPM and TPM with a safety margin.
6. Check rate limits and budget constraints.
7. Display PASS or REVIEW results.
8. Generate a final planning recommendation.

## 7. Execution

Run the budget planner:

```bash
python budget.py
```

Run automated tests:

```bash
python -m unittest -v test_budget
```

## 8. Output

The application displays:
- Daily input, output and total tokens.
- Estimated daily and monthly costs.
- Peak RPM and TPM with safety margin.
- RPM, TPM and budget check results.
- Final planning recommendation.

## 9. Testing

Four automated tests were executed successfully:

1. Cost estimation.
2. Capacity checks.
3. RPM limit failure.
4. Monthly budget failure.

**Result: All 4 tests passed successfully.**

## 10. Result

Successfully implemented a Token Economics and Budgeting application using Python. The application estimates token usage and API costs, evaluates rate limits, checks budget constraints and generates a planning recommendation.