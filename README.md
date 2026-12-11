# MySkillsCoach 🎯

A Flask-based career readiness web platform that helps job seekers assess their fit for target roles through AI-powered resume analysis and personalized skill gap detection.

## 🚀 Features

- **Resume Parsing** — Automatically extracts skills, experience, and education from uploaded resumes using spaCy NLP
- **Dynamic Role Matching** — Pulls real-time job requirements via JSearch API for any target role
- **AI-Powered Gap Analysis** — Uses a large language model (Llama 3.3 70B through the Groq API) to compare candidate skills against role requirements and identify gaps
- **Readiness Score** — Generates a personalized score showing how prepared the candidate is for the target role
- **Actionable Recommendations** — Suggests specific skills to develop with curated learning resources

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **NLP**: spaCy
- **APIs**: JSearch API (job postings), Groq API with Llama 3.3 70B (analysis & recommendations)
- **Frontend**: HTML, CSS, JavaScript
- **Database**: SQLite (created automatically on first run)
- **Resume files**: pdfplumber (PDF), python-docx and mammoth (Word)

## 👥 Team

This is a collaborative team project developed as part of the University of the Pacific MSBA program (Spring 2026).

### My Contributions (Ziyan Chen)

- Built the core application framework for the three main user-facing pages (login, resume upload, and skill analysis)
- Implemented backend logic and integrated frontend templates with the Flask application
- Conducted end-to-end functional testing using diverse resume samples across multiple formats (PDF, DOCX) to validate parsing accuracy and system robustness
- Designed the project presentation deck and supporting documentation for faculty review

### Team Members

- **Ziyan Chen** ([@zchen32-ui](https://github.com/zchen32-ui))
- **Vaishnavi Ram** ([@Vaishnaviram1026](https://github.com/Vaishnaviram1026))

## 📖 How to Run

Tested with Python 3.13. All package versions are pinned in `requirements.txt`, including the spaCy English model.

**1. Get the code**

```bash
git clone https://github.com/ZiyanChen1/MySkillsCoach.git
cd MySkillsCoach
```

**2. Create an environment and install the packages**

Windows (PowerShell):

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**3. Add your API keys**

Copy `.env.example` to a new file named `.env` and fill in your own keys. `.env` is listed in `.gitignore`, so the keys never go to GitHub.

| Variable | What it is for | Needed? |
|---|---|---|
| `GROQ_API_KEY` | Finds the required skills for a role and writes the gap analysis | Yes, for the AI features |
| `JSEARCH_API_KEY` | Pulls live job postings for the chosen role | Optional; without it, the app uses built-in role hints |
| `SECRET_KEY` | Signs the login session | Recommended; without it, a random key is made at each start and users are logged out after a restart |
| `FLASK_DEBUG` | `1` turns on Flask debug mode for development | Optional; leave `0` |

**4. Run the app**

```bash
python login.py
```

Open `http://127.0.0.1:5000`.

**Expected result:** create an account (the password needs 8+ characters with an uppercase letter, a lowercase letter, a number and a special character), choose a career goal, and upload a PDF or Word resume of up to 5 MB. The app shows the required skills for that role, marks the ones found in your resume, and, after you confirm your levels, shows a readiness score with a gap analysis. Without `GROQ_API_KEY`, the app still runs and shows a notice on the upload page, but the skill list and gap analysis stay empty.

## 🔒 Privacy

- Uploaded resumes are saved in `uploads/`, which is created when the app runs and is listed in `.gitignore`. Do not commit resumes: they contain names, emails and phone numbers.
- Passwords are stored only as hashes.
- Upload size is limited to 5 MB, only PDF and Word files are accepted, and the career goal must come from the app's list.

## 📂 Project Structure

```
MySkillsCoach/
├── login.py              # Main Flask application
├── requirements.txt      # Pinned package versions
├── .env.example          # Template for API keys (copy to .env)
├── static/               # CSS, JavaScript, and static assets
├── templates/            # HTML templates (login, upload, analysis)
├── .gitignore
├── MySkillCoach.pdf      # Detailed project documentation
└── PROJECT_SCOPE.pdf     # Project scope and requirements
```

## 📄 Documentation

- [Project Scope](./PROJECT_SCOPE.pdf) — Initial project requirements and goals
- [Full Documentation](./MySkillCoach.pdf) — Detailed system design and implementation

## 📌 Project Status

This project was completed as a team capstone deliverable for the MSBA program. It is currently archived as a portfolio project.

---

*Built with ❤️ by the MySkillsCoach team*
