
🛠️ SAP Basis Incident Diagnostic RAG Copilot

An AI-powered troubleshooting assistant built using Retrieval-Augmented Generation (RAG), ChromaDB, and Streamlit to diagnose SAP ABAP dumps (ST22) and system logs (SM21).

🚀 Problem Statement

SAP Basis consultants spend significant time manually analyzing runtime dumps and searching across SAP Notes during critical production incidents. This Copilot automates root-cause identification with similarity confidence scoring and provides step-by-step T-Code resolutions.

🏗️ Architecture

SAP Error Log (ST22/SM21) ➔ Dense Vector Search (ChromaDB) ➔ Matched SAP Note Context ➔ Confidence Scoring & T-Code Resolution

💻 Tech Stack

• Language: Python
• Vector Database: ChromaDB (all-MiniLM-L6-v2 embeddings)
• Frontend UI: Streamlit

⚙️ How to Run Locally

1. Install dependencies: pip install -r requirements.txt
2. Run the app: streamlit run app.py
3. Click any sample error log (or paste your own ST22/SM21 log) and click Diagnose Issue.

📸 Live Demo Output
![Demo](Demo.png)
