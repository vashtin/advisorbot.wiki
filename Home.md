Welcome to the advisorbot wiki!

<h1>AdvisorBot – Penn State AI Academic Assistant</h1>
<p><strong>AdvisorBot</strong> is a web-based chatbot designed to help students explore Penn State majors, courses, and tuition details.</p>
<p>It combines <strong>real scraped PSU Bulletin data</strong> with <strong>AI-powered GPT responses</strong>, mimicking the style and tone of a professional academic advisor.</p>
<h3>🎯 Purpose</h3>
<p>To provide accessible, conversational academic information for students and prospects, using both structured data and generative reasoning.</p>
<h3>⚙️ Tech Stack</h3>

Layer | Technology
-- | --
Backend | Python 3.12, FastAPI, Uvicorn
Frontend | HTML, CSS, JavaScript
AI Model | OpenAI GPT-4o-mini
Data Source | PSU Bulletin (scraped with BeautifulSoup)
Environment | Local .env file for API key


<hr>
<h2>🚀 <strong>Future Work</strong></h2>
<p>(copy this into a Wiki page titled “Future Work”)</p>
<hr>
<h1>Future Work</h1>
<p>AdvisorBot’s current version runs locally with GPT integration and scraped Bulletin data.</p>
<p>Future iterations aim to expand intelligence, usability, and deployment options.</p>
<h3>🔮 Planned Enhancements</h3>
<ul>
<li><strong>RAG (Retrieval-Augmented Generation):</strong> Integrate LangChain and FAISS for semantic search.</li>
<li><strong>Cloud Hosting:</strong> Deploy FastAPI on Render or Railway for public access.</li>
<li><strong>Admin Dashboard:</strong> Visual analytics of most-searched programs and user questions.</li>
<li><strong>Expanded Data Sources:</strong> Include tuition by campus, minors, and certificates.</li>
<li><strong>UI Redesign:</strong> Migrate to React with persistent chat history and quick-access cards.</li>
</ul>
<hr>
<h2>🧩 How to Add These to GitHub</h2>
<ol>
<li>Go to your repo → click <strong>Wiki</strong> tab.</li>
<li>Click <strong>Create the first page</strong>.</li>
<li>Paste the <strong>Home</strong> section above.</li>
<li>Then click <strong>New Page</strong> to add each additional section:
<ul>
<li>Setup Guide</li>
<li>Data Flow &amp; Architecture</li>
<li>Scraping &amp; Data Sources</li>
<li>Future Work</li>
</ul>
</li>
</ol>
<!-- notionvc: 123c4c41-e468-4b21-92e3-8522e99abe76 --># AdvisorBot – Penn State AI Academic Assistant

**AdvisorBot** is a web-based chatbot designed to help students explore Penn State majors, courses, and tuition details.

It combines **real scraped PSU Bulletin data** with **AI-powered GPT responses**, mimicking the style and tone of a professional academic advisor.

### 🎯 Purpose

To provide accessible, conversational academic information for students and prospects, using both structured data and generative reasoning.

### ⚙️ Tech Stack

| Layer | Technology |
| --- | --- |
| **Backend** | Python 3.12, FastAPI, Uvicorn |
| **Frontend** | HTML, CSS, JavaScript |
| **AI Model** | OpenAI GPT-4o-mini |
| **Data Source** | PSU Bulletin (scraped with BeautifulSoup) |
| **Environment** | Local `.env` file for API key |

### 💬 Core Features

- PSU Bulletin scraping (majors, courses, prerequisites, tuition)
- JSON-based structured datasets (`programs.json`, `courses.json`)
- AI fallback for general or unlisted questions
- Clean navy-and-white chat interface
- Automatic tuition link insertion for cost-related queries

---

## ⚙️ **Setup Guide**

(copy this into a new Wiki page titled “Setup Guide”)

---

# Setup Guide

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/vashtin/advisorbot.git
cd advisorbot/backend

```

### 2️⃣ Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate      # (Windows: venv\Scripts\activate)
pip install -r requirements.txt

```

### 3️⃣ Add OpenAI API Key

Create a `.env` file inside the backend folder and add:

```
OPENAI_API_KEY=sk-your-real-key-here

```

> 💡 For grading, the .env file is included in the project ZIP so GPT responses work automatically.
> 

### 4️⃣ Run the Backend

```bash
uvicorn main:app --reload

```

### 5️⃣ Run the Frontend

Open a new terminal:

```bash
cd frontend
python3 -m http.server 5500

```

Then visit http://localhost:5500/

✅ You now have GPT-powered responses and live PSU data retrieval.

---

## 🧩 **Data Flow & Architecture**

(copy this into a Wiki page titled “Data Flow & Architecture”)

---

# Data Flow & Architecture

### 🧠 Overview

AdvisorBot uses a **hybrid architecture** combining scraped PSU data and GPT intelligence.

Each user question passes through several steps before generating a response.

### 🔄 Flow Diagram (Text Version)

1. **User Input (Frontend)** → typed into the web chat
2. **API Request (Backend)** → sent to `/chat` endpoint via `fetch()`
3. **FastAPI Processing ([main.py](http://main.py/))**
    - Searches JSON data (`programs.json`, `courses.json`) for matches
    - If found → returns structured info
    - If not found → sends query to GPT-4o-mini
4. **OpenAI Response (GPT)** → generates clear, fact-based answer
5. **Response Rendered (Frontend)** → appears in chat window with markdown formatting

### 📦 Key Components

| Component | Description |
| --- | --- |
| `programs.json` | All PSU majors and degrees scraped from the Bulletin |
| `courses.json` | Course details including prerequisites and credits |
| `main.py` | API logic and GPT response handling |
| `script.js` | Frontend chat logic and rendering |
| `.env` | Stores OpenAI API key securely |

---

## 📊 **Scraping & Data Sources**

(copy this into a Wiki page titled “Scraping & Data Sources”)

---

# Scraping & Data Sources

### 🎯 Purpose

All academic information in AdvisorBot originates from the **official Penn State Bulletin**.

Scraping ensures that the chatbot responses stay factual and institution-specific.

### 🧩 Tools Used

- `requests` — for HTTP requests
- `BeautifulSoup4` — for HTML parsing
- `re` — for text cleaning and regex matching

### 🗂️ Scraper Scripts

| Script | Function |
| --- | --- |
| `linkscrape.py` | Collects URLs for each program and department |
| `psutextscrape.py` | Extracts program descriptions and degree details |
| `courselinksgenerate.py` | Builds course-level URL lists |
| `coursetextscrape.py` | Retrieves course titles, credits, and prerequisites |

### 📁 Output Files

| File | Description |
| --- | --- |
| `programs.json` | List of all majors/programs |
| `courses.json` | Detailed course data |
| `psutext.json` | Program description text |
| `courselinks.json` | Departmental course URLs |

---

## 🚀 **Future Work**

(copy this into a Wiki page titled “Future Work”)

---

# Future Work

AdvisorBot’s current version runs locally with GPT integration and scraped Bulletin data.

Future iterations aim to expand intelligence, usability, and deployment options.

### 🔮 Planned Enhancements

- **RAG (Retrieval-Augmented Generation):** Integrate LangChain and FAISS for semantic search.
- **Cloud Hosting:** Deploy FastAPI on Render or Railway for public access.
- **Admin Dashboard:** Visual analytics of most-searched programs and user questions.
- **Expanded Data Sources:** Include tuition by campus, minors, and certificates.
- **UI Redesign:** Migrate to React with persistent chat history and quick-access cards.

---

