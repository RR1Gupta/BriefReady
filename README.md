<div align="center">

# BriefReady

### Turn scattered client messages into clear, actionable project briefs.

**Understand the request. Find the gaps. Get everyone on the same page before development begins.**

<br />

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Web%20App-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![AI](https://img.shields.io/badge/AI-Gemini-8E75B2?style=flat-square)](https://ai.google.dev/)
[![Database](https://img.shields.io/badge/Database-SQLite%20%7C%20PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

</div>

---

## The idea

Client requirements often arrive through informal messages: a few lines on WhatsApp, incomplete details, unclear expectations, or features that have not been discussed yet.

That can lead to misunderstandings, repeated conversations, and avoidable rework.

**BriefReady helps developers turn those messages into a structured project brief.** It uses AI to identify requirements, highlight uncertainty, and prepare simple questions that clients can answer through a shareable link.

## How it works

1. **Paste the request** — A developer signs in and adds the client's original project message.
2. **Analyse with AI** — BriefReady reviews the message and organises requirements into confirmed, unclear, and missing items.
3. **Review the brief** — The developer can inspect source evidence, review possible conflicts, and re-check the analysis.
4. **Share with the client** — Create a client-facing link and let the client answer the outstanding questions.
5. **Track progress** — View submitted answers and see which questions still need attention.

## Key features

| Feature | What it does |
| --- | --- |
| AI requirement analysis | Uses the Gemini API to extract project requirements from a client's message. |
| Requirement status | Separates confirmed, unclear, and missing information. |
| Source evidence | Keeps a matching excerpt from the original request for confirmed requirements. |
| Follow-up questions | Helps identify details the client still needs to clarify. |
| Standard checks | Adds prompts about completion criteria, domain and hosting, content, SEO, revisions, assets, and mobile support when they are not already covered. |
| Conflict review | Highlights possible conflicts and lets the developer mark them as resolved. |
| Client response page | Gives clients a separate link to review and answer questions. |
| Developer dashboard | Keeps briefs organised behind a developer account. |
| Email verification | Uses emailed one-time codes for account creation and password reset. |
| Persistent storage | Supports SQLite locally and PostgreSQL for deployment. |

## Technology

- **Backend:** Python, Flask
- **Frontend:** HTML, CSS, JavaScript
- **AI:** Google Gemini API
- **Database:** Flask-SQLAlchemy, SQLite / PostgreSQL
- **Authentication:** Password hashing, session-based sign-in, email verification codes
- **Deployment support:** Gunicorn

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/RR1Gupta/BriefReady.git
cd BriefReady
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
SECRET_KEY=replace_with_a_long_random_secret
DATABASE_URL=
```

- Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).
- Keep your real `.env` file private. Never commit API keys or secret values.
- Leave `DATABASE_URL` empty to use the local SQLite database.
- For PostgreSQL deployment, set `DATABASE_URL` to your database connection string.

**Email setup:** Email verification and client notifications require the application's mail endpoint settings, `MAIL_URL` and `MAIL_SECRET`. Configure these securely in your environment if email functionality is needed.

### 5. Start the application

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

## Live demo

**Try BriefReady:** [https://briefready-42oq.onrender.com/](https://briefready-42oq.onrender.com/)

The hosted application is deployed on Render. Availability and features that depend on external services (such as Gemini and email) may depend on their environment configuration.

## Deployment

The application is deployed on Render and can also be deployed to another Python web-service platform.

- **Build command:** `pip install -r requirements.txt`
- **Start command:** `gunicorn app:app`
- Set `GEMINI_API_KEY` and a persistent `SECRET_KEY` in the hosting platform's environment settings.
- Set `DATABASE_URL` to a PostgreSQL connection string for persistent hosted database storage.
- Configure `MAIL_URL` and `MAIL_SECRET` for email delivery.

Do not place secret keys directly in source code or publish them in the repository.

## Current scope and limitations

BriefReady is a working project in development, not a complete project-management or contract platform.

- AI-generated requirements and questions should be reviewed by the developer; results can be incomplete or inaccurate.
- A requirement marked confirmed depends on finding matching wording in the original request. This is source evidence, not proof that the client has formally approved it.
- Client answers are collected through the shared brief; a full two-sided approval and sign-off workflow is not currently implemented.
- Automatic follow-up questions and automatic email notifications for every new client answer or question are not currently implemented.
- Email-dependent features need a correctly configured mail service.
- The application does not replace direct discussion, agreements, or professional judgement.

## Privacy and security notes

- Do not paste passwords, payment details, or other sensitive personal information into client requests.
- Keep API keys, database credentials, mail secrets, and the developer's private brief links confidential.
- Use HTTPS and secure environment variables when deploying publicly.
- Review the hosting provider's database backups and access controls before using the app with real client information.

## Project information

**Project:** BriefReady  
**Developer:** Riya Rajkumar Gupta  
**Repository:** [RR1Gupta/BriefReady](https://github.com/RR1Gupta/BriefReady)

---

<div align="center">

**Clear requirements. Fewer assumptions. Better project conversations.**

Made with Python, Flask, and Gemini.

</div>
