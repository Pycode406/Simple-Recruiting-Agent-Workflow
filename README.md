# LangGraph Resume Screening Workflow (PDF + Custom Job Description)

This repository demonstrates an automated, intelligent candidate screening pipeline built with **LangGraph** and **LangChain**. It showcases how to leverage Large Language Models (LLMs) to extract, analyze, and route resume applications based on experience levels and job requirements.

## Project Overview

Traditional keyword-based applicant tracking systems (ATS) often miss context. This proof-of-concept project implements an agentic, graph-based routing workflow that mimics a human recruitment screening process:

1. **Text Extraction**: The system parses an uploaded resume (PDF format) and cleans the extracted text.
2. **Dynamic Configuration**: Users paste any standard Job Description (JD) into an interactive text area in real time.
3. **Experience Categorization (Node 1)**: An LLM analyzes the resume and categorizes the candidate's background as `Entry-level`, `Mid-level`, or `Senior-level` based on structural evidence.
4. **Skillset Assessment (Node 2)**: The LLM evaluates the resume directly against the specific job description to determine whether there is a sufficient qualifications match (`Match` or `No Match`).
5. **Conditional Routing**: Depending on the extraction results, the application is automatically routed using the following rules:
   - **`Match`** → Shortlist for HR interview.
   - **`No Match` + `Senior-level`** → Escalate to a human recruiter for manual review.
   - **`No Match` + any other experience** → Send rejection notice.

---

## Graph Architecture

```mermaid
graph TD
    START[__start__] --> CatExp[Categorize Experience]
    CatExp --> Assess[Assess Skillset]
    Assess -->|Match| HR[Schedule HR Interview]
    Assess -->|No Match + Senior| Esc[Escalate to Recruiter]
    Assess -->|No Match + Other| Rej[Reject Application]
    HR --> END[__end__]
    Esc --> END
    Rej --> END

Installation & Setup
To run this project, make sure you have the required packages installed:

pip install langchain langchain_core langchain_community langgraph langchain_openai langchain_groq pypdf ipywidgets
LLM Configuration
This project supports OpenAI or Groq models (configured in this notebook to run via Groq API). Ensure you store your API Key in your workspace environment:

os.environ["GROQ_API_KEY"] = "your-groq-api-key"

Disclaimer
This repository is meant for educational and demonstration purposes only. Automated AI tools can contain biases or make incorrect assessments. It should not be used as the sole deciding factor in real-world recruitment decisions. ```
This repository is meant for educational and demonstration purposes only. Automated AI tools can contain biases or make incorrect assessments. It should not be used as the sole deciding factor in real-world recruitment decisions. ```

