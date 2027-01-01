# BriefReady V6 (team Nischit)
Turns a client request into a checked brief with source proof and a live client link.

## Run (Windows)
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt
    copy .env.example .env     (then add your Gemini API key)
    python app.py              (open http://127.0.0.1:5000)

## Deploy
Start command: `gunicorn app:app`. Set the variables from .env.example on the host.
Set DATABASE_URL to the Supabase connection string (starts with postgresql://), otherwise a local SQLite file is used.

## Not built yet
Follow-up questions, two-sided approval, automatic email on new answers or questions.

## AI disclosure
AI tools were used to generate the initial code and plan. The AI feature uses the Gemini API.
