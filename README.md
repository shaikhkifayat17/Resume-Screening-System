# 📄 Resume Screening System

## 📌 Project Overview

The **Resume Screening System** is a web-based application designed to simplify the recruitment process by automatically analysing and screening resumes.

The system extracts important information from uploaded resumes, such as skills, education, qualifications, and experience. It compares the resume content with a given job description and generates a matching score to help recruiters identify relevant candidates.

This project aims to reduce manual work and make the resume screening process faster and more organised.

## 🎯 Problem Statement

Recruiters often receive hundreds of resumes for a single job opening. Manually checking every resume is time-consuming and requires significant effort.

It is also difficult to identify the most suitable candidates quickly.

The Resume Screening System addresses this problem by using Natural Language Processing (NLP) and text similarity techniques to analyse resumes and compare them with job requirements.

## 🚀 Objectives

- Automate the initial resume screening process.
- Extract important information from resumes.
- Identify candidate skills and qualifications.
- Compare resumes with job descriptions.
- Generate resume matching scores.
- Help recruiters organise and shortlist resumes for further review.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Flask | Backend web framework |
| HTML | Web page structure |
| CSS | Web page styling |
| Bootstrap | Responsive user interface |
| NLTK / spaCy | Natural Language Processing |
| PyPDF2 / pdfplumber | PDF text extraction |
| python-docx | DOCX text extraction |
| Scikit-learn | TF-IDF and Cosine Similarity |
| SQLite | Database |
| VS Code | Development environment |

## ⚙️ Key Features

- Resume upload functionality.
- PDF and DOCX resume text extraction.
- Resume content analysis.
- Skill and keyword identification.
- Job description comparison.
- Resume matching score generation.
- Organised screening results.

## 🔄 Working Process

1. Recruiter uploads candidate resumes.
2. Recruiter enters the job description.
3. System extracts text from the uploaded resumes.
4. NLP techniques process the extracted text.
5. System compares resumes with job requirements.
6. A matching score is generated.
7. Recruiter reviews the results and makes the final decision.

## 📂 Project Structure

```text
Resume-Screening-System/
│
├── app.py
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
├── uploads/
│
├── database/
│
├── requirements.txt
│
└── README.md
```

*Note: This is a suggested project structure. Update it according to your actual files.*

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Resume-Screening-System.git
```

### Step 2: Open Project Folder

```bash
cd Resume-Screening-System
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python app.py
```

### Step 5: Open in Browser

```text
http://127.0.0.1:5000/
```

## 📊 Expected Outcome

The system will provide an organised list of resumes with matching scores based on the job description. It will help recruiters reduce repetitive screening work and identify relevant applications for further manual evaluation.

## 🔮 Future Scope

- Integration with AI-based resume analysis.
- Advanced skill extraction.
- Candidate ranking based on job requirements.
- Support for additional resume formats.
- Integration with recruitment platforms.
- Improved fairness and bias monitoring.

## 👨‍💻 Project Information

**Project Name:** Resume Screening System

**Project Type:** Mini Project

**Domain:** Artificial Intelligence and Machine Learning

**Language:** Python

## ⚠️ Disclaimer

This system is designed to assist recruiters in the initial resume screening process. Matching scores should not be treated as final hiring decisions. Human review is necessary to evaluate candidates fairly.

---

⭐ If you find this project useful, feel free to explore and contribute!
