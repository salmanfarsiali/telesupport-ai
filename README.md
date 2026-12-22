# 🤖 TeleSupport AI – LLM Structured Extraction & Tool-Calling Assistant

## 🌟 Project Overview

**Can an AI assistant do more than just answer customer questions? Can it actually understand a customer's problem, extract useful information, and take the right action?**

That was the idea behind **TeleSupport AI**, an AI-powered telecom customer support prototype I built using Large Language Models (LLMs), Pydantic, and LangChain.

While working on this project, I explored how LLMs can understand unstructured customer messages, convert them into structured data, and interact with Python tools to perform different support-related tasks.

I divided the project into two main parts:

1. **📋 Structured Customer Data Extraction:** Extracting and validating customer information, issue categories, sentiment, urgency, and summaries from natural-language messages.
2. **🛠️ AI-Powered Tool Calling:** Building an interactive support assistant that understands customer requests and dynamically selects the appropriate tools to retrieve account information, recommend data packages, create support tickets, and check network status.

## 🎯 Project Objectives

- Design a structured customer information schema using Pydantic.
- Extract customer information from natural-language messages using a cloud-based LLM.
- Integrate a local Ollama model through an OpenAI-compatible API.
- Compare cloud and local models based on schema compliance, extraction results, and response latency.
- Develop custom telecom support tools using LangChain.
- Build an AI agent that dynamically selects tools based on customer intent.
- Test the assistant using different customer scenarios and interactive conversations.

## 💻 Technologies Used

- **Language:** Python
- **Data Validation:** Pydantic
- **LLM Integration:** OpenAI Python SDK, OpenRouter API
- **Cloud Model:** GPT-4o-mini
- **Local LLM:** Ollama, Gemma 4 E4B
- **AI Framework:** LangChain, LangChain OpenAI
- **Environment:** Google Colab

## ⚙️ Project Workflow

![TeleSupport AI Workflow](results/telesupport_workflow.png)

### 📋 Part 1: Structured Customer Data Extraction

#### 1. Pydantic Schema Design

I started by designing a `CustomerTicket` model using Pydantic to define how customer information should be extracted and validated.

The schema contains seven fields:

| Field | Description |
|---|---|
| `name` | Customer's name |
| `phone` | Customer's phone number |
| `location` | Customer's location |
| `category` | Main issue category |
| `sentiment` | Customer's emotional tone |
| `urgency` | Urgency level from 1 to 5 |
| `summary` | Short summary of the message |

I also added validation rules to make the extracted information more consistent:

- **Category:** `BALANCE`, `INTERNET`, `RECHARGE`, `SIM`, `COMPLAINT`, or `OTHER`.
- **Sentiment:** `Positive`, `Negative`, or `Neutral`.
- **Urgency:** An integer between 1 and 5.
- **Missing Information:** Represented as `"Unknown"`.

This helped me understand how Pydantic can turn an LLM's generated output into structured, validated data.

#### 2. ☁️ Cloud LLM Integration

Next, I integrated **GPT-4o-mini through OpenRouter** using the OpenAI Python SDK.

I prepared five sample telecom customer messages covering different situations, such as network problems, SIM issues, balance inquiries, billing complaints, and positive feedback.

The model processes each message and generates JSON output, which is then validated against the `CustomerTicket` schema using Pydantic.

#### 3. 🖥️ Local Ollama Model Integration

I also wanted to explore how a locally hosted model performs on the same extraction task.

For this, I integrated an Ollama model through its OpenAI-compatible API endpoint.

**Local Model:** `gemma4:e4b`

I used the same five customer messages to compare its extraction results with the cloud-based GPT-4o-mini model.

#### 4. ⚖️ Cloud vs. Local Model Comparison

One interesting part of this project was comparing the cloud and local models.

I evaluated them across three areas:

**A. Schema Compliance**

Both models successfully generated structured outputs that passed Pydantic validation for all five test messages.

**B. Processing Latency**

The notebook's comparative analysis reported the following approximate average response times:

| Model | Average Latency |
|---|---:|
| GPT-4o-mini (OpenRouter) | 1.68 seconds |
| Gemma 4 E4B (Ollama) | 53.78 seconds |

The first Ollama request took approximately 236.50 seconds, while subsequent requests took between 6.24 and 10.86 seconds.

This showed me how initial model loading and cold-start overhead can affect local model performance.

**C. Extraction Fidelity**

I also compared the extracted customer information, issue categories, and urgency scores.

Although both models passed schema validation, they sometimes interpreted the same customer message differently. For example, they could assign different urgency levels or classify an issue differently.

This was an important learning experience because **valid structured output does not always mean the extracted information is interpreted identically.**

---

### 🛠️ Part 2: AI-Powered Telecom Support Assistant

After completing the structured extraction part, I moved on to building an interactive telecom support assistant using LangChain.

#### 1. Custom Tool Development

I created four custom Python tools using LangChain's `@tool` decorator.

| Tool | Functionality |
|---|---|
| `get_balance()` | Retrieves a customer's account balance and validity date. |
| `get_data_packages()` | Finds internet packages based on validity duration. |
| `create_support_ticket()` | Creates a support ticket with a unique ticket ID and priority. |
| `check_network_status()` | Checks network availability and reported outages in a specified area. |

For this prototype, I used mock customer, package, and network databases to simulate telecom support operations.

#### 2. 🔗 LLM Configuration

I configured GPT-4o-mini through OpenRouter using LangChain's `ChatOpenAI` integration.

I also created a system prompt to define the assistant's role, responsibilities, and the situations in which each tool should be used.

An important part of this implementation was allowing the assistant to call multiple tools when a customer's request required more than one operation.

#### 3. 🧠 AI Agent Creation

I used LangChain's `create_agent()` to connect the language model with all four custom tools.

Instead of manually deciding which function to execute for every request, the agent identifies the customer's intent and dynamically selects the appropriate tool.

For example:

- 💰 A balance inquiry triggers `get_balance()`.
- 📦 A request for monthly internet packages triggers `get_data_packages()`.
- 🎫 A customer complaint can trigger `create_support_ticket()`.
- 📡 A network problem inquiry triggers `check_network_status()`.

This helped me understand how LLMs can interact with external Python functions through tool calling.

#### 4. 💬 Interactive Chatbot

I implemented a continuous conversation loop using Python's `while True`.

Customers can enter their questions, receive responses from the AI assistant, and continue interacting until they type `exit`.

This made it possible to test the agent through a simple conversational interface.

#### 5. 🧪 Validation Testing

Finally, I prepared four test scenarios to evaluate the assistant's behavior:

1. **General Greeting:** Responding to a greeting without calling any tool.
2. **Balance Inquiry:** Retrieving customer account information.
3. **Combined Request:** Finding monthly data packages and helping with an internet problem.
4. **Network Status:** Checking network availability for Uttara.

I also recorded the tools called and the assistant's final responses in validation logs.

## 📚 Key Learnings

This project gave me an opportunity to work with several important concepts in practical LLM development.

Some of my key learnings include:

- Designing structured data schemas and validation rules with Pydantic.
- Extracting useful information from unstructured text using LLMs.
- Integrating cloud-based and locally hosted language models.
- Connecting Ollama through an OpenAI-compatible API.
- Comparing model latency and extraction behavior.
- Creating custom tools using LangChain.
- Building AI agents with dynamic tool selection.
- Connecting LLMs with Python backend functions.
- Testing AI-powered workflows through different customer scenarios.

## 💡 My Key Takeaway

One of the biggest things I learned from this project is that building a useful AI assistant involves much more than connecting an LLM to a chatbot interface.

An effective assistant needs to understand the user's intent, extract reliable information, select the appropriate tools, and use the results to provide a meaningful response.

Working on both structured data extraction and dynamic tool calling helped me understand how LLMs can interact with backend functions to automate practical tasks.

I'm particularly interested in exploring more advanced AI agents and building systems that can do more than simply generate text.

## 📁 Project Structure

```text
telesupport-ai/
│
├── results/
│   └── telesupport_workflow.png
│
├── telesupport_ai.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/salmanfarsiali/telesupport-ai.git
   ```

2. Navigate to the project directory:

   ```bash
   cd telesupport-ai
   ```

3. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure your OpenRouter API key.

5. Open `telesupport_ai.ipynb` in Google Colab or Jupyter Notebook.

6. Run the notebook cells in order.

**For local model comparison:**

- Install [Ollama](https://ollama.com/).
- Start the Ollama service.
- Pull the required model:

  ```bash
  ollama pull gemma4:e4b
  ```

**🔐 API Key Note:** The notebook retrieves the OpenRouter API key from Google Colab Secrets using `OPENROUTER_API_KEY`. If you run it outside Colab, configure the key using a secure environment-variable method. Never commit API keys or other secrets to GitHub.

## 📌 Project Information

- **Project:** TeleSupport AI
- **Category:** AI Agents | Large Language Models | NLP
- **Cloud Model:** GPT-4o-mini
- **Local Model:** Gemma 4 E4B
- **Framework:** LangChain
- **Data Validation:** Pydantic
- **Tool Integration:** LangChain Custom Tools

---

### 🎯 Project Focus

This project was another valuable step in my journey toward becoming an AI/ML Engineer.

It helped me move beyond basic LLM usage and gain hands-on experience with structured extraction, model integration, custom tools, and AI agents.

I'm looking forward to applying these concepts in more advanced AI-powered applications! 🚀
