# AMKID — AI Manipulation & Knowledge Integrity Detector

AMKID is a web prototype that analyzes text and images for signals of AI generation and manipulation. It returns a summary, individual signals, and a Trust Score from 0 to 100. The score is a heuristic based on model outputs. Verify individual claims against independent sources.

![AMKID web interface](img/sample.jpg)

## What it does

- **Text analysis** estimates AI generation, manipulation, and emotional intensity and comments on individual claims.
- **Image analysis** estimates AI generation and manipulation risk, lists visual anomalies, and summarizes the findings.
- **History** lets users revisit and delete previous analyses. The FastAPI backend stores results in PostgreSQL.

The interface uses React, TypeScript, and Vite. The Python backend uses FastAPI and SQLAlchemy. The analysis pipeline integrates OpenAI, with optional ZeroGPT text detection and Hugging Face image detection. The score combines weighted signals and applies penalties for flagged phrases or visual anomalies.

## Run locally

Use Python 3.10 or later, Node.js 22.12 or later, and a running PostgreSQL instance. Create an empty PostgreSQL database named `amkid` and use a local database account that can create tables in it.

From the repository root, create `back-end/.env` and replace the placeholders:

```dotenv
DB_HOST=localhost
DB_PORT=5432
DB_NAME=amkid
DB_USER=your_local_database_user
DB_PASSWORD=your_local_database_password
OPENAI_API_KEY=your_openai_api_key
```

You can also configure `ZEROGPT_API_KEY` and `HF_API_KEY` to enable the corresponding detectors. Use the prototype with local test accounts and sample content.

Start the backend:

```sh
cd back-end
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --port 8000
```

The API docs are available at <http://localhost:8000/docs>. Check startup with `curl http://localhost:8000/health`.

From the repository root in another terminal, start the frontend:

```sh
cd front-end/amkid-verifier
npm ci
npm run dev
```

Open the URL Vite prints, register a local test account, and submit a text sample or image. The frontend defaults to `http://localhost:8000`. Set `VITE_API_URL` in the frontend environment if you use a different backend URL.

## Example text analysis

Send `{"content":"Our office opens at 9 a.m."}` to `POST /analyze-text` after signing in. The following example illustrates the response format. Model outputs vary with the text and provider responses.

```json
{
  "trust_score": 72,
  "ai_likeliness": 0.3,
  "manipulation_score": 0.05,
  "emotion_intensity": 0.1,
  "claims_evaluation": [
    {
      "text": "The office opens at 9 a.m.",
      "true_likeliness": 0.6,
      "comment": "Check the office's published hours."
    }
  ],
  "dangerous_phrases": [],
  "summary": "The text announces an opening time."
}
```
