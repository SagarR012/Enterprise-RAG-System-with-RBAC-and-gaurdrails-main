# Enterprise RAG System with RBAC & Guardrails

A secure Retrieval-Augmented Generation (RAG) system for enterprise document Q&A with role-based access control and PII protection guardrails. Built for compliance-sensitive environments like healthcare and finance.

## 🎯 Project Overview

This system demonstrates how to build a production-ready RAG pipeline that enforces access control at the database level and automatically redacts sensitive information before presenting answers to users.

### Key Features

- **Role-Based Access Control (RBAC)**: Access restrictions enforced via ChromaDB metadata filtering—documents are filtered *before* reaching the LLM
- **PII Redaction Guardrails**: Automatic detection and redaction of SSN, phone numbers, emails, and dates of birth
- **Real Medical Data**: 4,999 clinical transcriptions from the [MT Samples dataset](https://www.kaggle.com/datasets/tboyle10/medicaltranscriptions) on Kaggle
- **Compliance-Ready Architecture**: Designed for HIPAA and other regulatory requirements

## 🏗️ Architecture

```
User Query + Role
       │
       ▼
  RBAC Filter  ←── Role → Access Level Whitelist
       │
       ▼
ChromaDB Retriever (metadata filter: access_level $in [allowed_levels])
       │
       ▼
Retrieved Documents (only accessible to user's role)
       │
       ▼
LLM Generation (Llama 3.1 via Groq API)
       │
       ▼
Guardrails Pipeline
   ├── PII Detection → redact SSN, phone, email, DOB
   └── Unsafe Content → block harmful keywords
       │
       ▼
Safe, Role-Filtered Answer + Audit Log
```

## 🔐 Access Control Matrix

| Role          | Public | Confidential | Top Secret |
|---------------|--------|--------------|------------|
| Receptionist  | ✓      | ✗            | ✗          |
| Nurse         | ✓      | ✓            | ✗          |
| Doctor        | ✓      | ✓            | ✓          |
| Admin         | ✓      | ✓            | ✓          |

**Access levels are mapped based on medical specialty:**
- **Public**: General Medicine, HR policies, onboarding docs
- **Confidential**: Radiology, Neurology, Orthopedic, Gastroenterology
- **Top Secret**: Surgery, Cardiovascular, Obstetrics/Gynecology, Psychiatry

## 📦 Tech Stack

- **LangChain**: Orchestration framework for RAG pipeline
- **ChromaDB**: Vector database with metadata filtering for RBAC
- **HuggingFace Embeddings**: `all-MiniLM-L6-v2` for document vectorization
- **Groq API**: Fast inference with Llama 3.1 model
- **Python**: pandas, regex for data processing and PII detection

## 🚀 Setup & Installation

### Prerequisites

- Python 3.10+
- Google Colab account (or local Jupyter environment)
- Groq API key ([get one free at console.groq.com](https://console.groq.com))
- MT Samples dataset from Kaggle

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/enterprise-rag-rbac.git
cd enterprise-rag-rbac
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Download the dataset**
- Go to [Kaggle MT Samples](https://www.kaggle.com/datasets/tboyle10/medicaltranscriptions)
- Download `mtsamples.csv`
- Place it in the project root or upload to Colab

4. **Set up API keys**

**In Google Colab:**
- Click the 🔑 icon in the left sidebar
- Add a secret named `GROQ_API_KEY`
- Paste your API key and toggle it ON

**In local environment:**
```bash
export GROQ_API_KEY="your_api_key_here"
```

5. **Run the notebook**
- Open `rag.ipynb` in Colab or Jupyter
- Run all cells sequentially

## 📊 Usage Examples

### Query 1: Receptionist (Blocked)
```python
hospital_rag_query(
    question="What is the indication for hemicraniectomy and what was the surgical approach?",
    role="receptionist"
)
```
**Output**: `"I don't have access to that information."`

**Why**: Receptionist clearance only allows PUBLIC documents. Brain surgery records are TOP_SECRET.

---

### Query 2: Doctor (Access Granted)
```python
hospital_rag_query(
    question="What is the indication for hemicraniectomy and what was the surgical approach?",
    role="doctor"
)
```
**Output**: `"The indication for hemicraniectomy was severe traumatic brain injury and increased intracranial pressure. The surgical approach was a large left-sided hemicraniectomy, which was a life-saving procedure."`

**Why**: Doctor has TOP_SECRET clearance. ChromaDB retrieved surgery documents and LLM generated the answer.

---

### Query 3: PII Redaction (if patient data contains SSN/phone)
If a medical note contains: `"Patient John Doe (SSN: 123-45-6789, Phone: 555-867-5309)"`

Guardrails automatically redact it to: `"Patient John Doe (SSN: [REDACTED-SSN], Phone: [REDACTED-Phone])"`

## 🧪 How RBAC Works

1. **Metadata Tagging**: Each document chunk is tagged with `access_level` during ingestion
2. **Role Mapping**: Each role maps to a whitelist of allowed access levels
3. **Query-Time Filtering**: ChromaDB's `where` clause filters chunks before similarity search
4. **Zero Leakage**: The LLM never sees documents outside the user's clearance—no prompt engineering needed

**Key insight**: RBAC is enforced at the *retrieval* layer, not at the LLM layer. This is architecturally superior because:
- No risk of prompt injection bypassing access control
- Reduced context window usage (only relevant docs sent to LLM)
- Audit trail at database level

## 🛡️ Guardrails Implementation

PII detection uses regex patterns:
```python
pii_patterns = {
    "SSN":   r"\b\d{3}-\d{2}-\d{4}\b",
    "Phone": r"\b\d{3}-\d{3}-\d{4}\b",
    "DOB":   r"\b\d{2}/\d{2}/\d{4}\b",
}
```

For production systems, consider:
- [Presidio](https://microsoft.github.io/presidio/) for advanced PII detection
- [Guardrails AI](https://www.guardrailsai.com/) for ML-based content moderation
- Custom NER models fine-tuned on medical text

## 📈 Performance Metrics

- **Dataset**: 4,999 medical transcriptions
- **Chunks**: 730 after splitting (500 chars, 50 overlap)
- **Embedding Model**: all-MiniLM-L6-v2 (384 dimensions)
- **Vector DB Size**: ~2.8 MB
- **Average Query Time**: ~2-3 seconds (includes LLM generation)

## 🔮 Future Enhancements

- [ ] Add audit logging to database (who queried what, when)
- [ ] Implement fine-grained permissions (department-level access)
- [ ] Add support for temporal access (time-limited document access)
- [ ] Integrate with enterprise SSO (SAML/OAuth)
- [ ] Deploy as FastAPI service with authentication middleware
- [ ] Add Streamlit UI for non-technical users

## 📝 License

MIT License - feel free to use this for learning, portfolio projects, or as a starting point for production systems.

## 🙏 Acknowledgments

- **Dataset**: [Medical Transcriptions on Kaggle](https://www.kaggle.com/datasets/tboyle10/medicaltranscriptions) by tboyle10
- **LangChain**: For the RAG orchestration framework
- **Groq**: For providing fast, free LLM inference

## 📬 Contact

**Rix**  
[LinkedIn](https://www.linkedin.com/in/ankit-karmakar-287605323/) | [GitHub](https://github.com/rixssen)

---

**⭐ If this project helped you, please star the repo!**
