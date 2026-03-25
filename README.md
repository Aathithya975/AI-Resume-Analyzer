# 📄 AI Resume Analyzer

A mini project that uses Python + Flask to analyze resumes (PDF, DOCX, TXT) and provide:
- ✅ **ATS Score** – how resume-friendly your file is
- 🎯 **Job Match Score** – how well your resume matches the selected role
- 🔍 **Skill Gap Analysis** – what skills you're missing
- 💡 **Improvement Suggestions** – actionable tips
- 🏷️ **Section Detection** – checks for Education, Experience, Skills, etc.

---

## 🗂️ Project Structure

```
AI-Resume-Analyzer/
├── app.py                  # Flask main application
├── requirements.txt        # Python dependencies
├── templates/
│   └── index.html          # Frontend UI
├── static/
│   ├── css/style.css       # Styling
│   └── js/main.js          # Frontend logic
├── utils/
│   ├── resume_parser.py    # PDF/DOCX/TXT parser
│   └── analyzer.py         # AI analysis logic
└── uploads/                # Temp upload folder (auto-created)
```

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/your-username/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer
```

### 2. Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the app
```bash
python app.py
```

### 5. Open browser
```
http://localhost:5000
```

---

## 🧠 Features

| Feature | Description |
|---|---|
| Multi-format support | Upload PDF, DOCX, or TXT resumes |
| ATS Score | Algorithmic score based on keywords, sections, length |
| Job Match | Compares resume against 10 job role profiles |
| Skill Gap | Shows missing technical skills for the target role |
| Suggestions | Lists actionable improvements |
| Drag & Drop | Drag and drop file upload UI |

---

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **Parsing**: PyPDF2, python-docx
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Analysis**: Custom NLP logic (no external API needed)

---

## 📌 Supported Job Roles

- Software Engineer
- Data Scientist
- Frontend Developer
- Backend Developer
- Full Stack Developer
- DevOps Engineer
- Machine Learning Engineer
- Android Developer
- Data Analyst
- Cloud Engineer

---

## 📸 Screenshot

> Upload your resume → Select job role → Get instant AI analysis!

---

## 👨‍💻 Author

Made as a mini project for learning Flask + AI integration.

---

## 📄 License

MIT License
