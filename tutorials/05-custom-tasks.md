# Tutorial 5: Custom Tasks

**Time:** 15 minutes  
**Goal:** Design your own swarm for any use case

---

## The Recipe

Every swarm follows this pattern:

```
1. Define what your LLM should do (system prompt)
2. Create the swarm
3. Add agents
4. Feed it tasks
5. Check the results
```

Let's build 3 different examples.

---

## Example 1: Email Classifier

**Task:** Categorize incoming emails (support, sales, spam, etc.)

```python
from spl_swarm import SPLSwarm

def email_classifier(email_text):
    """Classify an email into categories."""
    
    # In real use, this calls your LLM with a prompt like:
    # "Classify this email: {email_text}. Categories: support, sales, spam, newsletter"
    
    email_lower = email_text.lower()
    
    if any(word in email_lower for word in ["help", "broken", "issue", "problem"]):
        return "CATEGORY: support"
    elif any(word in email_lower for word in ["buy", "price", "quote", "purchase"]):
        return "CATEGORY: sales"
    elif any(word in email_lower for word in ["unsubscribe", "newsletter"]):
        return "CATEGORY: newsletter"
    elif any(word in email_lower for word in ["winner", "free", "click here"]):
        return "CATEGORY: spam"
    else:
        return "CATEGORY: general"

# Create swarm
swarm = SPLSwarm(
    llm_func=email_classifier,
    persistence_path="email_classifier.json",
    confidence_threshold=0.6
)

swarm.add_agent("classifier-1")
swarm.add_agent("classifier-2")

# Test emails
emails = [
    "Hi, I'm having a problem with my order",
    "I'd like to get a price quote for 100 units",
    "CONGRATULATIONS! You've won a FREE iPhone!",
    "My product is broken, please help",
    "Can I buy this in bulk?",
]

for email in emails:
    result = swarm.process(email)
    print(f"{result['response']} | {email[:40]}...")
```

---

## Example 2: Code Review Helper

**Task:** Review code snippets and suggest improvements

```python
from spl_swarm import SPLSwarm

def code_reviewer(code):
    """Review code and suggest improvements."""
    
    suggestions = []
    code_lower = code.lower()
    
    # Simple pattern matching (real version uses LLM)
    if "print(" in code and "logging" not in code_lower:
        suggestions.append("Consider using logging instead of print statements")
    
    if "except:" in code or "except Exception:" in code:
        suggestions.append("Avoid bare except clauses - catch specific exceptions")
    
    if "password" in code_lower and "hash" not in code_lower:
        suggestions.append("Never store passwords in plain text - use hashing")
    
    if "sleep(" in code:
        suggestions.append("Avoid sleep() in production code - use async/events")
    
    if not suggestions:
        return "Code looks good! No major issues found."
    
    return "Suggestions:\n- " + "\n- ".join(suggestions)

swarm = SPLSwarm(
    llm_func=code_reviewer,
    persistence_path="code_review.json",
    confidence_threshold=0.7
)

swarm.add_agent("reviewer")

# Test code snippets
snippets = [
    "print('debug info')\npassword = 'secret123'",
    "try:\n    risky_operation()\nexcept:\n    pass",
    "import time\ntime.sleep(5)",
]

for code in snippets:
    result = swarm.process(code)
    print(f"Code: {code[:30]}...")
    print(f"Review: {result['response']}\n")
```

---

## Example 3: Quiz Bot

**Task:** Answer trivia questions and remember correct answers

```python
from spl_swarm import SPLSwarm

def quiz_answerer(question):
    """Answer trivia questions."""
    
    # Knowledge base (real version uses LLM)
    knowledge = {
        "capital of france": "Paris",
        "largest planet": "Jupiter",
        "wrote hamlet": "William Shakespeare",
        "fastest land animal": "Cheetah",
        "chemical symbol for gold": "Au",
        "year moon landing": "1969",
    }
    
    question_lower = question.lower()
    
    for key, answer in knowledge.items():
        if key in question_lower:
            return f"The answer is: {answer}"
    
    return "I don't know that one. Let me learn it!"

swarm = SPLSwarm(
    llm_func=quiz_answerer,
    persistence_path="quiz_memory.json",
    confidence_threshold=0.5
)

swarm.add_agent("quiz-master")

# Quiz time!
questions = [
    "What is the capital of France?",
    "What's the largest planet in our solar system?",
    "What is the capital of France?",  # Repeat - should be cached!
    "Who wrote Hamlet?",
    "Largest planet?",  # Variation - should match!
]

print("🎯 QUIZ TIME!\n")

for q in questions:
    result = swarm.process(q)
    source = "📚 Memory" if result["layer"] == 1 else "🧠 Thinking"
    print(f"Q: {q}")
    print(f"A: {result['response']} ({source})\n")
```

---

## Template: Build Your Own

Copy this template and customize:

```python
from spl_swarm import SPLSwarm

# Step 1: Define your task
def my_task_handler(input_text):
    """
    What should your swarm do?
    
    - Customer support? Parse questions and give answers
    - Classification? Return categories
    - Data extraction? Pull out structured info
    - Translation? Convert between languages
    
    Replace this with your actual LLM call!
    """
    
    # YOUR LLM LOGIC HERE
    # Example with OpenAI:
    # response = openai.chat.completions.create(
    #     model="gpt-4o-mini",
    #     messages=[
    #         {"role": "system", "content": "You are a helpful assistant that..."},
    #         {"role": "user", "content": input_text}
    #     ]
    # )
    # return response.choices[0].message.content
    
    return f"Processed: {input_text}"

# Step 2: Create swarm
swarm = SPLSwarm(
    llm_func=my_task_handler,
    persistence_path="my_task_memory.json",  # Where to save patterns
    confidence_threshold=0.6,  # Lower = more caching, Higher = more accurate
)

# Step 3: Add agents
swarm.add_agent("worker-1")
swarm.add_agent("worker-2")
# Add more as needed...

# Step 4: Process your data
inputs = [
    "First input",
    "Second input",
    "Similar to first",  # Should be cached!
]

for item in inputs:
    result = swarm.process(item)
    print(f"Layer {result['layer']}: {item[:50]}")

# Step 5: Check results
swarm.report()
```

---

## Tuning Tips

### Confidence Threshold

```python
# Low (0.4-0.6): Aggressive caching
# - More patterns reused
# - Faster, cheaper
# - Might use wrong cached answer sometimes

# High (0.8-0.95): Conservative
# - Fewer patterns reused
# - More accurate
# - More LLM calls
```

### Best Practices

1. **Start with high threshold** (0.85) and lower if accuracy is good
2. **Monitor the report** - suppression rate tells you efficiency
3. **Clear memory when needed** - delete the JSON file to start fresh
4. **Use descriptive agent names** - helps with debugging

---

## Common Patterns

| Use Case | Confidence | Notes |
|----------|------------|-------|
| Customer Support | 0.5-0.7 | High repetition, OK if slightly wrong |
| Classification | 0.6-0.8 | Moderate accuracy needs |
| Code Review | 0.7-0.9 | Need more precision |
| Quiz/Facts | 0.8-0.95 | Wrong answers are bad |

---

## You're Ready!

You now know how to:
- ✅ Create a swarm
- ✅ Add multiple agents
- ✅ Process tasks
- ✅ Watch it learn
- ✅ Build custom use cases

Go build something cool! 🚀

---

## Further Reading

- [What is a Pattern?](../concepts/what-is-a-pattern.md)
- [How Matching Works](../concepts/how-matching-works.md)
- [When to Use Swarms](../concepts/when-to-use-swarms.md)
