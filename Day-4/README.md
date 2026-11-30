# TiffinFlow AI – Intelligent Home Kitchen Business Agent

## 1. Project Overview

**TiffinFlow AI** is an Agentic AI-based virtual business assistant designed for small home-based food businesses such as tiffin services and homemade meal providers.

Built using **LangChain**, **Groq API**, and **Google Sheets**, the assistant interacts with customers in natural language (English and Telugu), answers menu and operating-hour enquiries, recommends meals, extracts structured order details, calculates itemized bills automatically, and logs validated order requests directly into a Google Sheet for owner review.

---

## 2. Problem Statement

Small home-based food businesses typically manage customer enquiries and orders manually over phone calls and messaging apps, leading to:

- Repeatedly answering identical questions about daily menus, prices, and kitchen timings.
- Manual bill calculation errors across multiple meal combinations.
- Incomplete or unstructured customer order messages missing quantities, dates, or preferences.
- Difficulty tracking incoming order requests in one centralized place.
- High manual workload during peak lunch and dinner preparation hours.

TiffinFlow AI automates routine customer communication, billing, and order logging while preserving human-in-the-loop owner approval.

---

## 3. Objectives

1. Automate customer enquiries regarding menu items, prices, and kitchen hours.
2. Provide personalized meal recommendations based on customer preferences.
3. Extract structured order details (`name`, `item`, `qty`, `date`, `meal_notes`) from natural-language messages using Pydantic validation.
4. Calculate accurate bills automatically using Python tools.
5. Log valid order requests into Google Sheets in real time.
6. Maintain multi-turn conversation memory for follow-up questions.
7. Support bilingual customer communication in **English** and **Telugu**.
8. Enforce strict business guardrails (zero hallucinated items/prices, no unverified delivery promises, and no false order confirmations).

---

## 4. Key Features

- **Tool-Grounded Menu & Pricing (`get_price`):** Looks up exact prices and computes totals from the official home kitchen menu without LLM math errors.
- **Operating Hours Lookup (`is_open`):** Provides accurate weekday and weekend kitchen timings.
- **Validated Google Sheets Order Logging (`log_order`):** Uses Pydantic (`Order` schema) to validate customer name, exact menu item, positive quantity, and requested date before appending a row to Google Sheets.
- **Structured Output Extraction:** Parses messy, informal customer messages into clean JSON/dictionary records.
- **Conversation Memory & Traceability:** Tracks multi-turn chat history and exposes full agent reasoning traces, model call counts, and tool call counts.
- **Automated Evaluation Suite (`tests.csv`):** Tests valid bookings, enquiries, unknown items, missing dates, and invalid quantities while verifying Google Sheet row counts.
- **Bilingual Interaction:** Responds naturally in English or Telugu matching the customer's language.

---

## 5. Menu & Kitchen Schedule (Demo Configuration)

| Menu Item | Price (INR) |
|---|---|
| Veg Thali | ₹120 |
| Mini Meals | ₹80 |
| Chapati Combo | ₹90 |
| Special Meal | ₹150 |
| Lemon Rice | ₹60 |
| Curd Rice | ₹60 |
| Pulao | ₹100 |

- **Monday – Saturday:** 8:00 AM to 9:00 PM
- **Sunday:** 9:00 AM to 3:00 PM

---

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.10+ | Core programming language |
| Google Colab | Cloud execution environment & Google authentication |
| Groq API (`openai/gpt-oss-20b`) | Fast LLM inference and tool calling |
| LangChain (`create_agent`, `@tool`) | Agent orchestration and structured output parsing |
| Pydantic | Strict schema validation for customer orders |
| `gspread` & Google Sheets API | Automated cloud spreadsheet logging for orders |

---

## 7. System Workflow

1. **Perception:** Customer sends a message in English or Telugu.
2. **Reasoning:** The LangChain agent determines whether the message is an enquiry, recommendation request, or order booking.
3. **Tool Execution:**
   - Calls `get_price` for menu pricing and bill calculations.
   - Calls `is_open` for kitchen hours.
   - Validates all required fields (`name`, `item`, `qty`, `date`) and calls `log_order` to record the request in **Google Sheets** (`TiffinFlow AI Orders - DEMO`).
4. **Memory & Action:** Updates conversation state and replies concisely under 60 words while clarifying that logged orders await owner confirmation.

---

## 8. Business Rules & Guardrails

- Only offer the 7 predefined menu items and exact prices in `MENU`.
- Never invent dishes, discounts, or prices.
- Never log an order unless customer name, exact item, positive quantity, and date are explicitly provided.
- Never call `log_order` twice for the same request.
- Clearly state that logged orders are pending owner approval—never claim an order is confirmed or promise delivery times.

---

## 9. Project Structure

```text
TiffinFlow-AI/
│
├── README.md                         # Project documentation
├── TiffinFlow_AI_Sheets_Colab.ipynb  # Complete Google Colab notebook with Sheets integration
├── business_facts.txt                # 20 verified business facts for RAG extension
└── tests.csv                         # Automated test evaluation output
```

---

## 10. How to Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and upload `TiffinFlow_AI_Sheets_Colab.ipynb`.
2. Run **Cell 1** to install dependencies (`langchain`, `langchain-groq`, `gspread`, `pydantic`).
3. Enter your **Groq API Key** when prompted and complete the Google account sign-in popup to authorize **Google Sheets** access.
4. The notebook will automatically create (or open) a spreadsheet named **`TiffinFlow AI Orders - DEMO`** with headers:
   `name | item | qty | date | meal_notes | total`
5. Run the remaining cells to test the agent, inspect tool call traces, run the automated CSV test suite, or use the live interactive chat loop.

---

## 11. Sample Interaction

**Customer:** What food items are available? What is the price of 2 Veg Thalis?

**TiffinFlow AI:** We offer Veg Thali, Mini Meals, Chapati Combo, Special Meal, Lemon Rice, Curd Rice, and Pulao. Two Veg Thalis cost Rs 240. Would you like to place an order request?

**Customer:** I'm Demo Ravi. Please log an order for 2 Veg Thalis for 30 November with less spicy curry.

**TiffinFlow AI:** Your order request for 2 Veg Thalis on 30 November (Rs 240, less spicy curry) is logged for Demo Ravi. Please note it is pending owner confirmation.

---

## 12. Limitations & Future Enhancements

### Current Limitations
- Requires active internet connectivity, a Groq API key, and Google account authorization.
- Menu items and kitchen hours are configured in Python dictionaries.
- Does not process online payments or live delivery tracking.

### Future Enhancements
1. **RAG Integration:** Connect `business_facts.txt` to a vector store for dynamic policy and FAQ retrieval.
2. **WhatsApp / Telegram Bot:** Connect the agent directly to customer messaging channels.
3. **Live Inventory & Menu Sheet:** Read daily menu availability directly from a second tab in Google Sheets.
4. **UPI Payment Links & Owner Approval Notifications:** Send automated alerts when a new row is added to the sheet.
