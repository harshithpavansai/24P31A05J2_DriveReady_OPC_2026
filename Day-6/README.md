# 🍱 TiffinFlow AI — LangGraph Multi-Agent Real-Time Test Agent

**TiffinFlow AI** is a stateful, multi-agent conversational AI system built with **LangGraph** and **Groq** for home-based tiffin services and cloud kitchens. It routes customer conversations across specialized sub-agents with persistent multi-turn memory (`InMemorySaver` + `thread_id`), combining **sub-millisecond Hybrid RAG** over PDF business manuals with **deterministic multi-item order processing** in Google Sheets.

## 🏗️ Multi-Agent Graph Architecture

```text
START ──▶ classify (Intent Supervisor)
             ├──▶ faq_agent   ⇄ faq_tools   ──▶ END
             ├──▶ order_agent ⇄ order_tools ──▶ END
             └──▶ other_node  ─────────────────▶ END
```

| Graph Node | Role & Responsibility | Equipped Tools |
| :--- | :--- | :--- |
| **`classify`** | Context-aware Supervisor (`llm.with_structured_output(Intent)`) with deterministic regex fallback (`rule_based_intent`) supporting English, Telugu script, and Tenglish. | — |
| **`faq_agent`** | Handles menu/price inquiries, kitchen timings, PDF policies, delivery zones, bulk discounts, and Order-ID tracking. | `search_tiffinflow_docs`, `get_price`, `is_open`, `check_order_status` |
| **`order_agent`** | Builds multi-item carts across turns, parses numbered picks & shorthands, validates inputs, and logs batch orders. | `get_price`, `log_order`, `check_order_status` |
| **`other_node`** | Zero-LLM instant responder (`0.00s` latency) for greetings, thanks, and off-topic messages, displaying the numbered menu. | — |

---

## ✨ Key Capabilities

### 1. Sub-Millisecond Hybrid RAG Engine (`FastHybridKnowledgeBase`)
* **Zero Heavy Model Downloads:** Eliminates multi-gigabyte PyTorch/Transformer downloads by pairing lexical **BM25 (`BM25Okapi`)** with **1–2 N-gram TF-IDF cosine similarity**, merged via **Reciprocal Rank Fusion (RRF)** (`< 2 ms` search latency).
* **Sentence-Boundary Chunking + Lazy OCR:** Extracts native PDF text via `PyMuPDF` (`fitz`) with page-level citations (`[C1 | Page 1]`) and lazily installs/invokes `Tesseract` OCR only if a scanned image page is detected.

### 2. Multi-Item Cart & Shorthand Normalization
* **Single-Call Batch Persistence (`ws.append_rows`):** Logs multi-item orders (`"mini meals:1, chapati combo:1, lemon rice:2"`) under a single `TF-XXXXXX` Order ID in one Google Sheets API round-trip.
* **Smart Input Parsing:** Understands numbered menu selections (`"2, 3, 5"`), shorthands (`vt`, `mm`, `cc`, `sm`, `lr`, `cr`), and positional quantities (`"1 1 1"`).
* **Trilingual Understanding:** Natively processes and replies in **English**, **Telugu (`తెలుగు`)**, and **Tenglish** (e.g., *"Veg thali entha?"*, *"Order pettali"*).

### 3. Production Guardrails & Self-Healing Memory
* **Persistent Thread Memory (`InMemorySaver`):** Retains customer name, cart items, quantities, and delivery time across turns per `thread_id`.
* **Message Hygiene (`sanitize_messages` & `trim_for_llm`):** Automatically strips orphaned `AIMessage(tool_calls)` before trimming history at `HumanMessage` boundaries to prevent API state corruption.
* **SHA-256 Idempotency & Temporal Validation:** Hashes `(name, sorted_cart, date)` in `LOGGED_SIGNATURES` to prevent duplicate order rows and rejects explicit past years against the live IST clock (`UTC+05:30`).

---

## 📋 Menu & Kitchen Operating Hours

| # | Menu Item | Shorthand | Unit Price (INR) |
| :-: | :--- | :---: | :---: |
| **1** | **Veg Thali** | `vt` | ₹120 |
| **2** | **Mini Meals** | `mm` | ₹80 |
| **3** | **Chapati Combo** | `cc` | ₹90 |
| **4** | **Special Meal** | `sm` | ₹150 |
| **5** | **Lemon Rice** | `lr` | ₹60 |
| **6** | **Curd Rice** | `cr` | ₹60 |
| **7** | **Pulao** | — | ₹100 |

* **Monday – Saturday:** `8:00 AM – 9:00 PM IST`
* **Sunday:** `9:00 AM – 3:00 PM IST`

---

## 🚀 Quickstart (Google Colab)

1. Open `TiffinFlow_AI_Final_LangGraph.ipynb` in **Google Colab**.
2. **Run Setup Cells (1 → 7):**
   * **Cell 1:** Installs lightweight dependencies (`langgraph`, `langchain`, `langchain-groq`, `gspread`, `pydantic`, `pymupdf`, `rank_bm25`, `scikit-learn`).
   * **Cell 2:** Enter your `GROQ_API_KEY` and authorize Google Sheets (`TiffinFlow AI Orders - PROD_DEMO`).
   * **Cell 3:** Upload your TiffinFlow PDF manual/menu to build the BM25 + TF-IDF index.
   * **Cells 4 – 7:** Initializes the domain tools, compiles the `StateGraph` with `InMemorySaver`, renders the Mermaid workflow diagram, and sets up `run_turn()`.
3. **Run Cell 8 (Automated 15-Case Benchmark):**
   * Evaluates English, Telugu, Tenglish, RAG policy lookups, off-menu item rejection, past-year rejection, 4-turn cart building, memory recall, Order-ID status tracking, and idempotency—reporting **pass rate, average latency, and p95 latency**.
4. **Run Cell 9 (Live Interactive Test Console):**
   * Chat in real time with live node-trail telemetry (`[Route: order | Latency: 0.45s | Flow: classify[order] -> order_agent -> order_tools -> order_agent]`).

### Live Console Commands
* `/new` — Start a fresh customer session with a new `thread_id`
* `/status TF-XXXXXX` — Directly look up an order status in Google Sheets
* `/help` — Show available commands and sample prompts
* `exit` / `quit` — Stop the interactive session

---

## 📊 Google Sheets Output Schema

| `order_id` | `timestamp_ist` | `name` | `item` | `qty` | `date` | `meal_notes` | `total` | `status` |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| `TF-A84F12` | `2026-11-30 14:30:00` | `Surya Test` | `mini meals` | `1` | `Today by 7 PM` | — | `80` | `PENDING_OWNER_APPROVAL` |
| `TF-A84F12` | `2026-11-30 14:30:00` | `Surya Test` | `chapati combo` | `1` | `Today by 7 PM` | — | `90` | `PENDING_OWNER_APPROVAL` |
| `TF-A84F12` | `2026-11-30 14:30:00` | `Surya Test` | `lemon rice` | `2` | `Today by 7 PM` | — | `120` | `PENDING_OWNER_APPROVAL` |
