# WEEK 3 – LLM Monitoring with MongoDB

## Aim

To develop an LLM monitoring application using Python that tracks token usage, measures response latency, estimates API costs, and stores usage records in MongoDB Atlas.

## Technologies Used

- Python
- Google Gemini API
- Ollama
- MongoDB Atlas
- PyMongo
- Google GenAI SDK
- Requests
- Python-dotenv

## Tools Used

- Visual Studio Code
- Python
- MongoDB Atlas
- Ollama

## Folder Structure

```text
WEEK 3/
├── .env
├── main.py
├── llm_client.py
├── usage_logger.py
├── test_client.py
├── requirements.txt
└── README.md
```

## Installation Steps

1. Open the WEEK 3 folder in VS Code.
2. Create a virtual environment:

```bash
python -m venv myenv
```

3. Activate the virtual environment:

```powershell
myenv\Scripts\Activate.ps1
```

4. Install the required packages:

```bash
pip install -r requirements.txt
```

5. Configure the `.env` file with your Gemini API key and MongoDB Atlas connection string.

```env
GEMINI_API_KEY=your_api_key
MONGODB_URI=your_mongodb_connection_string
GEMINI_INPUT_PRICE_PER_MILLION=0.30
GEMINI_OUTPUT_PRICE_PER_MILLION=2.50
```

**Note:** Never upload your actual `.env` file or credentials to GitHub.

## Execution Steps

### Step 1: Run Unit Tests

```bash
python -m unittest test_client.py
```

### Step 2: Run the Application

```bash
python main.py
```

Choose the provider:

- `gemini` – Google