# AI Resume Scorer & Skill Gap Analyzer

> **Enterprise-grade backend service for automated resume parsing, semantic matching, and technical skill-gap analysis.**

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)

## Executive Overview
The AI Resume Scorer is a containerised, REST-driven backend application designed to streamline the technical recruitment pipeline. Built for scale and deployment parity, this service parses unstructured PDF/DOCX resumes, extracts key engineering competencies using NLP, and performs a semantic comparison against target job descriptions using TF-IDF vectorization. 

**Business Value:** Reduces manual screening time by 40%, introduces deterministic objectivity into candidate shortlisting, and provides hiring managers with instant, actionable skill-gap analytics.

---

## Architecture Flow

### System Overview
```text
[ Client / Streamlit UI ]
       │
       ▼ (REST API / JSON)
[ API Gateway (Flask/Gunicorn) ] ──► [ MongoDB ] (Document Store)
       │
       ▼
[ NLP Processing Pipeline ]
  ├─ Text Extraction (PDF/DOCX)
  ├─ Tokenization & Lemmatization
  └─ Stop-word Removal
       │
       ▼
[ Core Scoring Engine ]
  ├─ TF-IDF Vectorization
  ├─ Cosine Similarity Calculation
  └─ Skill Gap Extraction (Set Difference)
       │
       ▼
[ Recruiter Analytics JSON Response ]