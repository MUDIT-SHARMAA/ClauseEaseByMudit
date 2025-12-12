# ClauseEase AI Chatbot 🤖📄

**ClauseEase** is a secure, privacy-focused AI chatbot designed to analyze and summarize sensitive enterprise documents. Built during the **Infosys Springboard Internship**, this tool leverages local Large Language Models (LLMs) to ensure data never leaves the local environment.

![Project Banner](https://img.shields.io/badge/Status-Completed-success) ![Python](https://img.shields.io/badge/Python-3.9%2B-blue) ![Streamlit](https://img.shields.io/badge/Streamlit-UI-red) ![Llama3](https://img.shields.io/badge/AI-Llama%203-meta)

## 📌 Problem Statement
In enterprise environments, data privacy is critical. [cite_start]We cannot simply upload sensitive internal documents—such as client contracts or project architectures—to public cloud servers (like ChatGPT) due to data privacy and security risks[cite: 11, 12, 13].

**ClauseEase** solves this by running the entire AI stack locally, ensuring zero data leakage while providing powerful document analysis capabilities.

## 🚀 Features
* **Secure Document Analysis:** Process PDFs locally without external API calls.
* [cite_start]**Interactive UI:** Clean, chat-based interface built with Streamlit[cite: 34].
* [cite_start]**Smart Chunking:** Handles large documents by splitting text into manageable chunks (300-500 words) to overcome token limits[cite: 23, 27, 28].
* [cite_start]**Vector Search:** Uses ChromaDB to retrieve relevant context for accurate answers[cite: 37].

## 🛠️ Technology Stack
This project uses a modern RAG (Retrieval-Augmented Generation) stack:

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | **Streamlit** | [cite_start]Interactive web interface using pure Python[cite: 34]. |
| **LLM Server** | **Ollama** | [cite_start]Tool for running LLMs locally[cite: 35]. |
| **Model** | **Llama 3** | [cite_start]Meta's open-source LLM for generating human-like responses[cite: 36]. |
| **Database** | **ChromaDB** | [cite_start]Vector database for storing and searching document embeddings[cite: 37]. |
| **Processing** | **PyPDF** | [cite_start]Library for extracting text from PDF documents[cite: 38]. |
| **Language** | **Python** | [cite_start]Core logic and backend[cite: 39]. |

## ⚙️ How It Works
1.  **Ingestion:** The user uploads a PDF.
2.  [cite_start]**Extraction & Chunking:** The system extracts text and splits it into smaller pieces (chunks) to fit within the model's token limit[cite: 25, 27].
3.  **Embedding:** Chunks are stored in ChromaDB.
4.  **Retrieval:** When a user asks a question, the system searches ChromaDB for the most relevant chunks.
5.  **Generation:** The Local LLM (Llama 3) generates an answer based on the retrieved context.

## 💻 Installation & Setup

### Prerequisites
* Python 3.8+
* [Ollama](https://ollama.com/) installed on your machine.

### Steps
1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/your-username/ClauseEase-Chatbot.git](https://github.com/your-username/ClauseEase-Chatbot.git)
    cd ClauseEase-Chatbot
    ```

2.  [cite_start]**Set up a Virtual Environment** (Recommended) [cite: 44]
    ```bash
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # Mac/Linux
    source venv/bin/activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install streamlit chromadb pypdf
    ```

4.  **Pull the Llama 3 Model**
    Open your terminal and run:
    ```bash
    ollama pull llama3
    ```

5.  **Run the App**
    ```bash
    streamlit run simple_chat.py
    ```

## 🧠 Project Takeaways
Through the development of this project, I gained deep hands-on experience in:
* [cite_start]**Streamlit:** Building fully interactive web applications purely with Python, without needing HTML/CSS[cite: 42, 43].
* [cite_start]**LLM Architecture:** Understanding the underlying logic of Chunking, Embedding, and Retrieval (RAG), rather than just using AI as a "black box"[cite: 46, 47].
* [cite_start]**Debugging:** Learned the importance of virtual environments and managing complex dependency errors[cite: 44].

## 👨‍🏫 Acknowledgements
* [cite_start]**Program:** Infosys Springboard Internship [cite: 1]
* [cite_start]**Mentor:** Muvendiran Sir [cite: 4]
* [cite_start]**Developer:** Mudit Sharma [cite: 2]

---
*Created with ❤️ by Mudit Sharma*
