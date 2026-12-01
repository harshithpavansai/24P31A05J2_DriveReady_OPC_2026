# 🍱 TiffinFlow AI v9

An interactive LangGraph order-desk and FAQ agent for **TiffinFlow**, featuring a transactional SQLite (`WAL`) ledger with an optional Google Sheets mirror, human-in-the-loop (HITL) owner approval interrupts, deterministic INR pricing/discounts, hybrid BM25 + TF-IDF retrieval, and an `ipywidgets` live dashboard.

---

## Architecture Overview

```text
START ─► classify (fast-path rules + router LLM) ─► faq_agent | order_agent | other_node

order_agent ─► prepare_order ─► owner_approval (interrupt ONLY) ─► write_order (SQLite + Sheets) ─► order_agent
          └──► order_tools (get_price / get_offers / check_order_status / modify_order / cancel_order)
```

---

## Key Features & v9 Upgrades

* **Transactional SQLite Ledger + Google Sheets Mirror**
  * Uses SQLite (`WAL` mode) across `orders`, `order_items`, and `order_audit` as the primary ledger for low-latency writes, active-signature duplicate checks, and state-transition auditing
  * Mirrors order creation, updates, and status changes to Google Sheets (`TiffinFlow AI Orders - PROD_DEMO`) with retry/backoff while keeping SQLite intact if Sheets is offline or unauthenticated
* **Strict Order State Machine**
  * Enforces valid transitions (`PENDING_OWNER_APPROVAL` → `APPROVED_BY_OWNER`, `REJECTED: <reason>`, or `CANCELLED_BY_CUSTOMER`) and records `actor`, `from_status`, `to_status`, `note`, and `created_at_ist` in `order_audit`
  * Blocks modifying or cancelling orders once approved, rejected, or cancelled, and frees signatures on inactive orders so customers can reorder cleanly
* **Deterministic Pricing & Offer Engine**
  * Supports menu items (`veg thali`, `mini meals`, `chapati combo`, `special meal`, `lemon rice`, `curd rice`, `pulao`), aliases/shorthands, bulk tiers (`5–9` boxes = 5% OFF, `10–14` = 10% OFF, `15+` = 15% OFF), and promo codes (`TIFFIN10`, `FIRST15`) with non-stacking best-deal selection and fair per-line discount allocation
* **Multi-Model Rate-Limit & Failover Shield**
  * Tracks per-model cooldowns (`_MODEL_COOLDOWN_UNTIL`) and fails over across configured model pools on rate limits (`429`), transient errors, or tool-call failures
  * Supports plugging in additional LangChain chat providers (such as Gemini via `langchain-google-genai`) alongside Groq
* **Hybrid Knowledge Base (BM25 + TF-IDF + RRF)**
  * Ships with built-in delivery zone, cut-off/cancellation, and discount policy chunks (0 ms startup) and supports custom PDF ingestion via PyMuPDF (`fitz`)
* **Zero-Mutation Verification & Live Dashboard**
  * Cell 7 runs offline unit, routing, failover, and HITL/state-machine checks inside an isolated temporary SQLite DB and `MemorySaver` graph without mutating live config
  * Cell 8 provides an `ipywidgets` UI with customer chat, real-time owner approval/rejection/later cards, optional PIN lock, a pending-orders queue with refresh, and session resets

---

## Notebook Cell Guide

* **Cell 1 (`tf1`):** Installs dependencies and imports core libraries, LangGraph, SQLite checkpointer, `gspread`, `ipywidgets`, and IST time helpers
* **Cell 2 (`tf2`):** Configures API keys, model pools, cooldown tracking, and `invoke_with_model_pool` failover logic
* **Cell 3 (`tf3`):** Initializes `GoogleSheetsMirror`, `OrderLedger` (`tiffinflow_orders_v9.db`), and `FastHybridKnowledgeBase`
* **Cell 4 (`tf4`):** Defines menu/pricing rules, discount allocation, order proposal/commit helpers, customer tools, and owner admin helpers
* **Cell 5 (`tf5`):** Compiles the LangGraph state machine (`TFState`) with `SqliteSaver` (`tiffinflow_checkpoints_v9.db`) and `owner_approval` interrupts
* **Cell 6 (`tf6`):** Provides runtime execution helpers (`stream_graph_step`, `run_turn`, `resume_owner`, `ask_owner`) and PIN verification/lockout
* **Cell 7 (`tf7`):** Runs zero-mutation verification checks (with defensive `None`/match guards and isolated sandbox cleanup) and optional live smoke tests
* **Cell 8 (`tf8`):** Launches the interactive dashboard with session reset history clearing, dynamic PIN visibility, and immediate pending-queue updates

---

## Current Status & Notes

* **LLM Backend:** Currently wired to Groq models in `router_pool` and `agent_model_pool`, with room to add Google AI Studio (`GOOGLE_API_KEY` + `ChatGoogleGenerativeAI`) as a primary or fallback model using each user's own API key
* **Persistence:** Defaults to local SQLite files in `.` (`PERSIST_TO_DRIVE = False`) and optional Google Sheets sync (`ENABLE_SHEETS_SYNC = True`)
````[cite: 13]

Would you like to save this as a `README.md` file or add setup instructions for a specific model provider like Gemini?
