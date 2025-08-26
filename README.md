
# College Admission Agent (RAG-Based)

## Overview
The **College Admission Agent** is an AI-powered assistant designed to simplify and enhance the student admission process.  
Using **Retrieval-Augmented Generation (RAG)**, it retrieves and summarizes real-time data on admission policies, eligibility criteria, course options, fees, and important deadlines.  

This project leverages **IBM Cloud Lite Services** and the **IBM Granite Model** to provide accurate and instant responses to student queries.

---

## Features
- Instant answers to admission-related queries.
- Course selection guidance and eligibility checks.
- Fee structure details and deadline reminders.
- Summarized and detailed information retrieval.
- Built with IBM Cloud Lite and Granite AI.

---

## Technology Stack
- **Programming Language:** Python 3.x  
- **AI & NLP:** IBM Granite, LangChain, Retrieval-Augmented Generation (RAG)  
- **Framework:** Flask / FastAPI  
- **Database:** FAISS / ChromaDB / Pinecone (Vector Database)  
- **Cloud Services:** IBM Cloud Lite, Watsonx AI Studio  

---

## Installation

### 1. Clone Repository
```bash
git clone <your-github-repo-link>
cd college-admission-agent
```

### 2. Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run Application
```bash
python app.py
```

---

## Usage
Once the application is running, students can ask:
- "What are the eligibility criteria for B.Tech?"
- "What is the last date to apply for MBA?"
- "What is the fee structure for B.Des?"

---

## Project Structure
```
college-admission-agent/
│
├── app.py                  # Main application
├── requirements.txt        # Python dependencies
├── README.md               # Project documentation
└── data/                   # Admission data sources (if any)
```

---

## Certifications
- [[IBM Getting Started with AI - Credly Certificate](https://www.credly.com/users/your-certificate-link)](https://www.credly.com/earner/earned/share/55ba1791-0c8d-49d6-a180-b950f9873301)

---

## Future Scope
- Voice-enabled assistant for admissions.
- AI-based document verification.
- Integration with multiple universities.

---

## License
This project is for educational and hackathon purposes only.
