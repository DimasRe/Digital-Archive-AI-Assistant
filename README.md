# 📜 Digital Archive AI Assistant (Chatbot Arsip)

**An AI chatbot that lets archive visitors ask questions about digitized archival documents instead of reading them page by page.**

A research prototype built in 2025 as my internship final project at the **Department of Archives and Libraries of Central Java Province** (*Dinas Kearsipan dan Perpustakaan Provinsi Jawa Tengah*).

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Llama 3.3](https://img.shields.io/badge/LLM-Llama%203.3%2070B-7B61FF)
![Groq](https://img.shields.io/badge/Inference-Groq-F55036)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![XAMPP](https://img.shields.io/badge/XAMPP-FB7A24?logo=xampp&logoColor=white)
![PyMuPDF](https://img.shields.io/badge/PDF-PyMuPDF-lightgrey)

🎬 **Demo video & documentation:** [Open on Google Drive](https://drive.google.com/drive/folders/1keCRrCtcncKHn8nOsNIkPPuBJSnDlPp2?usp=drive_link)

![Chat example](assets/Contoh_Pertanyaan_Tokoh.jpg)

---

## 📌 Background

Visitors to the Central Java Archives are mostly **students and researchers**. Original archives are confidential: visitors pick a document from a catalogue, staff bring it from storage, and the visitor reads it in the reading room. **Photos are not allowed and documents can never leave the building.**

Many archives are long, old, and cover many topics at once. Finding one specific fact, such as *who the key figures are* or *when an event happened*, means reading page after page.

At the time, the department had started **digitizing its archives by scanning them**. This project uses those digitized documents to research how an AI assistant can **read a document and answer the visitor's questions directly**, so researchers find what they need in seconds instead of hours.

## ✨ Features

- **Chat with documents:** ask questions in natural language (Bahasa Indonesia) about one or several documents at once.
- **Multi-format upload:** PDF, DOCX, and TXT (up to 5 files per upload, 10 MB each).
- **Table-aware PDF parsing:** tables are detected with PyMuPDF and converted into descriptive sentences (*"Column X is 'value'…"*) so the LLM can understand tabular data.
- **Suggested questions:** one-click prompts tailored to archival research (summary, purpose, key information, date, important figures).
- **Topic guardrails:** the assistant only answers questions about the document or the archive department, and politely refuses anything off-topic.
- **Document library:** searchable list of uploaded documents, with quick chat and delete actions.
- **Chat history:** browse, delete one, or clear all past conversations.
- **Built-in FAQ** and a **responsive layout** for mobile devices.

## 🖼️ Screenshots

| Upload documents | Document library |
|---|---|
| ![Upload](assets/Unggah_Dokument.jpg) | ![Document list](assets/Daftar_Dokument.jpg) |

| Asking about key figures | Asking about the founder |
|---|---|
| ![Key figures](assets/Contoh_Pertanyaan_Tokoh.jpg) | ![Founder](assets/Contoh_Pertanyaan_Tokoh_2.jpg) |

| Off-topic question is refused | Chat history |
|---|---|
| ![Off-topic refusal](assets/Contoh_Pertanyaan_Salah.jpg) | ![Chat history](assets/Riwayat_Chat.jpg) |

| FAQ |
|---|
| ![FAQ](assets/FAQ.jpg) |

## 📰 Featured In

The project was presented to the Dinas Arpus Jateng team and covered on Kompasiana:
[**Mahasiswa UNNES Luncurkan E-Magang dan Chatbot Arsip, Mempermudah Pengelolaan Magang dan Arsip pada Dinas Kearsipan dan Perpustakaan Jateng**](https://www.kompasiana.com/julirichy5601/688c2cee34777c62af43ed44/mahasiswa-unnes-luncurkan-e-magang-dan-chatbot-arsip-mempermudah-pengelolaan-magang-dan-arsip-pada-dinas-kearsipan-dan-perpustakaan-jateng) (August 2025)

## 🏗️ Architecture

```mermaid
flowchart LR
    U[Visitor / Browser] -->|upload / ask| API[FastAPI backend]
    API -->|extract text + tables| PDF[PyMuPDF / python-docx]
    PDF --> DB[(MySQL via XAMPP<br/>documents + chat history)]
    API -->|document context + question| LLM[Groq API<br/>Llama 3.3 70B]
    LLM -->|answer| API
    API -->|save history| DB
    API -->|answer| U
```

**How a question is answered:**

1. On upload, the text (and tables) of each document is extracted and stored in MySQL.
2. When the user asks a question, the backend builds a prompt containing the rules, the selected document text, and the question.
3. The prompt is sent to **Llama 3.3 70B** through the **Groq API**.
4. The answer is shown to the user and saved to the chat history.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| AI / LLM | Llama 3.3 70B Versatile via Groq API |
| Document processing | PyMuPDF (text + table extraction), python-docx |
| Database | MySQL on XAMPP, SQLAlchemy ORM, PyMySQL |
| Frontend | HTML, CSS, vanilla JavaScript (responsive) |

## 📁 Project Structure

```
Digital-Archive-AI-Assistant/
├── app.py              # FastAPI backend: API endpoints, document parsing, LLM calls
├── db_utils.py         # MySQL engine setup and connection-cleanup helpers
├── setup.py            # Setup helper: creates folders, checks .env
├── requirements.txt    # Python dependencies
├── index.html          # Main web interface
├── script.js           # Frontend logic (upload, chat, history)
├── styles.css          # Main styles
├── mobile.js           # Mobile-specific interactions
├── mobile.css          # Mobile styles
├── start_app.bat       # Windows launcher (checks MySQL, starts the app)
├── reset_mysql.bat     # Windows helper to restart MySQL (XAMPP)
└── assets/             # Screenshots for this README
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- [XAMPP](https://www.apachefriends.org/) (for MySQL and phpMyAdmin)
- A free Groq API key from [console.groq.com](https://console.groq.com/)

### 1. Clone and install dependencies

```bash
git clone https://github.com/DimasRe/Digital-Archive-AI-Assistant.git
cd Digital-Archive-AI-Assistant
pip install -r requirements.txt pymupdf
```

### 2. Set up the database with XAMPP

1. Open the **XAMPP Control Panel** and start **Apache** and **MySQL**.
2. Open **phpMyAdmin** at http://localhost/phpmyadmin.
3. Create a new empty database named `data_arpus`.

The tables (`documents` and `chat_history`) are created automatically when the app starts for the first time.

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=mysql+pymysql://root:@localhost:3306/data_arpus
```

> XAMPP's default MySQL user is `root` with no password on port `3306`. Adjust the user, password, or port if you changed them.

### 4. Point the frontend to your server

In `script.js` (line 6), set the backend address:

```js
const API_BASE_URL = 'http://localhost:8000';
```

### 5. Run the app

```bash
python app.py
```

On Windows, you can also double-click `start_app.bat`.

Then open:

- App: http://localhost:8000
- API docs (Swagger): http://localhost:8000/docs

> **Note:** This version uses the Groq model `llama-3.3-70b-versatile`, which Groq has since retired. To run it today, replace the model name in `app.py` with a currently available Groq model (for example, `openai/gpt-oss-120b`).

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | AI and database status |
| `POST` | `/upload` | Upload up to 5 documents |
| `GET` | `/documents` | List documents |
| `DELETE` | `/documents/{id}` | Delete a document |
| `POST` | `/chat` | Ask a question about selected documents |
| `GET` | `/predefined-questions/{id}` | Suggested questions for a document |
| `GET` | `/history` | Recent chat history |
| `DELETE` | `/history/{id}` · `/history` | Delete one / all history entries |

## 💬 Example Questions

- *"Siapa pendiri RC Surakarta?"* (Who founded RC Surakarta?)
- *"Sebutkan 3 ahli dari luar negeri."* (Name 3 foreign experts.)
- *"Siapa saja tokoh penting yang ada di dokumen ini?"* (Who are the key figures in this document?)
- *"Apa kesimpulan dari dokumen ini?"* (What is the conclusion of this document?)

## ⚠️ Current Limitations

This is a research prototype. Known limitations:

- **Context length:** only the first ~8,000 characters of each document are used as context, so very long archives are not fully covered.
- **Scanned documents:** text is read from the PDF's text layer. Image-only scans without OCR return no text.

## 🗺️ Future Improvements

- [ ] Increase the context limit and add a **RAG pipeline** (chunking + embeddings + vector search) to cover entire long documents
- [ ] **OCR** (for example, Tesseract) for image-only scans
- [ ] Show **page references** in answers so researchers can verify the original archive
- [ ] Support a **local LLM** (for example, via Ollama) as an alternative to the cloud API

## 👤 Author

**[Dimas Ramadhani]**
Universitas Negeri Semarang (UNNES) · Internship at Dinas Kearsipan dan Perpustakaan Provinsi Jawa Tengah

- GitHub: [@DimasRe](https://github.com/DimasRe)
- LinkedIn: [your-linkedin](https://www.linkedin.com/in/dimas-ramadhani/)
