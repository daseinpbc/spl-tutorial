# SPL Swarm Tutorial

**Learn how to build AI agent swarms that get smarter over time.**

A swarm is a group of AI agents that share a brain. When one agent learns something, all agents know it instantly. This saves money and makes responses faster.

---

## What You'll Learn

| Tutorial | What You'll Build | Time |
|----------|------------------|------|
| [1. Your First Swarm](tutorials/01-your-first-swarm.md) | A simple 2-agent swarm | 5 min |
| [2. Give It a Task](tutorials/02-give-it-a-task.md) | Customer support bot | 10 min |
| [3. Watch It Learn](tutorials/03-watch-it-learn.md) | See patterns form in real-time | 10 min |
| [4. Multiple Agents](tutorials/04-multiple-agents.md) | Scale to many workers | 10 min |
| [5. Custom Tasks](tutorials/05-custom-tasks.md) | Build your own use case | 15 min |

---

## Quick Start (2 minutes)

### 1. Install

```bash
pip install openai  # or: pip install anthropic
```

### 2. Copy the framework

Download the `spl_swarm/` folder from this repo.

### 3. Run this code

```python
from spl_swarm import SPLSwarm
from openai import OpenAI

client = OpenAI(api_key="your-key")

swarm = SPLSwarm(
    llm_func=lambda p: client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": p}]
    ).choices[0].message.content
)

swarm.add_agent("bot")
print(swarm.process("Hello!")["response"])
```

That's a working swarm! Now go through the [tutorials](tutorials/) to learn more.

---

## How It Works (30 second version)

```
You ask: "How do I reset my password?"
                    ↓
        ┌─────────────────────┐
        │ Have we seen this   │
        │ question before?    │
        └─────────────────────┘
           ↓ No          ↓ Yes
    ┌──────────┐    ┌──────────┐
    │ Ask the  │    │ Use the  │
    │ LLM      │    │ saved    │
    │ ($$$)    │    │ answer   │
    └──────────┘    │ (FREE)   │
         ↓          └──────────┘
    Save answer
    for next time
```

**The magic:** All your agents share the saved answers. Learn once, use everywhere.

---

## Folder Structure

```
spl-tutorial/
├── README.md           ← You are here
├── tutorials/          ← Step-by-step lessons
│   ├── 01-your-first-swarm.md
│   ├── 02-give-it-a-task.md
│   ├── 03-watch-it-learn.md
│   ├── 04-multiple-agents.md
│   └── 05-custom-tasks.md
├── examples/           ← Ready-to-run code
│   ├── hello_swarm.py
│   ├── customer_support.py
│   ├── quiz_bot.py
│   └── data_classifier.py
├── spl_swarm/          ← The framework code
│   ├── __init__.py
│   └── core.py
└── concepts/           ← Deeper explanations
    ├── what-is-a-pattern.md
    ├── how-matching-works.md
    └── when-to-use-swarms.md
```

---

## When Should You Use This?

✅ **Good for:**
- Customer support bots (same questions over and over)
- FAQ systems
- Data classification (categorizing similar items)
- Any task with repeating patterns

❌ **Not great for:**
- Every question is unique
- Creative writing
- Tasks that need real-time information

---

## Next Step

👉 Start with [Tutorial 1: Your First Swarm](tutorials/01-your-first-swarm.md)
