# Tutorial 4: Multiple Agents

**Time:** 10 minutes  
**Goal:** Run multiple agents and see them share knowledge instantly

---

## Why Multiple Agents?

- **Handle more requests** - Process tasks in parallel
- **Share knowledge** - What one learns, all know
- **Specialize** - Different agents can handle different domains

---

## The Magic: Shared Memory

```
┌─────────┐    ┌─────────┐    ┌─────────┐
│ Agent A │    │ Agent B │    │ Agent C │
└────┬────┘    └────┬────┘    └────┬────┘
     │              │              │
     └──────────────┼──────────────┘
                    │
            ┌───────▼───────┐
            │ SHARED MEMORY │
            │  (patterns)   │
            └───────────────┘
```

When Agent A learns something → Agents B and C can use it immediately.

---

## Step 1: Create a Swarm with Multiple Agents

```python
from spl_swarm import SPLSwarm

def my_llm(prompt):
    # Your LLM here
    return f"Answer to: {prompt}"

swarm = SPLSwarm(
    llm_func=my_llm,
    persistence_path="team_memory.json"
)

# Add your team
swarm.add_agent("Alice")
swarm.add_agent("Bob")
swarm.add_agent("Charlie")

print(f"Team size: {len(swarm.agents)} agents")
```

---

## Step 2: Send Requests to Specific Agents

```python
# Send to a specific agent
result = swarm.process("Hello!", agent_name="Alice")
print(f"Handled by: {result['agent']}")  # Alice
```

---

## Step 3: Round-Robin (Automatic)

If you don't specify an agent, requests are distributed automatically:

```python
for i in range(6):
    result = swarm.process(f"Question {i}")
    print(f"Question {i} → {result['agent']}")
```

Output:
```
Question 0 → Alice
Question 1 → Bob
Question 2 → Charlie
Question 3 → Alice
Question 4 → Bob
Question 5 → Charlie
```

Work is evenly distributed!

---

## Step 4: Knowledge Sharing in Action

This is the key demo. Watch how Agent B benefits from Agent A's learning:

```python
from spl_swarm import SPLSwarm
import os

# Clean start
if os.path.exists("team_memory.json"):
    os.remove("team_memory.json")

def support_llm(prompt):
    if "password" in prompt.lower():
        return "Go to Settings > Reset Password"
    return f"Let me help with: {prompt}"

swarm = SPLSwarm(
    llm_func=support_llm,
    persistence_path="team_memory.json",
    confidence_threshold=0.5
)

swarm.add_agent("Alice")
swarm.add_agent("Bob")

# Alice gets a password question (has to use LLM)
print("=== Alice handles first password question ===")
r1 = swarm.process("How do I reset my password?", agent_name="Alice")
print(f"Agent: {r1['agent']}, Layer: {r1['layer']}")

# Bob gets a similar question (should use Alice's pattern!)
print("\n=== Bob gets similar question ===")
r2 = swarm.process("I need to reset my password", agent_name="Bob")
print(f"Agent: {r2['agent']}, Layer: {r2['layer']}")

if r2['layer'] == 1:
    print("✅ Bob used Alice's learned pattern!")
```

Output:
```
=== Alice handles first password question ===
🧠 Alice learned new pattern: 645036b5fdb3
Agent: Alice, Layer: 2

=== Bob gets similar question ===
Agent: Bob, Layer: 1
✅ Bob used Alice's learned pattern!
```

**Bob didn't need to call the LLM!** He used what Alice learned.

---

## Step 5: Check Per-Agent Stats

```python
for agent_name, agent in swarm.agents.items():
    stats = agent.stats()
    print(f"{agent_name}:")
    print(f"  Processed: {stats['total_processed']}")
    print(f"  Used LLM: {stats['layer_2_count']}")
    print(f"  Used cache: {stats['layer_1_count']}")
    print()
```

---

## Full Example: Customer Support Team

```python
from spl_swarm import SPLSwarm
import os

# Clean start
if os.path.exists("support_team.json"):
    os.remove("support_team.json")

def support_bot(q):
    q = q.lower()
    if "password" in q:
        return "To reset: Settings > Security > Reset Password"
    elif "refund" in q:
        return "Refunds available within 30 days. Email support@company.com"
    elif "shipping" in q:
        return "Standard shipping: 5-7 days. Express: 2-3 days."
    return f"I'll help with: {q}"

swarm = SPLSwarm(
    llm_func=support_bot,
    persistence_path="support_team.json",
    confidence_threshold=0.5
)

# Support team
swarm.add_agent("Morning-Shift")
swarm.add_agent("Afternoon-Shift")
swarm.add_agent("Night-Shift")

# Simulate a day of questions
questions = [
    ("Morning-Shift", "How do I reset my password?"),      # New → LLM
    ("Morning-Shift", "What's your refund policy?"),       # New → LLM
    ("Afternoon-Shift", "Password reset help"),            # Similar → Cache!
    ("Afternoon-Shift", "Can I get a refund?"),            # Similar → Cache!
    ("Night-Shift", "I forgot my password"),               # Similar → Cache!
    ("Night-Shift", "How to get my money back?"),          # Similar → Cache!
]

print("Simulating a day of support...\n")

for agent, question in questions:
    result = swarm.process(question, agent_name=agent)
    status = "🧠 LLM" if result["layer"] == 2 else "⚡ CACHED"
    print(f"{agent}: \"{question[:30]}...\" → {status}")

print("\n" + "="*50)
swarm.report()
```

Output:
```
Simulating a day of support...

Morning-Shift: "How do I reset my password?..." → 🧠 LLM
Morning-Shift: "What's your refund policy?..." → 🧠 LLM
Afternoon-Shift: "Password reset help..." → ⚡ CACHED
Afternoon-Shift: "Can I get a refund?..." → ⚡ CACHED
Night-Shift: "I forgot my password..." → ⚡ CACHED
Night-Shift: "How to get my money back?..." → ⚡ CACHED

==================================================
🐝 SPL SWARM STATUS REPORT
==================================================
Agents: 3
Total requests processed: 6
Suppression rate (Layer 1): 66.7%
LLM calls (Layer 2): 2
```

Morning shift learned 2 patterns. Afternoon and Night shifts used them for free!

---

## Key Takeaways

1. **Add agents with `add_agent()`** - Name them whatever you want
2. **Round-robin is automatic** - Or specify `agent_name` for control
3. **Knowledge is instant** - No sync delay, all agents see new patterns immediately
4. **Stats are per-agent** - See who's learning vs who's reusing

---

## Next

👉 [Tutorial 5: Custom Tasks](05-custom-tasks.md) - Build your own use case
