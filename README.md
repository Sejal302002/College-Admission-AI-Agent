
# College Admission Agent (RAG-Based)

## Overview
The College Admission Agent is an AI-powered solution that leverages Retrieval-Augmented Generation (RAG) to provide instant and accurate responses to student admission queries. 
It retrieves information from institutional databases and official sources regarding admission policies, eligibility criteria, courses, fees, and deadlines.

This project is built using IBM Cloud Lite services and IBM Granite model.

## Features
- Real-time query handling for students.
- Summarized and detailed admission information.
- Course selection and application guidance.
- FAQs and important deadlines retrieval.
- AI-powered natural language responses.

## Technology Stack
- Python 3.x
- IBM Cloud Lite Services
- IBM Granite Model
- Retrieval-Augmented Generation (RAG)
- Flask / FastAPI (for API deployment)
- LangChain / LlamaIndex (for document retrieval)
- Vector Database (e.g., FAISS / Pinecone / ChromaDB)

## Installation
1. Clone this repository:
   ```bash
   git clone <your-github-repo-link>
   cd college-admission-agent
   ```

2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate    # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the application:
   ```bash
   python app.py
   ```

## Usage
- Ask natural language questions like:
  - "What is the eligibility for B.Tech?"
  - "What are the admission deadlines for MBA?"
  - "How much is the application fee?"

## Future Scope
- Voice-enabled admission assistant
- AI-powered document verification
- Integration with multiple institutions

## License
This project is for educational and hackathon purposes.
