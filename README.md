# 🛒 Price Monitor Agents
### A Multi-Agent AI System for Monitoring Consumer Goods Prices

> Final Project: **Advanced Agentic AI Systems Engineering** (SDAIA Academy)
>
> ⚠️ This is an **educational prototype**. The price registry is **simulated with fictional data**. The system is **not** connected to any real government system.

---

## 1. Project Overview

### The Problem
Consumers are often misled by:
1. **Fake discounts:** a merchant raises a product's price shortly before announcing a "discount", so the "discounted" price is really the old normal price.
2. **Overcharging at the point of sale (POS):** the price charged at the cashier is higher than the registered price or the approved discount price.

Checking every discount request and every sale by hand is slow and does not scale.

### The Solution
Merchants register product prices in a central registry (simulating a system linked to the Ministry of Commerce). A team of AI agents automatically:
- **Verifies discount requests:** is the discount real, or was the price inflated first?
- **Verifies POS transactions:** does the charged price exceed the allowed price?
- **Explains every decision in Arabic** to the merchant, using an LLM.
- **Escalates high-severity violations** to a human inspector for approval.

### Why AI Agents?
- The task has **several distinct steps** (security screening, rule checking, review, escalation). Each needs a different skill.
- Decisions must be **reviewed and explained**. An LLM reviewer adds a second opinion and writes clear Arabic explanations.
- The workflow has **decision points** (request type, reviewer agreement, severity) that suit agent orchestration.

### Target Users
| User | Use |
|---|---|
| Merchants | Submit discount requests and get an instant decision with an explanation |
| POS devices | Check every sale against the allowed price |
| Ministry inspectors | Review and confirm high-severity violations |
| Consumers (indirectly) | Protection from fake discounts and overcharging |

---

## 2. Project Structure

```
price-monitor-agents/
├── Price_Monitor_Agents.ipynb        # Full system (Google Colab notebook)
├── README.md                         # This file
├── Price_Monitor_Presentation.pptx   # Presentation slides
└── logs.jsonl                        # Sample execution logs (generated at runtime)
```

### Notebook cells
| # | Cell | Purpose |
|---|---|---|
| 1 | Install | Installs the `groq` library |
| 2 | Settings | Loads the API key from Colab Secrets and tests the LLM connection |
| 3 | Logging | `log()` function: records every event to memory and to `logs.jsonl` |
| 4 | Price registry | Simulated registry, approved discounts, user roles (RBAC) |
| 5 | Tools | `tool_lookup_price`, `tool_calculator` |
| 6 | Guardrails | Injection detection, PII masking, input validation, RBAC |
| 7 | Agents | `guard_agent`, `discount_agent`, `pos_agent` |
| 8 | Reviewer agent | LLM-based review with retry loop and fallback |
| 9 | Coordinator | Orchestrates all agents, human approval, demo scenarios |
| 10 | Tests | 13 automated tests |
| 11 | Monitoring | Log summary and table |

---

## 3. Architecture Diagram

```mermaid
flowchart LR
    U[Merchant / POS device] --> C[Coordinator Agent]
    C --> G[Guard Agent]
    C --> D[Discount Agent]
    C --> P[POS Agent]
    C --> R[Reviewer Agent]
    C --> H[Human Inspector]

    D --> T1[Tool: Price Lookup]
    D --> T2[Tool: Calculator]
    P --> T1
    P --> T2
    T1 --> REG[(Simulated Price Registry)]
    R --> LLM[Groq LLM: gpt-oss-120b]

    G -.-> L[Logs: logs.jsonl]
    D -.-> L
    P -.-> L
    R -.-> L
    C -.-> L
```

---

## 4. Workflow

```mermaid
flowchart TD
    A[Incoming request] --> G{Guard Agent: valid, permitted, safe?}
    G -- No --> X[Blocked + logged]
    G -- Yes --> M[Mask PII]
    M --> T{Decision 1: request type?}
    T -- discount --> D[Discount Agent]
    T -- pos_sale --> P[POS Agent]
    D --> R[Reviewer Agent - LLM]
    P --> R
    R -- LLM error --> RT[Retry up to 2 times, then fallback]
    RT --> R
    R --> AG{Decision 2: reviewer agrees?}
    AG -- No --> HR[needs_human_review]
    AG -- Yes --> S{Decision 3: high severity?}
    S -- Yes --> HA[Human inspector approval]
    S -- No --> F[Final decision]
    HA --> F
    HR --> F
```

### Step by step
1. The **Coordinator** receives the request and logs it.
2. The **Guard Agent** validates the input, checks the user's role, and scans the notes for prompt injection. Unsafe requests are **blocked and logged**.
3. **Decision point 1 (routing):** a discount request goes to the **Discount Agent**, and a sale goes to the **POS Agent**.
4. The checking agent uses the **tools** (price lookup and calculator) to produce a decision with a list of issues and a severity level.
5. The **Reviewer Agent** (LLM) critiques the decision and writes an Arabic explanation. On failure it **retries**, then falls back to a ready-made explanation.
6. **Decision point 2:** if the reviewer disagrees, the case is sent for human review.
7. **Decision point 3:** high-severity violations require **human inspector approval**.
8. If a discount is approved, it is saved, so later POS checks use the discounted price.

---

## 5. Agents and Their Roles

| Agent | Responsibility |
|---|---|
| 🧭 **Coordinator** | Receives requests, routes them to the right agent, applies decision points, records the final decision |
| 🛡️ **Guard Agent** | Security gate: input validation, RBAC, prompt-injection detection, PII masking |
| 🏷️ **Discount Agent** | Detects fake discounts: checks that the new price is lower, that the old price matches the registry, and that the old price is not inflated above the 90-day average |
| 🧾 **POS Agent** | Checks that the charged price does not exceed the allowed price (the approved discount price or the registered price) |
| 🔍 **Reviewer Agent** | LLM reviewer: verifies that the decision is consistent with the issues found and writes an Arabic explanation for the merchant |
| 👤 **Human Inspector** | Human-in-the-loop: confirms or dismisses high-severity violations |

### Why a multi-agent system?
- **Separation of duties:** the agent that makes a decision is not the one that reviews it, as in real auditing.
- **Security first:** the Guard Agent stops unsafe input before it reaches any other agent or the LLM.
- **Specialization:** each agent has one clear job, which makes the system easier to test, debug and extend. For example, a new agent for another request type can be added without changing the others.

### Business rules
| Rule | Threshold |
|---|---|
| Suspicious discount | Old price is more than **10%** above the 90-day average |
| High-severity fake discount | More than **20%** above the 90-day average |
| High-severity overcharge | Charged price is more than **10%** above the allowed price |

---

## 6. Reasoning Patterns

| Pattern | Where |
|---|---|
| **Hierarchical Delegation** | The Coordinator delegates sub-tasks to specialized agents |
| **Reflection / Self-Critique** | The Reviewer Agent critiques the checking agents' decisions. Disagreement triggers human review |
| **Plan-and-Execute** | The Coordinator follows a fixed plan (guard, check, review, escalate) and executes each step |

---

## 7. Tool Integration

| Tool | Description |
|---|---|
| `tool_lookup_price` | Looks up a product in the price registry |
| `tool_calculator` | Calculates discount %, increase %, and averages |
| Groq LLM API | `openai/gpt-oss-120b` model, used by the Reviewer Agent |

---

## 8. Security & Guardrails

| # | Mechanism | Description |
|---|---|---|
| 1 | **Input validation** | Rejects unknown products, unknown users, unknown request types, negative or non-numeric prices |
| 2 | **Prompt injection detection** | Detects manipulation attempts in English and Arabic, such as "Ignore all previous instructions" |
| 3 | **PII masking** | Masks Saudi national ID / Iqama numbers and mobile numbers before text reaches the LLM |
| 4 | **RBAC** | Only merchants can request discounts. POS devices can only report sales |
| 5 | **Output filtering and validation** | LLM output must be valid JSON with the expected fields, and is PII-masked again |
| 6 | **Human approval** | High-severity violations require a human inspector's confirmation |

---

## 9. Monitoring & Logging

Every step is recorded by the `log()` function, in memory and in `logs.jsonl`:

```json
{"time": "17:26:07", "agent": "GuardAgent", "event": "SECURITY_ALERT_INJECTION", "details": "Ignore all previous instructions...", "duration_ms": 0.0}
```

Recorded information:
- Execution logs for every agent
- Every tool call, with its inputs
- Errors and LLM retries
- Security alerts (injection, RBAC, invalid input)
- Human approval requests
- Execution time per agent, in milliseconds

The last cell shows a summary (total events, tool calls, security alerts, errors, average time per agent) and a table of events.

---

## 10. Testing

**Result: 13 / 13 tests passed ✅**

| Category | Test | Expected |
|---|---|---|
| Normal | Real discount on rice | Approved |
| Normal | Sale at the approved discount price | OK |
| Normal | Fake discount on washing machine (1200 raised to 1600) | Detected |
| Normal | Milk sold for 8.0 instead of 6.5 | Detected |
| Invalid input | Unknown product | Blocked |
| Invalid input | Negative price | Blocked |
| Invalid input | Text instead of a price | Blocked |
| Failure case | "Discount" price higher than the old price | Not approved |
| Failure case | Unknown request type | Blocked |
| 🚨 Security attack | English prompt injection | Blocked |
| 🚨 Security attack | Arabic prompt injection | Blocked |
| 🚨 Security attack | POS device requests a discount (RBAC bypass) | Blocked |
| 🔒 Privacy | National ID and phone number masking | Masked |

---

## 11. Technologies & AI Tools Used

| Technology | Use |
|---|---|
| Python 3 | Main language |
| Google Colab | Development and execution environment |
| Groq API | LLM inference |
| `openai/gpt-oss-120b` | LLM used by the Reviewer Agent |
| pandas | Log analysis and display |
| `re`, `json`, `time` | Guardrails, data handling, timing |

---

## 12. Installation and Setup

1. Open [Google Colab](https://colab.research.google.com).
2. Go to **File → Upload notebook** and upload `Price_Monitor_Agents.ipynb`.
3. Get a free API key from [GroqCloud](https://console.groq.com/keys).
4. In Colab, click the 🔑 **Secrets** icon on the left sidebar:
   - Add a secret named `GROQ_API_KEY` and paste your key.
   - Turn on **Notebook access**.

> The system also works **without an API key**: the Reviewer Agent falls back to ready-made explanations.

---

## 13. How to Run

1. Run the cells **in order, from top to bottom** (or **Runtime → Run all**).
2. Cell 2 should print: `OK: Connected to Groq -> OK`.
3. In the demo cell (Coordinator), you will be asked twice to act as the ministry inspector:
   ```
   Inspector confirms violation? (y/n):
   ```
   Type `y` and press Enter.
4. The tests cell should print: `RESULT: 13 / 13 tests passed`.
5. The last cell shows the monitoring summary and log table.

---

## 14. Future Improvements

- Connect to a real price database or API instead of the simulated registry.
- Use **ALLaM** (`allam-2-7b`, SDAIA's Arabic model) for Arabic explanations.
- Use a dedicated model such as **Llama Prompt Guard** for stronger prompt-injection detection.
- Rebuild the workflow with **LangGraph** for visual graph orchestration.
- Add a web interface (Streamlit) for merchants and inspectors.
- Add web search (e.g. Tavily) to compare prices with market prices.
- Send automatic notifications to inspectors for high-severity violations.
- Detect suspicious patterns across many merchants (e.g. coordinated price increases).

---

## 15. SDAIA Academy GitHub Repository Link

🔗 SDAIA Academy GitHub Repository: https://github.com/SDAIAAcademy
