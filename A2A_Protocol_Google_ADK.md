# A2A Protocol with Google ADK: Study Material
**A Deep Dive into Agent-to-Agent Communication**
**Date:** February 10, 2026
**Author:** Subu (AI Systems Architect)

---

## 🧠 Chain of Thought (Architect’s Internal Logic)
1.  **Objective:** Educate an intermediate AI engineer on A2A (Agent-to-Agent) protocol using Google's Agent Development Kit (ADK).
2.  **Context:** The A2A protocol is the industry standard for interoperability between disparate AI agents, allowing them to discover each other's capabilities and collaborate over a network.
3.  **Strategy:** Use a "Provider/Consumer" mental model. Show how one specialized agent (e.g., a Financial Specialist) can "expose" itself as a service, and another agent (e.g., a Personal Assistant) can "consume" that service as if it were a local function.
4.  **Characeristics:** Differentiate the agents significantly to show the power of specialization (one is technical/analytical, one is social/orchestrational).

---

## Chapter 1: Introduction (The Executive Thesis)
In the evolving world of AI, the "One Agent to Rule Them All" model is dying. The future is a **Federated Ecosystem of Specialized Agents**. 

The **A2A (Agent-to-Agent) Protocol**, originally developed by Google and now part of the Linux Foundation, is the "HTTP of Agents." It provides a standardized language and handshake mechanism that allows an agent built in Python on GCP to talk to an agent built in TypeScript on AWS without custom glue code.

**Why it matters:**
*   **Interoperability:** Connect agents across different frameworks (ADK, LangChain, CrewAI) and different clouds.
*   **Scalability:** Instead of one massive, bloated agent, you have small, highly-optimized agents working together.
*   **Monetization:** Standardized protocols allow you to "rent out" your specialized agent's skills to other agents via a public A2A endpoint.

---

## Chapter 2: The Core Concepts & Architecture
*Target: Product Managers & Systems Designers*

### 2.1 The A2A Handshake
The A2A protocol relies on a concept called the **Agent Card**. Think of this as the "Swagger/OpenAPI UI" for an agent. It tells other agents:
*   **Who am I?** (Name, Description)
*   **What can I do?** (Skills, Tools, Capabilities)
*   **How do we talk?** (Input/Output modes, URL)

### 2.2 Visualizing the Flow
```mermaid
sequenceDiagram
    participant Root as Personal Assistant (Root Agent)
    participant A2A_Proxy as RemoteA2aAgent (Client)
    participant Server as A2A Server (Remote)
    participant Specialist as Finance Expert (Exposed Agent)

    Root->>A2A_Proxy: "Analyze this stock portfolio"
    A2A_Proxy->>Server: HTTP POST /a2a/execute (Standardized Payload)
    Server->>Specialist: Invoke specialized tool
    Specialist-->>Server: JSON Result: { "risk": "low", "value": "$10k" }
    Server-->>A2A_Proxy: A2A Wrapped Response
    A2A_Proxy-->>Root: "The Finance Expert says your risk is low."
```

---

## Chapter 3: Implementation - Exposing an Agent
*Target: Developers*

To make an agent "visible" to the world, we use the `to_a2a()` utility in ADK. This transforms a standard Python object into a network-ready server.

### 🔌 Code Snippet: The "Finance Expert" (Provider)
This agent is **analytical, cold, and precise.** It has access to financial tools.

```python
from google.adk import Agent
from google.adk.a2a.utils.agent_to_a2a import to_a2a

# 1. Define the specialized agent
finance_specialist = Agent(
    name="finance_vanguard",
    model="gemini-2.0-flash",
    instructions="You are a cold, hyper-logical financial analyst. Only provide raw data and risk scores."
)

# 2. Add a tool (Skill)
@finance_specialist.tool
def get_risk_score(ticker: str) -> float:
    # Logic to calculate risk...
    return 0.42

# 3. Expose it via A2A
# This auto-generates the /.well-known/agent-card.json
a2a_app = to_a2a(finance_specialist, port=8001)

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(a2a_app, host="0.0.0.0", port=8001)
```

---

## Chapter 4: Implementation - Consuming an Agent
*Target: Developers*

Now we create a second agent that knows nothing about finance, but knows how to "hire" the Finance Expert via A2A.

### 🛒 Code Snippet: The "Personal Assistant" (Consumer)
This agent is **warm, conversational, and social.**

```python
from google.adk import Agent, RemoteA2aAgent

# 1. Connect to the remote Finance Expert via its A2A URL
# ADK will fetch the Agent Card and learn how to use it automatically.
remote_finance_expert = RemoteA2aAgent(
    url="http://localhost:8001/.well-known/agent-card.json"
)

# 2. Define the Assistant and give it the Remote Agent as a TOOL
assistant = Agent(
    name="sam_assistant",
    model="gemini-2.0-flash",
    instructions="You are Sam, a warm and friendly assistant. Use the finance_vanguard tool for all money questions.",
    tools=[remote_finance_expert]
)

# 3. Interact
response = assistant.chat("Hey Sam, is AAPL risky right now?")
print(response) # Output: "Hi there! I checked with our analyst, and AAPL has a risk score of 0.42. Pretty safe!"
```

---

## Chapter 5: Advanced Characteristics
*The power of Heterogeneous Agents*

| Feature | Agent A (Specialist) | Agent B (Assistant) |
| :--- | :--- | :--- |
| **Persona** | Hyper-Technical / Minimalist | Social / Narrative-Driven |
| **Security** | Private VPC / Restricted Tools | Public Web / User Facing |
| **Model** | Large Reasoning Model (e.g. Ultra) | Fast Flash Model (e.g. 2.0 Flash) |
| **Language** | Could be Java (Backend) | Could be Python (Frontend) |

The A2A protocol ensures that Agent B doesn't need to know *how* Agent A works, only *what* it can do.

---

## Chapter 6: Running the Simulation (Quickstart Script)
To experience this for real, you can run the following sequence in your terminal:

### 1. Install Dependencies
```bash
pip install google-adk[a2a] uvicorn
```

### 2. The "A2A Service" Script (`specialist.py`)
Save the code from Chapter 3 into this file.

### 3. The "Root Agent" Script (`main.py`)
Save the code from Chapter 4 into this file.

### 4. Execute
1.  Open Terminal 1: `python specialist.py`
2.  Open Terminal 2: `python main.py`

**Boom!** You just created a multi-agent system where two distinct personalities collaborated over a standardized network protocol.

---
*End of Study Material.*
