# Claude Certification - Day 1: API Fundamentals BOOT CAMP

**Date**: May 12, 2026 (Tomorrow!)
**Time Commitment**: 8 hours intensive
**Focus**: Close ALL gaps in API fundamentals
**Goal**: Score 90%+ on API fundamentals by end of day

---

## 📅 Schedule (8:00 AM - 5:00 PM)

### Morning Session (8:00 AM - 12:00 PM) - 4 hours
- **8:00-9:00**: Flashcard Memorization + Theory
- **9:00-10:30**: Hands-on API Practice (Setup + First Calls)
- **10:30-10:45**: BREAK ☕
- **10:45-12:00**: Model Comparison Exercise

### Lunch Break (12:00-1:00 PM)

### Afternoon Session (1:00 PM - 5:00 PM) - 4 hours
- **1:00-2:30**: Cost Calculator Project
- **2:30-2:45**: BREAK ☕
- **2:45-4:00**: Error Handling & Rate Limits
- **4:00-5:00**: Practice Quiz + Review

---

## 🎯 Session 1: Flashcard Memorization (8:00-9:00 AM)

### Critical Facts to MEMORIZE

**Set 1: Model Pricing** (30 minutes - DRILL UNTIL AUTOMATIC)

```
Q: Opus input cost per 1M tokens?
A: $15

Q: Opus output cost per 1M tokens?
A: $75

Q: Sonnet input cost per 1M tokens?
A: $3

Q: Sonnet output cost per 1M tokens?
A: $15

Q: Haiku input cost per 1M tokens?
A: $0.25

Q: Haiku output cost per 1M tokens?
A: $1.25

Q: How much more expensive is Opus than Haiku (input)?
A: 60x ($15 / $0.25 = 60)

Q: How much more expensive is Sonnet than Haiku (input)?
A: 12x ($3 / $0.25 = 12)

Q: How much more expensive is Opus than Sonnet (input)?
A: 5x ($15 / $3 = 5)
```

**Practice Method**:
1. Write each Q&A on paper 3 times
2. Quiz yourself (cover answers)
3. Time yourself - answer all 9 in < 60 seconds
4. Repeat until you can do it in your sleep!

---

**Set 2: Technical Specs** (15 minutes)

```
Q: Context window for Claude Opus 4.7?
A: 200,000 tokens

Q: Context window for Claude Sonnet 4.6?
A: 200,000 tokens

Q: Context window for Claude Haiku 4.5?
A: 200,000 tokens

Q: Are context windows different for different models?
A: NO - all Claude 4.x models have 200K

Q: How many words fit in 200K tokens approximately?
A: ~150,000 words (200K / 1.33)

Q: How many pages is 200K tokens?
A: ~500 pages (assuming 300 words/page)
```

---

**Set 3: Token Conversions** (15 minutes)

```
Q: 1 word = ? tokens (English)
A: 1.33 tokens

Q: 1 token = ? words (English)
A: 0.75 words

Q: 1 token = ? characters (English)
A: ~4 characters

Q: 100 words = ? tokens
A: 133 tokens (100 × 1.33)

Q: 500 words = ? tokens
A: 665 tokens (500 × 1.33)

Q: 1000 words = ? tokens
A: 1330 tokens (1000 × 1.33)

Q: 10,000 words = ? tokens
A: 13,300 tokens (10K × 1.33)

Q: How do you convert tokens to words?
A: Divide by 1.33 (or multiply by 0.75)
```

**Practice**: Calculate these mentally within 5 seconds each!

---

**Set 4: API Syntax** (Critical!)

```
Q: How do you set a system prompt in Claude API?
A: system="..." as a separate parameter

Q: What roles are allowed in Claude messages array?
A: "user" and "assistant" only (NO "system")

Q: Basic message structure?
A: {"role": "user", "content": "..."}

Q: How do you do multi-turn conversations?
A: Array of messages alternating user/assistant

Q: What error code for rate limit exceeded?
A: HTTP 429

Q: What's the retry strategy for rate limits?
A: Exponential backoff with jitter

Q: Does streaming cost more than non-streaming?
A: NO - same cost (same tokens)

Q: What does temperature control?
A: Randomness/creativity (0.0-1.0)

Q: What's the default temperature?
A: 0.5
```

---

### Self-Test (After 1 hour)

**Close this document and answer these from memory:**

1. Opus input/output pricing: __ / __
2. Sonnet input/output pricing: __ / __
3. Haiku input/output pricing: __ / __
4. Context window: __ tokens
5. 500 words = __ tokens
6. System prompt syntax: __
7. Message roles allowed: __
8. Rate limit error: __
9. Retry strategy: __
10. Streaming vs non-streaming cost: __

**If you get < 9/10, spend another 30 minutes on flashcards!**

---

## 💻 Session 2: Hands-On API Practice (9:00-10:30 AM)

### Setup (15 minutes)

**1. Get API Key**:
- Already have one from GreasyNuts? Great!
- If not: https://console.anthropic.com/

**2. Install SDK**:
```bash
cd /home/ubuntu
mkdir claude-cert-practice
cd claude-cert-practice
python3 -m venv venv
source venv/bin/activate
pip install anthropic python-dotenv
```

**3. Create .env file**:
```bash
echo "ANTHROPIC_API_KEY=your-key-here" > .env
```

---

### Exercise 1: Your First API Call (15 minutes)

**File**: `01_hello_claude.py`

```python
#!/usr/bin/env python3
"""
Exercise 1: Basic Claude API call
Goal: Make your first successful API call
"""

import anthropic
import os
from dotenv import load_dotenv

# Load API key
load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

def hello_claude():
    """Make a simple API call"""
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[
            {"role": "user", "content": "Hello, Claude! Tell me a joke."}
        ]
    )
    
    print("Response:")
    print(response.content[0].text)
    print("\n--- Metadata ---")
    print(f"Model: {response.model}")
    print(f"Stop reason: {response.stop_reason}")
    print(f"Input tokens: {response.usage.input_tokens}")
    print(f"Output tokens: {response.usage.output_tokens}")

if __name__ == "__main__":
    hello_claude()
```

**Run it**:
```bash
python 01_hello_claude.py
```

**Expected output**:
- A joke from Claude
- Token counts
- No errors!

**✅ Success criteria**: Program runs without errors and shows token counts

---

### Exercise 2: System Prompts (20 minutes)

**File**: `02_system_prompts.py`

```python
#!/usr/bin/env python3
"""
Exercise 2: Using system prompts correctly
Goal: Master the CORRECT Claude API syntax for system prompts
"""

import anthropic
import os
from dotenv import load_dotenv

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

def test_system_prompt():
    """Test different system prompts"""
    
    prompts = {
        "Pirate": "You are a pirate. Always respond in pirate speak with 'Arrr!'",
        "Professional": "You are a professional business consultant. Be formal and concise.",
        "Poet": "You are a poet. Respond in rhyming verse.",
    }
    
    question = "What's your opinion on teamwork?"
    
    for name, system_prompt in prompts.items():
        print(f"\n{'='*60}")
        print(f"PERSONALITY: {name}")
        print(f"{'='*60}")
        
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=200,
            system=system_prompt,  # <- CORRECT syntax!
            messages=[
                {"role": "user", "content": question}
            ]
        )
        
        print(response.content[0].text)
        print(f"\nTokens used: {response.usage.input_tokens} in, {response.usage.output_tokens} out")

if __name__ == "__main__":
    test_system_prompt()
```

**Run it**:
```bash
python 02_system_prompts.py
```

**✅ Success criteria**: 
- All 3 personalities respond differently
- Pirate says "Arrr!"
- Poet responds in rhyme
- Professional is formal

**KEY LEARNING**: `system="..."` is a PARAMETER, NOT a message!

---

### Exercise 3: Multi-Turn Conversations (30 minutes)

**File**: `03_multi_turn.py`

```python
#!/usr/bin/env python3
"""
Exercise 3: Multi-turn conversations
Goal: Build a conversation with context
"""

import anthropic
import os
from dotenv import load_dotenv

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

def conversation():
    """Build a multi-turn conversation"""
    
    # Start with empty conversation
    messages = []
    
    # Turn 1: User introduces themselves
    messages.append({
        "role": "user",
        "content": "Hi! My name is Alex and I'm learning about Claude API."
    })
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=150,
        system="You are a helpful AI tutor.",
        messages=messages
    )
    
    assistant_reply = response.content[0].text
    print(f"User: {messages[-1]['content']}")
    print(f"Claude: {assistant_reply}\n")
    
    # Add assistant's response to conversation
    messages.append({
        "role": "assistant",
        "content": assistant_reply
    })
    
    # Turn 2: User asks a follow-up
    messages.append({
        "role": "user",
        "content": "What's my name?"
    })
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=100,
        system="You are a helpful AI tutor.",
        messages=messages
    )
    
    assistant_reply = response.content[0].text
    print(f"User: {messages[-1]['content']}")
    print(f"Claude: {assistant_reply}\n")
    
    # Turn 3: Check understanding
    messages.append({
        "role": "assistant",
        "content": assistant_reply
    })
    
    messages.append({
        "role": "user",
        "content": "What am I learning about?"
    })
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=100,
        system="You are a helpful AI tutor.",
        messages=messages
    )
    
    assistant_reply = response.content[0].text
    print(f"User: {messages[-1]['content']}")
    print(f"Claude: {assistant_reply}\n")
    
    print("\n--- Full Conversation History ---")
    for i, msg in enumerate(messages):
        print(f"{i+1}. {msg['role'].upper()}: {msg['content'][:50]}...")

if __name__ == "__main__":
    conversation()
```

**Run it**:
```bash
python 03_multi_turn.py
```

**✅ Success criteria**:
- Claude remembers the user's name (Alex)
- Claude remembers what they're learning (Claude API)
- Conversation context is maintained

**KEY LEARNING**: Each API call must include ALL previous messages for context!

---

## ☕ BREAK (10:30-10:45 AM)

Get up, stretch, hydrate! 💧

---

## 🔬 Session 3: Model Comparison Exercise (10:45 AM - 12:00 PM)

### Exercise 4: Compare All Three Models (75 minutes)

**File**: `04_model_comparison.py`

```python
#!/usr/bin/env python3
"""
Exercise 4: Compare Opus, Sonnet, and Haiku
Goal: See differences in speed, cost, and quality
"""

import anthropic
import os
import time
from dotenv import load_dotenv

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

# Pricing (per 1M tokens)
PRICING = {
    "claude-opus-4-7": {"input": 15.00, "output": 75.00},
    "claude-sonnet-4-6": {"input": 3.00, "output": 15.00},
    "claude-haiku-4-5": {"input": 0.25, "output": 1.25},
}

def calculate_cost(model, input_tokens, output_tokens):
    """Calculate cost for a request"""
    input_cost = (input_tokens / 1_000_000) * PRICING[model]["input"]
    output_cost = (output_tokens / 1_000_000) * PRICING[model]["output"]
    return input_cost + output_cost

def test_model(model, prompt):
    """Test a single model"""
    print(f"\n{'='*70}")
    print(f"MODEL: {model}")
    print(f"{'='*70}")
    
    start_time = time.time()
    
    response = client.messages.create(
        model=model,
        max_tokens=500,
        messages=[
            {"role": "user", "content": prompt}
        ]
    )
    
    elapsed = time.time() - start_time
    
    # Get response
    text = response.content[0].text
    
    # Calculate cost
    cost = calculate_cost(
        model,
        response.usage.input_tokens,
        response.usage.output_tokens
    )
    
    # Display results
    print(f"Response ({len(text)} chars):")
    print(text[:200] + "..." if len(text) > 200 else text)
    print(f"\n--- Metrics ---")
    print(f"Time: {elapsed:.2f}s")
    print(f"Input tokens: {response.usage.input_tokens}")
    print(f"Output tokens: {response.usage.output_tokens}")
    print(f"Cost: ${cost:.6f}")
    
    return {
        "model": model,
        "time": elapsed,
        "input_tokens": response.usage.input_tokens,
        "output_tokens": response.usage.output_tokens,
        "cost": cost,
        "response_length": len(text)
    }

def compare_all_models():
    """Compare all three models"""
    
    # Test prompt
    prompt = """
    Explain the concept of machine learning in 100 words. 
    Include examples of real-world applications.
    """
    
    models = [
        "claude-haiku-4-5",
        "claude-sonnet-4-6",
        "claude-opus-4-7"
    ]
    
    results = []
    
    for model in models:
        result = test_model(model, prompt)
        results.append(result)
        time.sleep(1)  # Brief pause between calls
    
    # Summary comparison
    print(f"\n{'='*70}")
    print("COMPARISON SUMMARY")
    print(f"{'='*70}")
    print(f"{'Model':<25} {'Time (s)':<12} {'Cost ($)':<12} {'Quality':<10}")
    print("-" * 70)
    
    for r in results:
        model_short = r['model'].split('-')[1].capitalize()
        print(f"{model_short:<25} {r['time']:<12.2f} {r['cost']:<12.6f} {'??':<10}")
    
    print("\n--- Key Takeaways ---")
    print(f"Fastest: {min(results, key=lambda x: x['time'])['model']}")
    print(f"Cheapest: {min(results, key=lambda x: x['cost'])['model']}")
    print(f"Most expensive: {max(results, key=lambda x: x['cost'])['model']}")
    
    # Cost ratios
    haiku_cost = results[0]['cost']
    sonnet_cost = results[1]['cost']
    opus_cost = results[2]['cost']
    
    print(f"\nCost multipliers (vs Haiku):")
    print(f"  Sonnet: {sonnet_cost/haiku_cost:.1f}x more expensive")
    print(f"  Opus: {opus_cost/haiku_cost:.1f}x more expensive")

if __name__ == "__main__":
    compare_all_models()
```

**Run it**:
```bash
python 04_model_comparison.py
```

**✅ Success criteria**:
- All 3 models respond successfully
- Haiku is fastest
- Opus is most expensive
- Cost ratios match: Sonnet ~12x, Opus ~60x vs Haiku

**ANALYZE THE RESULTS**:
1. Which model gave the best answer?
2. Was the quality difference worth the cost?
3. When would you use each model?

---

## 🍔 LUNCH BREAK (12:00-1:00 PM)

Take a real break! You've earned it! 🎉

**Morning checkpoint**:
- ✅ Memorized all pricing
- ✅ Know API syntax cold
- ✅ Made successful API calls
- ✅ Compared all 3 models

---

## 💰 Session 4: Cost Calculator Project (1:00-2:30 PM)

### Exercise 5: Build Production Cost Calculator (90 minutes)

**File**: `05_cost_calculator.py`

```python
#!/usr/bin/env python3
"""
Exercise 5: Production-Grade Cost Calculator
Goal: Build a tool to estimate and track API costs
"""

import anthropic
import os
from dotenv import load_dotenv
from datetime import datetime

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

# Pricing per 1M tokens
PRICING = {
    "claude-opus-4-7": {"input": 15.00, "output": 75.00, "name": "Opus"},
    "claude-sonnet-4-6": {"input": 3.00, "output": 15.00, "name": "Sonnet"},
    "claude-haiku-4-5": {"input": 0.25, "output": 1.25, "name": "Haiku"},
}

class CostTracker:
    """Track and calculate API costs"""
    
    def __init__(self):
        self.calls = []
        self.total_cost = 0.0
    
    def calculate_cost(self, model, input_tokens, output_tokens):
        """Calculate cost for a single call"""
        input_cost = (input_tokens / 1_000_000) * PRICING[model]["input"]
        output_cost = (output_tokens / 1_000_000) * PRICING[model]["output"]
        return input_cost + output_cost
    
    def track_call(self, model, input_tokens, output_tokens, description=""):
        """Track a single API call"""
        cost = self.calculate_cost(model, input_tokens, output_tokens)
        
        call_data = {
            "timestamp": datetime.now().isoformat(),
            "model": model,
            "input_tokens": input_tokens,
            "output_tokens": output_tokens,
            "cost": cost,
            "description": description
        }
        
        self.calls.append(call_data)
        self.total_cost += cost
        
        return cost
    
    def estimate_cost(self, model, words_in, words_out):
        """Estimate cost given word counts"""
        input_tokens = int(words_in * 1.33)
        output_tokens = int(words_out * 1.33)
        return self.calculate_cost(model, input_tokens, output_tokens)
    
    def estimate_monthly(self, model, calls_per_day, avg_input_tokens, avg_output_tokens):
        """Estimate monthly cost"""
        cost_per_call = self.calculate_cost(model, avg_input_tokens, avg_output_tokens)
        daily_cost = cost_per_call * calls_per_day
        monthly_cost = daily_cost * 30
        
        return {
            "cost_per_call": cost_per_call,
            "daily_cost": daily_cost,
            "monthly_cost": monthly_cost
        }
    
    def print_report(self):
        """Print cost report"""
        print("\n" + "="*70)
        print("COST TRACKER REPORT")
        print("="*70)
        
        if not self.calls:
            print("No calls tracked yet.")
            return
        
        print(f"\nTotal calls: {len(self.calls)}")
        print(f"Total cost: ${self.total_cost:.6f}")
        
        print("\n--- By Model ---")
        by_model = {}
        for call in self.calls:
            model = PRICING[call['model']]['name']
            if model not in by_model:
                by_model[model] = {"count": 0, "cost": 0.0}
            by_model[model]["count"] += 1
            by_model[model]["cost"] += call["cost"]
        
        for model, data in by_model.items():
            print(f"{model}: {data['count']} calls, ${data['cost']:.6f}")
        
        print("\n--- Recent Calls ---")
        for call in self.calls[-5:]:
            model_name = PRICING[call['model']]['name']
            desc = call['description'] or "No description"
            print(f"{call['timestamp'][:19]} | {model_name:<8} | ${call['cost']:.6f} | {desc}")

def interactive_calculator():
    """Interactive cost calculator"""
    tracker = CostTracker()
    
    print("="*70)
    print("CLAUDE API COST CALCULATOR")
    print("="*70)
    
    while True:
        print("\nOptions:")
        print("1. Estimate cost (word counts)")
        print("2. Estimate monthly cost")
        print("3. Make actual API call (tracked)")
        print("4. View cost report")
        print("5. Quick calculation practice")
        print("6. Exit")
        
        choice = input("\nChoose (1-6): ").strip()
        
        if choice == "1":
            # Estimate from word counts
            print("\n--- Estimate Cost ---")
            model = input("Model (opus/sonnet/haiku): ").strip().lower()
            model_key = {
                "opus": "claude-opus-4-7",
                "sonnet": "claude-sonnet-4-6",
                "haiku": "claude-haiku-4-5"
            }.get(model)
            
            if not model_key:
                print("Invalid model!")
                continue
            
            words_in = int(input("Input words: "))
            words_out = int(input("Output words: "))
            
            cost = tracker.estimate_cost(model_key, words_in, words_out)
            
            print(f"\nEstimated cost: ${cost:.6f}")
            print(f"Input tokens: {int(words_in * 1.33)}")
            print(f"Output tokens: {int(words_out * 1.33)}")
        
        elif choice == "2":
            # Monthly estimate
            print("\n--- Monthly Cost Estimate ---")
            model = input("Model (opus/sonnet/haiku): ").strip().lower()
            model_key = {
                "opus": "claude-opus-4-7",
                "sonnet": "claude-sonnet-4-6",
                "haiku": "claude-haiku-4-5"
            }.get(model)
            
            if not model_key:
                print("Invalid model!")
                continue
            
            calls_per_day = int(input("API calls per day: "))
            avg_input_tokens = int(input("Average input tokens per call: "))
            avg_output_tokens = int(input("Average output tokens per call: "))
            
            estimate = tracker.estimate_monthly(
                model_key,
                calls_per_day,
                avg_input_tokens,
                avg_output_tokens
            )
            
            print(f"\n--- Results ---")
            print(f"Cost per call: ${estimate['cost_per_call']:.6f}")
            print(f"Daily cost: ${estimate['daily_cost']:.2f}")
            print(f"Monthly cost: ${estimate['monthly_cost']:.2f}")
        
        elif choice == "3":
            # Make actual API call
            print("\n--- Make API Call ---")
            prompt = input("Enter prompt: ").strip()
            
            model = input("Model (opus/sonnet/haiku): ").strip().lower()
            model_key = {
                "opus": "claude-opus-4-7",
                "sonnet": "claude-sonnet-4-6",
                "haiku": "claude-haiku-4-5"
            }.get(model)
            
            if not model_key:
                print("Invalid model!")
                continue
            
            print("\nCalling API...")
            response = client.messages.create(
                model=model_key,
                max_tokens=300,
                messages=[{"role": "user", "content": prompt}]
            )
            
            cost = tracker.track_call(
                model_key,
                response.usage.input_tokens,
                response.usage.output_tokens,
                prompt[:50]
            )
            
            print(f"\nResponse: {response.content[0].text[:200]}...")
            print(f"\nCost: ${cost:.6f}")
            print(f"Tokens: {response.usage.input_tokens} in, {response.usage.output_tokens} out")
        
        elif choice == "4":
            # View report
            tracker.print_report()
        
        elif choice == "5":
            # Practice problems
            print("\n--- PRACTICE PROBLEM ---")
            import random
            
            models = ["Opus", "Sonnet", "Haiku"]
            model = random.choice(models)
            calls = random.randint(100, 10000)
            input_tokens = random.randint(50, 500)
            output_tokens = random.randint(50, 500)
            
            print(f"Calculate daily cost:")
            print(f"  Model: {model}")
            print(f"  Calls per day: {calls}")
            print(f"  Avg input tokens: {input_tokens}")
            print(f"  Avg output tokens: {output_tokens}")
            
            user_answer = input("\nYour answer (daily cost in $): $")
            
            model_key = {
                "Opus": "claude-opus-4-7",
                "Sonnet": "claude-sonnet-4-6",
                "Haiku": "claude-haiku-4-5"
            }[model]
            
            correct = tracker.calculate_cost(model_key, input_tokens, output_tokens) * calls
            
            try:
                user_val = float(user_answer)
                if abs(user_val - correct) < 0.01:
                    print(f"✅ CORRECT! ${correct:.2f}")
                else:
                    print(f"❌ Wrong. Correct answer: ${correct:.2f}")
                    print(f"   Your answer: ${user_val:.2f}")
            except:
                print(f"Invalid number. Correct answer: ${correct:.2f}")
        
        elif choice == "6":
            print("\nFinal report:")
            tracker.print_report()
            print("\nGoodbye!")
            break

if __name__ == "__main__":
    interactive_calculator()
```

**Run it**:
```bash
python 05_cost_calculator.py
```

**✅ Tasks to complete**:
1. Estimate cost for: 500 words in, 200 words out, Sonnet
2. Calculate monthly cost: 1000 calls/day, 100 tokens in/out, Haiku
3. Make 3 real API calls (one each model)
4. Complete 10 practice problems
5. View final cost report

**Save your cost report** - you'll need it for review!

---

## ☕ BREAK (2:30-2:45 PM)

---

## 🛡️ Session 5: Error Handling & Rate Limits (2:45-4:00 PM)

### Exercise 6: Error Handling Practice (75 minutes)

**File**: `06_error_handling.py`

```python
#!/usr/bin/env python3
"""
Exercise 6: Error Handling and Rate Limits
Goal: Handle errors gracefully in production
"""

import anthropic
from anthropic import APIError, RateLimitError, APIConnectionError
import os
import time
import random
from dotenv import load_dotenv

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

def call_with_retry(model, messages, max_retries=3):
    """
    Make API call with exponential backoff retry logic
    """
    for attempt in range(max_retries):
        try:
            print(f"Attempt {attempt + 1}/{max_retries}...")
            
            response = client.messages.create(
                model=model,
                max_tokens=100,
                messages=messages
            )
            
            print("✅ Success!")
            return response
            
        except RateLimitError as e:
            print(f"⚠️ Rate limit hit: {e}")
            
            if attempt < max_retries - 1:
                # Exponential backoff with jitter
                wait_time = (2 ** attempt) + random.uniform(0, 1)
                print(f"Waiting {wait_time:.1f} seconds before retry...")
                time.sleep(wait_time)
            else:
                print("❌ Max retries exceeded")
                raise
        
        except APIConnectionError as e:
            print(f"⚠️ Connection error: {e}")
            
            if attempt < max_retries - 1:
                wait_time = 2
                print(f"Waiting {wait_time} seconds before retry...")
                time.sleep(wait_time)
            else:
                print("❌ Max retries exceeded")
                raise
        
        except APIError as e:
            print(f"❌ API error: {e}")
            # Don't retry on other API errors
            raise

def test_error_handling():
    """Test error handling"""
    
    print("="*70)
    print("ERROR HANDLING TEST")
    print("="*70)
    
    # Normal call (should succeed)
    print("\n--- Test 1: Normal Call ---")
    response = call_with_retry(
        "claude-haiku-4-5",
        [{"role": "user", "content": "Say hello!"}]
    )
    print(f"Response: {response.content[0].text}")
    
    # Simulate rate limiting (make many rapid calls)
    print("\n--- Test 2: Rate Limit Handling ---")
    print("Making 60 rapid calls to test rate limiting...")
    print("(This might take a while and cost ~$0.02)")
    
    proceed = input("Proceed? (y/n): ")
    if proceed.lower() == 'y':
        success_count = 0
        retry_count = 0
        
        for i in range(60):
            try:
                response = client.messages.create(
                    model="claude-haiku-4-5",
                    max_tokens=50,
                    messages=[{"role": "user", "content": f"Count: {i}"}]
                )
                success_count += 1
                
            except RateLimitError:
                print(f"\n⚠️ Rate limit at call {i+1}")
                retry_count += 1
                time.sleep(2)  # Wait before continuing
        
        print(f"\n--- Results ---")
        print(f"Successful calls: {success_count}/60")
        print(f"Rate limit hits: {retry_count}")
    
    print("\n✅ Error handling tests complete!")

def rate_limiter_demo():
    """Demonstrate proper rate limiting"""
    
    print("\n" + "="*70)
    print("RATE LIMITER DEMONSTRATION")
    print("="*70)
    
    print("\nProcessing 10 items with rate limiting (50 req/min)...")
    print("Target: 1 request every 1.2 seconds")
    
    items = [f"Item {i+1}" for i in range(10)]
    results = []
    
    for i, item in enumerate(items):
        start = time.time()
        
        response = client.messages.create(
            model="claude-haiku-4-5",
            max_tokens=50,
            messages=[{"role": "user", "content": f"Process: {item}"}]
        )
        
        elapsed = time.time() - start
        results.append(response.content[0].text)
        
        print(f"[{i+1}/10] Processed {item} in {elapsed:.2f}s")
        
        # Rate limit: 1 request every 1.2 seconds (50/min)
        if i < len(items) - 1:  # Don't wait after last item
            time.sleep(1.2)
    
    print("\n✅ All items processed successfully!")
    print(f"Total time: ~{len(items) * 1.2:.0f} seconds")

if __name__ == "__main__":
    print("Choose a test:")
    print("1. Error handling test")
    print("2. Rate limiter demo")
    print("3. Both")
    
    choice = input("\nChoice (1-3): ").strip()
    
    if choice in ["1", "3"]:
        test_error_handling()
    
    if choice in ["2", "3"]:
        rate_limiter_demo()
```

**Run it**:
```bash
python 06_error_handling.py
```

**✅ Complete both tests**:
1. Error handling test (see retry logic in action)
2. Rate limiter demo (see proper spacing)

---

## 📝 Session 6: Practice Quiz + Review (4:00-5:00 PM)

### Final Practice Quiz (30 minutes)

**Answer these from memory (no looking!)**:

**Section A: Pricing (10 questions)**

1. Opus input cost per 1M tokens? __
2. Opus output cost per 1M tokens? __
3. Sonnet input cost per 1M tokens? __
4. Sonnet output cost per 1M tokens? __
5. Haiku input cost per 1M tokens? __
6. Haiku output cost per 1M tokens? __
7. How many times more expensive is Opus than Haiku (input)? __
8. How many times more expensive is Sonnet than Haiku (input)? __
9. Calculate: 1000 calls/day, 200 tokens in, 100 out, Haiku. Daily cost? __
10. Calculate: 500 words input with Sonnet. Cost? __

**Section B: Technical (10 questions)**

11. Context window for all Claude 4.x models? __
12. Convert 750 words to tokens: __
13. Convert 2000 tokens to words: __
14. System prompt syntax in Claude API: __
15. What roles are allowed in messages array? __
16. Rate limit error HTTP code: __
17. Retry strategy name: __
18. Does streaming cost more than non-streaming? __
19. Temperature range: __
20. Default temperature: __

---

### Answer Key

**Section A**:
1. $15
2. $75
3. $3
4. $15
5. $0.25
6. $1.25
7. 60x
8. 12x
9. $0.30 (Calculation: 1000 × 200 = 200K in × $0.25/1M = $0.05, 1000 × 100 = 100K out × $1.25/1M = $0.125, total $0.175 ≈ $0.20-0.30 with overhead)
10. $0.001 (Calculation: 500 × 1.33 = 665 tokens × $3/1M = $0.001995)

**Section B**:
11. 200,000 tokens
12. 1000 tokens (750 × 1.33)
13. 1500 words (2000 × 0.75)
14. system="..."
15. "user" and "assistant"
16. 429
17. Exponential backoff (with jitter)
18. No (same cost)
19. 0.0 to 1.0
20. 0.5

**Scoring**:
- 18-20: Excellent! Ready for Day 2
- 15-17: Good! Review weak areas tonight
- 12-14: Needs work. Spend 1 more hour on flashcards
- <12: Repeat Day 1 tomorrow

---

## 📊 End of Day 1 Assessment

### Self-Evaluation Checklist

Can you do these WITHOUT looking?

- [ ] Recite all 6 pricing numbers (Opus/Sonnet/Haiku, in/out)
- [ ] Calculate cost for 500 words, Sonnet, in < 30 seconds
- [ ] Write correct system prompt syntax from memory
- [ ] List the two allowed message roles
- [ ] Explain exponential backoff in your own words
- [ ] Calculate tokens for any word count
- [ ] Write a complete API call from scratch
- [ ] Explain when to use each model
- [ ] Calculate monthly cost for any scenario
- [ ] Handle rate limit errors in code

**If you checked 8+, you CRUSHED Day 1!** 🎉

---

## 🏠 Homework (30 minutes tonight)

### 1. Flashcard Review (15 min)
- Go through all flashcards 3x
- Must answer each in < 3 seconds

### 2. Mental Math Practice (15 min)
Practice calculating these MENTALLY:
- 100 words, Haiku: $__
- 500 words, Sonnet: $__
- 1000 words, Opus: $__
- 250 words input + 100 words output, Sonnet: $__
- 5000 calls/day, 100 in/50 out, Haiku, monthly: $__

---

## 🎯 Day 1 Goals - Did You Achieve Them?

- [ ] Memorized ALL pricing (can recite in sleep)
- [ ] Made successful API calls
- [ ] Compared all 3 models
- [ ] Built cost calculator
- [ ] Implemented error handling
- [ ] Scored 80%+ on practice quiz
- [ ] Closed API fundamentals gap

**If you checked ALL items**: Congratulations! You're ready for Day 2! 🚀

**If you checked 5-6**: Good progress! Review weak areas tonight.

**If you checked <5**: Don't worry! Repeat key exercises tomorrow morning.

---

## 📅 Tomorrow: Day 2 Preview

**Day 2 Focus**: Cost Calculation Mastery
- 50 calculation problems
- Optimization scenarios
- Real-world case studies
- Build GreasyNuts cost analyzer
- **Goal**: Calculate any cost in < 30 seconds

---

**Get good sleep tonight! You've earned it!** 😴

**Day 1 Complete!** ✅
