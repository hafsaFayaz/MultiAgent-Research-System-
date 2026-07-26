# MultiAgent-Research-System-
# 🔬 Multi Research System

An autonomous **multi-agent AI research system** that uses specialized AI agents to search, analyze, write, and review research content automatically.

The system simulates a team of AI researchers where each agent has a dedicated role:
- 🔍 Search Agent → Finds relevant information from the web
- 📄 Reader Agent → Extracts and analyzes useful content
- ✍️ Writer Agent → Generates structured research reports
- 🧐 Critic Agent → Reviews and improves report quality

Built using **LangChain, LangGraph, Mistral AI, and Streamlit**, this project demonstrates agent collaboration, LLM orchestration, and automated research workflows.

---

## 🚀 Features

✅ Multi-agent AI architecture  
✅ Automated research pipeline  
✅ Web information gathering  
✅ Content extraction and analysis  
✅ AI-generated research reports  
✅ AI-powered quality evaluation  
✅ Interactive Streamlit interface  
✅ Downloadable research reports  

---

## 🏗️ System Architecture

```
User Topic
    |
    ↓
🔍 Search Agent
    |
    ↓
📄 Reader Agent
    |
    ↓
✍️ Writer Agent
    |
    ↓
🧐 Critic Agent
    |
    ↓
Final Research Report
```

Each agent works independently while contributing to the final output.

---

## 🧠 Agents Overview

### 🔍 Search Agent
Responsible for:
- Finding recent and reliable information
- Collecting relevant sources
- Gathering initial research data

### 📄 Reader Agent
Responsible for:
- Reading extracted resources
- Identifying important information
- Summarizing key insights

### ✍️ Writer Agent
Responsible for:
- Combining research findings
- Creating structured reports
- Generating human-readable content

### 🧐 Critic Agent
Responsible for:
- Reviewing generated reports
- Identifying missing information
- Providing improvement suggestions

---

## 🛠️ Tech Stack

### Programming Language
- Python

### AI & LLM Frameworks
- LangChain
- LangGraph
- Mistral AI

### Frontend
- Streamlit

### Environment Management
- Python Virtual Environment
- dotenv

---

## 📂 Project Structure

```
Multi-Research-System/
│
├── app.py              # Streamlit user interface
├── agents.py           # AI agent definitions
├── pipeline.py         # Research workflow pipeline
├── tools.py            # Agent tools and utilities
├── requirements.txt    # Dependencies
├── .env                # API keys (not uploaded)
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone <repository-url>
```

### 2. Navigate to project folder

```bash
cd Multi-Research-System
```

### 3. Create virtual environment

```bash
python -m venv .venv
```

### 4. Activate environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file:

```env
MISTRAL_API_KEY=your_api_key_here
```

Never upload API keys publicly.

---

## ▶️ Running the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

The application will open in your browser:

```
http://localhost:8501
```

---

## 💡 Example Topics

Try researching:

- Impact of AI on healthcare
- Future of quantum computing
- Climate change solutions
- Cybersecurity trends
- Impact of wars on financial markets

---

## 🎯 Learning Outcomes

This project demonstrates:

- Multi-agent system design
- AI workflow orchestration
- Large Language Model integration
- Prompt engineering
- Autonomous AI pipelines
- Building production-style AI applications

---

## 🔮 Future Improvements

- Add long-term memory using vector databases
- Add citation generation
- Add PDF export
- Add more specialized agents
- Add RAG-based knowledge retrieval
- Deploy as a public AI research assistant

---

## 👩‍💻 Author

**Hafsa Fayaz**

AI & Machine Learning Student

---

⭐ If you found this project interesting, consider giving it a star!
