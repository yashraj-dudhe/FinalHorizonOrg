# HorizonAI - Natural Language to Pandas Query Platform

## Problem Statement

Data analysis often requires technical expertise in Excel, Tableau, Power BI, Python and pandas, creating a barrier for non-technical users who need insights from their data. HorizonAI bridges this gap by allowing users to query CSV/Excel files using natural language, automatically generating and executing pandas code to deliver results instantly.

## Users & Context

- **Target Users**: Manufacturing Industry, Pharma Industry, Business analysts, data enthusiasts, and non-technical stakeholders who need to extract insights from tabular data without software/coding knowledge
- **Context**: Web-based platform where users upload datasets (CSV/Excel) and ask questions in plain English to receive data insights, visualizations, and statistical analysis

## Solution Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              HorizonAI Architecture                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────┐         ┌─────────────────┐         ┌─────────────────┐   │
│   │   React     │  REST   │    FastAPI      │   API   │   Groq LLM      │   │
│   │   Frontend  │◄──────► │    Backend      │◄──────► │  (Llama 3.3     │   │
│   │             │         │                 │         │    70B)         │   │
│   └─────────────┘         └────────┬────────┘         └─────────────────┘   │
│                                    │                                        │
│                                    ▼                                        │
│                           ┌─────────────────┐                               │
│                           │    Supabase     │                               │
│                           │  (Auth + DB)    │                               │
│                           └─────────────────┘                               │
│                                                                             │
│   Components:                                                               │
│   • Query Processor: Converts NL queries to pandas code                     │
│   • Entity Classifier: Smart extraction of entities from queries            │
│   • Fuzzy Matcher: Handles misspellings and column name variations          │
│   • Chart Visualization: Renders data visualizations                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Setup & Run

### Prerequisites
- Python 3.8+
- Node.js 16+
- Groq API Key (user-provided)
- Supabase account (for authentication and logging)

### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create .env file with required variables
# SUPABASE_URL=your_supabase_url
# SUPABASE_ANON_KEY=your_supabase_anon_key
# SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
# SUPABASE_JWT_SECRET=your_jwt_secret
# ENCRYPTION_KEY=your_encryption_key

# Run the backend
uvicorn backend_api:app --reload --port 8000
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Create .env file with required variables
# REACT_APP_SUPABASE_URL=your_supabase_url
# REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key

# Run the frontend
npm start
```

The application will be available at `http://localhost:3000` with the backend API at `http://localhost:8000`.

## Demo
Deployment link: https://full-jet.vercel.app

## Models & Data

### AI Model
- **Model**: Llama 3.3 70B Versatile (via Groq API)
- **Provider**: Groq Cloud
- **License**: Llama 3.3 Community License
- **Usage**: Natural language to pandas code generation

### Data Sources
- **User-uploaded data**: CSV and Excel files uploaded by users (not stored permanently, processed in-memory)
- **No pre-trained datasets**: The system works with user-provided data only

### Third-Party Services
- **Supabase**: Authentication and query logging (PostgreSQL-based)
- **Groq API**: LLM inference for code generation

## Evaluation & Guardrails

### Code Safety
- **Sandboxed Execution**: Generated pandas code runs in a restricted environment
- **Dangerous Pattern Detection**: Blocks potentially harmful operations including:
  - `import`, `exec`, `eval`, `open`, `subprocess`
  - System access via `os.`, `sys.`, `shutil.`
  - File operations and network calls
- **Whitelisted Functions**: Only safe pandas, numpy, and Python built-in functions are allowed

### Query Processing
- **Fuzzy Matching**: Handles typos and variations in column names
- **Entity Classification**: Distinguishes between query terms and data categories
- **Low Temperature Generation**: Uses temperature=0.1 for consistent, deterministic code output

### Rate Limiting
- Respects Groq API rate limits with user-friendly error messages
- Retry logic with exponential backoff for transient failures

## Known Limitations & Risks

### Limitations
- **File Storage**: Uploaded files are stored in-memory only; data is lost on server restart
- **File Size**: Large files may impact performance due to in-memory processing
- **Query Complexity**: Very complex analytical queries may not be accurately translated
- **Visualization**: Limited to basic chart types available in the frontend

### Risks
- **API Key Security**: User API keys are encrypted but stored in the database
- **Code Execution**: Despite safeguards, generated code execution carries inherent risks
- **LLM Hallucination**: Generated code may occasionally be incorrect or produce unexpected results
- **No Offline Mode**: Requires internet connectivity for LLM inference

## Team

| Name | Role | Contact |
|------|------|---------|
| Babusha | Frontend Developer | babushakolhe2226@gmail.com |
| Yashraj | Backend Developer | yashraj.dudhe110@gmail.com |

