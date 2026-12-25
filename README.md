# ExamBot AI

Turn a syllabus or course notes into a revision plan. Upload a PDF or DOCX, ask which topics deserve attention, then use follow-up questions to check your understanding.

![exambot-ai local interface](interface.png)

*Local interface preview without a connected backend.*

## Request flow

```mermaid
flowchart LR
    Browser -->|POST /upload| Flask
    Flask --> Text[pypdf or python-docx]
    Browser -->|POST /chat| Flask
    Flask -->|Prompt and context| Groq
    Groq -->|Streaming answer| Flask
    Flask --> Browser
```

The Flask app serves the HTML interface and provides history and clear routes. The Groq client defaults to `llama-3.3-70b-versatile`.

## Local setup · PowerShell

With Python installed, run from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Set GROQ_API_KEY in the local .env file. Keep it private. Change GROQ_MODEL if your account uses another supported model. Start with `.\.venv\Scripts\python.exe run_server.py` and open http://127.0.0.1:5000.

## Try it

Upload a short, non-sensitive syllabus and ask: “Rank the topics by revision priority and give me one practice question per topic.” Check the response against the document, then try a follow-up and open history.

## Limits and next steps

Text extraction may miss scanned pages. Document content can reach Groq and history may remain on disk. Use only material you have permission to share. Topic priorities are estimates, not exam predictions. Verify answers with course sources.

Next: page citations, OCR for scans and automated extraction tests.

**Author:** Prishu Baranwal
