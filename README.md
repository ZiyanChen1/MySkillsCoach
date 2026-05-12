# MySkillsCoach 🎯

A Flask-based career readiness web platform that helps job seekers assess their fit for target roles through AI-powered resume analysis and personalized skill gap detection.

## 🚀 Features

- **Resume Parsing** — Automatically extracts skills, experience, and education from uploaded resumes using spaCy NLP
- **Dynamic Role Matching** — Pulls real-time job requirements via JSearch API for any target role
- **AI-Powered Gap Analysis** — Uses OpenAI to compare candidate skills against role requirements and identify gaps
- **Readiness Score** — Generates a personalized score showing how prepared the candidate is for the target role
- **Actionable Recommendations** — Suggests specific skills to develop with curated learning resources

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **NLP**: spaCy
- **APIs**: JSearch API (job postings), OpenAI API (analysis & recommendations)
- **Frontend**: HTML, CSS, JavaScript
- **Database**: SQLite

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

```bash
# Clone the repository
git clone https://github.com/zchen32-ui/MySkillsCoach.git
cd MySkillsCoach

# Install dependencies
pip install -r requirements.txt

# Download spaCy English model
python -m spacy download en_core_web_sm

# Set up environment variables
# Create a .env file in the root directory with:
# OPENAI_API_KEY=your_openai_key_here
# JSEARCH_API_KEY=your_jsearch_key_here

# Run the Flask application
python login.py
```

The app will be available at `http://localhost:5000`

## 📂 Project Structure

```
MySkillsCoach/
├── login.py              # Main Flask application
├── static/               # CSS, JavaScript, and static assets
├── templates/            # HTML templates (login, upload, analysis)
├── uploads/              # Sample resumes used for testing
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
