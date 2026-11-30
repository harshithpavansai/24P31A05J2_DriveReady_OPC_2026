# TiffinFlow AI – Intelligent Home Kitchen Business Agent

## 1. Project Overview

TiffinFlow AI is an Agentic AI-based assistant designed for small home-based food businesses such as tiffin services and homemade meal providers.

The system acts as a virtual business assistant that interacts with customers, understands their requirements, provides menu information, recommends meals, identifies order requests, and calculates bills automatically.

It reduces the manual work involved in handling customer enquiries and managing basic order-related activities.

## 2. Problem Statement

Small home-based food businesses often manage customer enquiries and orders manually through phone calls and messaging applications.

This creates several challenges:

- Repeatedly answering the same customer questions.
- Sharing menu and price details manually.
- Understanding different customer requirements.
- Calculating order bills.
- Managing customer conversations.
- Handling multiple enquiries efficiently.

TiffinFlow AI addresses these problems using an AI-powered business assistant.

## 3. Objectives

The main objectives of this project are:

1. Develop an AI assistant for small home-based food businesses.
2. Automate customer interactions.
3. Provide menu details and food recommendations.
4. Identify customer order requests.
5. Extract order information using AI.
6. Calculate bills automatically.
7. Maintain short-term conversation memory.
8. Support natural-language customer communication.

## 4. Key Features

### 4.1 AI Customer Support
- Answers customer questions.
- Understands natural-language messages.
- Provides information about available meals.
- Handles common customer enquiries.

### 4.2 Smart Menu Assistance
- Displays available food items.
- Provides prices.
- Recommends meals based on customer requirements.
- Helps customers choose suitable meal options.

### 4.3 Intelligent Order Understanding
- Identifies whether a customer wants to place an order.
- Extracts food item names and quantities.
- Converts customer messages into structured information.

### 4.4 Automatic Bill Calculation
- Calculates the total cost of selected food items.
- Uses menu prices to generate the bill.
- Avoids manual calculation.

### 4.5 Conversation Memory
- Maintains recent conversation history.
- Uses previous messages to understand customer requirements.
- Allows customers to ask follow-up questions.

### 4.6 Multilingual Interaction
- Can understand and respond to customer instructions in English and Telugu, depending on the model's language capability.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Groq API | Access to the language model |
| Large Language Model | Natural-language understanding and responses |
| JSON | Structured order information |
| Python Functions | Menu lookup and bill calculation |
| Conversation History | Short-term memory |

## 6. System Workflow

1. Customer enters a message.
2. The AI assistant receives the message.
3. The language model understands the customer's intention.
4. The system identifies whether the customer needs menu information, recommendations, or order assistance.
5. Appropriate Python functions are called when required.
6. The system retrieves menu information or calculates the bill.
7. The AI generates a suitable response.
8. Recent conversation history is maintained for follow-up questions.

## 7. Agentic AI Components

The project demonstrates important Agentic AI concepts:

- **Perception:** Understands customer messages.
- **Reasoning:** Identifies customer requirements.
- **Tool Usage:** Calls Python functions to retrieve menu information and calculate bills.
- **Memory:** Maintains recent conversation history.
- **Action:** Produces responses based on customer requirements.

The current implementation uses an LLM with Python-controlled tool execution.

## 8. Business Rules

The assistant follows these rules:

- It should provide only the menu items and prices available in the system.
- It should not invent food items or prices.
- It should calculate bills using the actual menu prices.
- It should not claim that an order is confirmed.
- It should not promise delivery times without actual business information.
- It should ask for missing order details when necessary.

## 9. Project Structure

```text
TiffinFlow-AI/
│
├── README.md
├── tiffinflow_agent.py
└── requirements.txt
```

## 10. Installation and Setup

### Step 1: Install Python

Install Python 3.10 or a compatible newer version.

### Step 2: Install Required Library

Open the terminal and execute:

```bash
pip install groq
```

### Step 3: Configure API Key

Obtain a Groq API key and configure it as an environment variable.

For Windows PowerShell:

```powershell
$env:GROQ_API_KEY="your_api_key"
```

Replace `your_api_key` with your actual API key.

### Step 4: Run the Project

Execute:

```bash
python tiffinflow_agent.py
```

## 11. Sample Interaction

**Customer:** What food items are available?

**AI Assistant:** We have Veg Thali, Mini Meals, Chapati Combo, Special Meal, Lemon Rice, Curd Rice and Pulao.

**Customer:** What is the price of Veg Thali?

**AI Assistant:** Veg Thali costs ₹120.

**Customer:** I want 2 Veg Thalis.

**AI Assistant:** Your requested items are 2 Veg Thalis. The total bill is ₹240.

## 12. Advantages

- Reduces manual customer support work.
- Saves time for small business owners.
- Provides quick customer responses.
- Reduces basic billing errors.
- Improves customer interaction.
- Demonstrates practical Agentic AI concepts.
- Can be extended for different small businesses.

## 13. Limitations

- Requires an internet connection to access the language model.
- Requires a valid Groq API key.
- Menu information is currently predefined.
- Conversation memory is temporary.
- Does not currently process payments.
- Does not automatically confirm or submit real orders.

## 14. Future Enhancements

The project can be improved by adding:

1. WhatsApp integration for customer communication.
2. Database integration for storing customer information.
3. Permanent conversation memory.
4. Real-time food availability checking.
5. Online payment integration.
6. Automatic order confirmation.
7. Delivery tracking.
8. A web-based dashboard for business owners.
9. Voice-based customer interaction.
10. Support for multiple home-based businesses.

## 15. Expected Outcome

TiffinFlow AI demonstrates how Agentic AI can support small home-based businesses by automating customer communication, understanding customer requirements, retrieving business information, and performing basic billing operations.

It acts as an intelligent virtual assistant that helps business owners manage routine customer interactions more efficiently.

## 16. Conclusion

TiffinFlow AI is a simple and practical implementation of Agentic AI for a home-based tiffin business. By combining a Large Language Model, Python functions, tool execution, and conversation memory, the system provides an intelligent approach to managing customer enquiries and basic order-related activities.

This project demonstrates how AI agents can be applied to solve real-world problems faced by small businesses.
