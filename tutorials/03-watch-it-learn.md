# Tutorial 3: Watch It Learn

**Time:** 10 minutes  
**Goal:** Understand how patterns form and see learning happen in real-time

---

## How Learning Works

When your swarm answers a new question, it does 3 things:

1. **Calls the LLM** to get an answer
2. **Extracts keywords** from the question
3. **Saves a pattern** linking those keywords to the answer

Next time it sees those keywords → it returns the saved answer.

---

## Let's Watch It Happen

```python
from spl_swarm import SPLSwarm
import json

def simple_llm(prompt):
    return f"Here's help with: {prompt}"

swarm = SPLSwarm(
    llm_func=simple_llm,
    persistence_path="learning_demo.json",
    confidence_threshold=0.5
)

swarm.add_agent("Learner")
```

---

## Step 1: First Question (Learning Happens)

```python
result = swarm.process("How do I reset my password?")

print(f"Layer: {result['layer']}")        # 2 = used LLM
print(f"New pattern? {result.get('new_pattern', False)}")
print(f"Pattern ID: {result.get('pattern_id')}")
```

Output:
```
🧠 Learner learned new pattern: 645036b5fdb3
Layer: 2
New pattern? True
Pattern ID: 645036b5fdb3
```

**It learned!** Let's see what it saved.

---

## Step 2: Peek at the Memory

```python
# Look at the saved patterns
with open("learning_demo.json") as f:
    memory = json.load(f)

for pattern in memory["patterns"]:
    print(f"Pattern: {pattern['id']}")
    print(f"  Keywords: {pattern['matcher_keywords']}")
    print(f"  Confidence: {pattern['confidence']}")
    print()
```

Output:
```
Pattern: 645036b5fdb3
  Keywords: ['reset', 'password']
  Confidence: 0.5
```

The swarm extracted "reset" and "password" as the important words.

---

## Step 3: Test Pattern Matching

Now ask a similar question:

```python
result2 = swarm.process("I need to reset my password please")

print(f"Layer: {result2['layer']}")           # Should be 1 (cached!)
print(f"Match score: {result2.get('match_score', 0):.2f}")
```

Output:
```
Layer: 1
Match score: 0.67
```

**Layer 1!** It recognized "reset" and "password" and used the cached answer.

---

## Step 4: Watch Confidence Grow

Every time a pattern is used successfully, its confidence increases:

```python
# Use the pattern a few more times
swarm.process("password reset help")
swarm.process("reset my password")
swarm.process("how to reset password")

# Check confidence now
with open("learning_demo.json") as f:
    memory = json.load(f)
    
pattern = memory["patterns"][0]
print(f"Confidence after 4 uses: {pattern['confidence']:.2f}")
print(f"Match count: {pattern['match_count']}")
```

Output:
```
Confidence after 4 uses: 0.69
Match count: 4
```

Confidence went from 0.5 → 0.69. The more it's used, the more trusted it becomes.

---

## The Learning Loop Visualized

```
Question: "How do I reset my password?"
                    │
                    ▼
         ┌─────────────────┐
         │ Extract keywords │
         │ → [reset,        │
         │    password]     │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────┐
         │ Save pattern:   │
         │ keywords → answer│
         │ confidence: 0.5 │
         └────────┬────────┘
                  │
    ══════════════╪══════════════
    NEXT TIME     │
    ══════════════╪══════════════
                  │
                  ▼
Question: "reset my password please"
                  │
                  ▼
         ┌─────────────────┐
         │ Check keywords  │
         │ "reset" ✓       │
         │ "password" ✓    │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────┐
         │ Match found!    │
         │ Return cached   │
         │ answer          │
         │ confidence++    │
         └─────────────────┘
```

---

## Full Demo Code

```python
from spl_swarm import SPLSwarm
import json
import os

# Clean start
if os.path.exists("learning_demo.json"):
    os.remove("learning_demo.json")

def simple_llm(prompt):
    if "password" in prompt.lower():
        return "To reset your password, go to Settings > Security > Reset."
    return f"Here's help with: {prompt}"

swarm = SPLSwarm(
    llm_func=simple_llm,
    persistence_path="learning_demo.json",
    confidence_threshold=0.5
)
swarm.add_agent("Learner")

# Round 1: Learn
print("=== ROUND 1: First question (will learn) ===")
r1 = swarm.process("How do I reset my password?")
print(f"Layer: {r1['layer']} (2 = LLM)")
print(f"Learned pattern: {r1.get('pattern_id')}\n")

# Round 2: Recall
print("=== ROUND 2: Similar question (should recall) ===")
r2 = swarm.process("I forgot my password, how to reset?")
print(f"Layer: {r2['layer']} (1 = cached!)")
print(f"Match score: {r2.get('match_score', 0):.2f}\n")

# Round 3: Check memory
print("=== MEMORY CONTENTS ===")
with open("learning_demo.json") as f:
    memory = json.load(f)
    for p in memory["patterns"]:
        print(f"Keywords: {p['matcher_keywords']}")
        print(f"Confidence: {p['confidence']:.2f}")
        print(f"Times used: {p['match_count']}")
```

---

## Key Insights

1. **Patterns = keywords + answer** - Simple but effective
2. **Confidence grows with use** - Reliable patterns become more trusted
3. **You can inspect the memory** - Just read the JSON file
4. **Keywords matter** - "reset" and "password" are the signal

---

## Next

👉 [Tutorial 4: Multiple Agents](04-multiple-agents.md) - Scale your swarm
