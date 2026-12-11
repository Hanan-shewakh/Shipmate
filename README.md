# ShipMate

An agentic AI system that helps customers track shipments, estimate delivery times, calculate shipping costs, and escalate problems to a human. It runs locally with Ollama and uses tool calling to take real actions instead of only chatting.

> Status: design phase (use case, model, tools, and system prompt defined). Implementation is in progress.

## 1. Use Case

- **Users:** customers of a shipping / e-commerce company.
- **Goal:** answer shipping questions accurately using tools, and hand off to a human when the agent cannot resolve the issue.
- **Typical requests:** "Where is my order?", "How long will delivery to Cairo take?", "How much does shipping cost?", "My package arrived damaged."

## 2. LLM and Provider

| Item | Choice |
|---|---|
| Provider | Ollama (local) |
| Model | `qwen2.5:3b` (alternative: `llama3.2:3b`) |
| Why | Free, runs locally, data stays on the machine, supports tool calling |

```bash
ollama pull qwen2.5:3b
```

Small local models are weaker at tool calling than hosted APIs, so the system prompt is kept short and explicit about when each tool should be used.

## 3. Tools

| Tool | Purpose | Input | Output | Use when |
|---|---|---|---|---|
| `track_shipment` | Get shipment status | `tracking_number` | Status, last location, expected delivery | Customer asks where their order is |
| `estimate_delivery` | Estimate delivery time | `city`, `service_type` | Expected number of days | Customer asks how long delivery takes |
| `calculate_shipping_cost` | Compute shipping price | `weight`, `destination` | Price | Customer asks about cost |
| `escalate_to_human` | Hand off to a support agent | `reason` | Confirmation of escalation | Lost, damaged, or delayed shipment |

## 4. System Prompt

```
# Role
You are a shipping support assistant for [Company Name].

# Goal
Help customers track shipments, estimate delivery, and resolve shipping issues.

# Tools
- track_shipment(tracking_number): use when the customer asks where their order is.
- estimate_delivery(city, service_type): use when asked how long delivery takes.
- calculate_shipping_cost(weight, destination): use when asked about price.
- escalate_to_human(reason): use for lost, damaged, or delayed shipments.

# Rules
- If the tracking number is missing, ask for it. Never guess.
- Always call a tool before answering about a shipment's status.
- If a tool returns an error, tell the customer honestly.
- Never share one customer's data with another.
- Do not promise delivery dates the tools did not return.

# Output format
Short, polite reply in the customer's language (Arabic or English).
Include status and expected delivery date when available.
```

## Architecture

```
Customer -> Agent (qwen2.5 + system prompt) -> chooses a tool
                                                |- track_shipment
                                                |- estimate_delivery
                                                |- calculate_shipping_cost
                                                |- escalate_to_human
                                             -> tool result -> Agent -> reply to customer
```

## Getting Started (planned)

```bash
git clone https://github.com/Hanan-shewakh/Shipmate.git
cd Shipmate
pip install -r requirements.txt
ollama pull qwen2.5:3b
python main.py
```

## Tech Stack

Python, Ollama, qwen2.5.