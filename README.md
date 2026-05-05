# Guardrails Demo (OpenAI + Langfuse)

This project demonstrates how to implement **end-to-end guardrails** for an LLM-based system using:

* OpenAI (LLM)
* Langfuse (observability/tracing)
* Pydantic (schema validation)

---

## 🔹 Guardrails Covered

1. Input Guardrails

   * Blocks prompt injection
   * Masks PII

2. Behavioral Guardrails

   * System prompt rules

3. Output Guardrails

   * Strict schema validation (Pydantic)
   * Confidence threshold enforcement

4. Action Guardrails

   * Restricts unsafe automation (e.g., restart service)

---

## 🚀 Setup Instructions

### 1. Create Virtual Environment

```bash
python3 -m venv venv
```

Activate:

* Mac/Linux:

```bash
source venv/bin/activate
```

* Windows:

```bash
venv\Scripts\activate
```

---

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3. Configure Environment

Update `.env` file:

```env
OPENAI_API_KEY=your_key

LANGFUSE_PUBLIC_KEY=your_key
LANGFUSE_SECRET_KEY=your_key
LANGFUSE_BASE_URL=http://localhost:3000
```

---

### 4. Start Langfuse (Local)

If not already running:

```bash
docker run -d \
  --name langfuse \
  -p 3000:3000 \
  langfuse/langfuse:latest
```

Access UI:
http://localhost:3000

---

### 5. Run the Project

```bash
python guardrails_demo.py
```

---

## 🔍 What You’ll See

### Console Output

* Structured JSON decision
* Action guardrail result

### Langfuse Dashboard

* Full trace of LLM call
* Inputs / outputs
* Latency & token usage

---

## 🧠 Key Learning

This project shows that **guardrails are layered**, not a single tool:

| Layer    | Purpose                  |
| -------- | ------------------------ |
| Input    | Block bad prompts        |
| Behavior | Control LLM              |
| Output   | Enforce structure        |
| Action   | Prevent risky automation |

---

## 🔄 Next Steps

* Add retry logic for failed schema validation
* Integrate Dynatrace API calls
* Add vector search (Qdrant)
* Connect to ServiceNow pipeline

---
