# 🍱 TiffinFlow AI v3.0 — Production-Grade Agentic RAG & Autonomous Order Engine

**TiffinFlow AI v3.0** is a stateful, multi-tool conversational AI agent designed for home-based tiffin services and cloud kitchens. It unifies **Hybrid Retrieval-Augmented Generation (RAG)** with **deterministic transactional order processing**, enabling customers to ask policy/menu questions from PDF brochures, calculate meal bills, check kitchen schedules, place validated orders into Google Sheets, and track order statuses in real time.

---

## ✨ Key Capabilities & Architecture

### 1. Hybrid Knowledge Retrieval Engine (Dense + Sparse + RRF)
* **PDF Ingestion & Automatic OCR:** Uses `PyMuPDF` (`fitz`) for native text extraction and seamlessly falls back to `Tesseract` OCR (`pytesseract`) when encountering scanned or image-based menu pages.
* **Sentence-Boundary Sliding Chunking:** Splits documents along natural sentence boundaries with configurable overlap while preserving page metadata.
* **Reciprocal Rank Fusion (RRF):** Combines semantic vector search (`FAISS` + `all-MiniLM-L6-v2`) with lexical keyword matching (`BM25Okapi`) so both natural-language questions and exact rupee figures or policy codes are retrieved accurately with citations (`[C1 | Page 1]`).

### 2. Multi-Tool Autonomous Agent (`5 Specialized Tools`)
Powered by **LangChain** and **Groq (`openai/gpt-oss-20b`)**, the agent dynamically routes user requests across five tools:
1. `search_tiffinflow_docs` — Searches the Hybrid RAG knowledge base for delivery policies, ingredients, bulk rules, and FAQs.
2. `get_price` — Deterministically computes exact meal totals in INR (`₹`) from the verified menu without LLM math hallucinations.
3. `is_open` — Checks real-time home-kitchen operating hours (Mon–Sat: `8 am to 9 pm`, Sun: `9 am to 3 pm`).
4. `log_order` — Validates order details, generates a unique Order ID (`TF-XXXXXX`), logs an IST timestamp, and appends the order to Google Sheets with `PENDING_OWNER_APPROVAL` status.
5. `check_order_status` — Queries Google Sheets live so customers can check the status of any Order ID.

### 3. Production Guardrails & Fault Tolerance
* **Pydantic v2 Schema & Temporal Validation:** Enforces exact menu items, quantity bounds (`1–100`), and regex date validation to reject past years against the live IST clock.
* **SHA-256 Idempotency Guard:** Hashes `(name, item, qty, date)` signatures in memory (`LOGGED_SIGNATURES`) to prevent duplicate Google Sheets rows if a user or model retries a request.
* **Auto-Versioned Google Sheets Schema:** Automatically creates a new timestamped worksheet if existing sheet headers differ from the v3.0 9-column schema (`order_id`, `timestamp_ist`, `name`, `item`, `qty`, `date`, `meal_notes`, `total`, `status`).
* **Sliding Context Memory & Telemetry:** `TiffinFlowSession` maintains multi-turn conversational context within a bounded 12-message window while logging per-turn latency and tool-call traces.
* **Bilingual Support:** Responds naturally in **English** or **Telugu** matching the customer's language.

---

## 📋 Menu & Kitchen Schedule

| Menu Item | Unit Price (INR) |
| :--- | :---: |
| **Veg Thali** | ₹120 |
| **Mini Meals** | ₹80 |
| **Chapati Combo** | ₹90 |
| **Special Meal** | ₹150 |
| **Lemon Rice** | ₹60 |
| **Curd Rice** | ₹60 |
| **Pulao** | ₹100 |

* **Monday – Saturday:** 8:00 AM – 9:00 PM IST
* **Sunday:** 9:00 AM – 3:00 PM IST

---

## 🚀 Quickstart (Google Colab)

### Prerequisites
* A **Groq API Key** ([console.groq.com](https://console.groq.com/))
* A **Google Account** (for Google Drive / Google Sheets OAuth)
* A **TiffinFlow PDF** (menu, business facts, or policy document)

### Running the Notebook
1. Open `TiffinFlow_AI_v3_Production_Agent.ipynb` in **Google Colab**.
2. **Cell 1 (Environment Setup):** Installs `tesseract-ocr`, `langchain-groq`, `faiss-cpu`, `rank_bm25`, `sentence-transformers`, `pymupdf`, `gspread`, and `pydantic`.
3. **Cell 2 (Authentication & Persistence):** Enter your `GROQ_API_KEY` when prompted and authorize Google Sheets access. The notebook automatically creates/connects to `TiffinFlow AI Orders - PROD_DEMO`.
4. **Cell 3 (Hybrid RAG Indexing):** Upload your TiffinFlow PDF document when prompted. The engine chunks, embeds, and indexes it into FAISS + BM25.
5. **Cells 4 & 5 (Tools & Orchestrator):** Initializes the Pydantic validators, idempotency cache, 5 tools, and `TiffinFlowSession`.
6. **Cell 6 (Automated Evaluation Suite):** Runs an end-to-end regression suite testing RAG retrieval, bill calculation, off-menu rejection, valid order logging, and duplicate-order prevention.
7. **Cell 7 (Interactive Live Chat):** Starts a multi-turn CLI chat loop with live latency and tool-usage telemetry.

---

## 📊 Google Sheets Output Schema

Every confirmed booking request is written to Google Sheets in the following format:

| `order_id` | `timestamp_ist` | `name` | `item` | `qty` | `date` | `meal_notes` | `total` | `status` |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| `TF-A84F12` | `2026-11-30 14:00:00` | `Ananya` | `special meal` | `2` | `5 December 2026` | `less oil` | `300` | `PENDING_OWNER_APPROVAL` |

---

## 🛠️ Tech Stack
* **LLM & Orchestration:** Groq (`openai/gpt-oss-20b`), LangChain (`create_agent`)
* **Retrieval & Embeddings:** Sentence-Transformers (`all-MiniLM-L6-v2`), FAISS (`IndexFlatIP`), `rank_bm25` (BM25Okapi + RRF)
* **Document & OCR Processing:** PyMuPDF (`fitz`), Tesseract OCR (`pytesseract`), Pillow
* **Validation & Storage:** Pydantic v2, Google Sheets API (`gspread`)
