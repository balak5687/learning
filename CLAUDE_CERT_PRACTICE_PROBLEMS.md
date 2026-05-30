# Claude Certification - 50 Practice Problems

**Goal**: Complete all 50 problems
**Time Limit**: 30 seconds per problem
**Passing**: 40+/50 correct (80%)

---

## Section 1: Pricing Calculations (15 problems)

### Problem 1
**Question**: Calculate the cost for 250 words input using Sonnet.  
**Your Answer**: $____________  
**Solution**: 250 × 1.33 = 333 tokens, 333/1M × $3 = $0.001  
**Correct?**: ☐

---

### Problem 2
**Question**: Calculate the cost for 500 words input + 200 words output using Haiku.  
**Your Answer**: $____________  
**Solution**: In: 665 × $0.25/1M = $0.00016625, Out: 266 × $1.25/1M = $0.0003325, Total = $0.000499  
**Correct?**: ☐

---

### Problem 3
**Question**: 1000 API calls/day, 150 tokens in, 75 tokens out, using Sonnet. What's the daily cost?  
**Your Answer**: $____________  
**Solution**: (150×$3 + 75×$15)/1M × 1000 = ($0.00045 + $0.001125) × 1000 = $1.575/day  
**Correct?**: ☐

---

### Problem 4
**Question**: If you switch from Opus to Haiku for 90% of your calls, and original cost was $2000/month, what's your new cost?  
**Your Answer**: $____________  
**Solution**: Haiku is 60x cheaper. 90% of $2000 = $1800 → $1800/60 = $30, plus 10% Opus = $200, Total = $230  
**Correct?**: ☐

---

### Problem 5
**Question**: You process 5000 customer reviews/day. Each is 80 words input, 40 words output. Using Haiku, what's monthly cost (30 days)?  
**Your Answer**: $____________  
**Solution**: In: 80×1.33=106, Out: 40×1.33=53, Cost/review: (106×0.25+53×1.25)/1M=$0.0000928, Daily: 5000×0.0000928=$0.464, Monthly: $0.464×30=$13.92  
**Correct?**: ☐

---

### Problem 6
**Question**: Which is more expensive: 10,000 calls with Sonnet or 50,000 calls with Haiku? (Assume 100 tokens in/out each)  
**Your Answer**: ____________  
**Solution**: Sonnet: 10K×200×($3+$15)/1M=$360, Haiku: 50K×200×($0.25+$1.25)/1M=$150, Sonnet more expensive  
**Correct?**: ☐

---

### Problem 7
**Question**: Calculate cost for a 150,000 word document analyzed with Opus.  
**Your Answer**: $____________  
**Solution**: 150K×1.33=199,500 tokens, 199.5K×$15/1M=$2.99  
**Correct?**: ☐

---

### Problem 8
**Question**: You have a $500/month budget. Using Sonnet with average 200 tokens in, 100 out per call, how many calls can you make monthly?  
**Your Answer**: ____________ calls  
**Solution**: Cost/call: (200×$3+100×$15)/1M=$0.0021, Calls: $500/$0.0021=238,095 calls  
**Correct?**: ☐

---

### Problem 9
**Question**: Response caching reduces your API calls by 40%. Original bill: $1,500/month. New cost?  
**Your Answer**: $____________  
**Solution**: $1,500 × 0.60 = $900  
**Correct?**: ☐

---

### Problem 10
**Question**: You're using Opus but want to cut costs by 80%. Which model should you switch to, and will you hit exactly 80%?  
**Your Answer**: ____________  
**Solution**: Haiku (60x cheaper = 98.3% savings) or Sonnet (5x cheaper = 80% savings). Sonnet = exactly 80%!  
**Correct?**: ☐

---

### Problem 11
**Question**: 100 tokens input costs $0.0003 with Model X. Which model is it?  
**Your Answer**: ____________  
**Solution**: $0.0003 / 100 × 1M = $3, This is Sonnet!  
**Correct?**: ☐

---

### Problem 12
**Question**: Your GreasyNuts ERP makes: 200 work orders (250 in/150 out), 1000 inventory queries (100 in/50 out). Using Haiku for queries, Sonnet for work orders. Daily cost?  
**Your Answer**: $____________  
**Solution**: WO: 200×(250×$3+150×$15)/1M=$0.60, Inv: 1000×(100×$0.25+50×$1.25)/1M=$0.0875, Total=$0.69  
**Correct?**: ☐

---

### Problem 13
**Question**: What's cheaper for analyzing 1000 documents (500 words each): One model call per document with Haiku, or batch 10 at a time with Sonnet?  
**Your Answer**: ____________  
**Solution**: Haiku: 1000×665×$0.25/1M=$0.166, Sonnet: 100×6650×$3/1M=$1.995, Haiku WAY cheaper  
**Correct?**: ☐

---

### Problem 14
**Question**: Prompt caching makes 70% of your tokens cached at 10% cost. Original: 100K tokens × $3 (Sonnet). New cost?  
**Your Answer**: $____________  
**Solution**: Cached: 70K×$0.30/1M=$0.021, Regular: 30K×$3/1M=$0.09, Total=$0.111 (vs $0.30 original)  
**Correct?**: ☐

---

### Problem 15
**Question**: You're making 50,000 calls/day at $0.001 each. You optimize and reduce to $0.0003 per call. Monthly savings (30 days)?  
**Your Answer**: $____________  
**Solution**: Original: 50K×$0.001×30=$1500, New: 50K×$0.0003×30=$450, Savings=$1050  
**Correct?**: ☐

---

## Section 2: Token Calculations (10 problems)

### Problem 16
**Question**: How many tokens in 750 words?  
**Your Answer**: ____________  
**Solution**: 750 × 1.33 = 1000 tokens (approximately)  
**Correct?**: ☐

---

### Problem 17
**Question**: How many words in 2660 tokens?  
**Your Answer**: ____________  
**Solution**: 2660 × 0.75 = 2000 words (or 2660 / 1.33)  
**Correct?**: ☐

---

### Problem 18
**Question**: A 50-page document has ~250 words/page. Total tokens?  
**Your Answer**: ____________  
**Solution**: 50 × 250 = 12,500 words, 12,500 × 1.33 = 16,625 tokens  
**Correct?**: ☐

---

### Problem 19
**Question**: You have 200,000 token context. Current usage: 500 (system) + 120,000 (history) + 1,000 (user message). Can you add a 90,000 token document?  
**Your Answer**: ____________  
**Solution**: Current: 121,500, Adding 90K = 211,500 > 200K. NO!  
**Correct?**: ☐

---

### Problem 20
**Question**: Your conversation is 250,000 tokens. You need to fit in 200K. You summarize old 100K to 20K. Will it fit?  
**Your Answer**: ____________  
**Solution**: New total: 250K - 100K + 20K = 170K < 200K. YES!  
**Correct?**: ☐

---

### Problem 21
**Question**: 3,000 tokens of text takes how long to generate at 50 tokens/second?  
**Your Answer**: ____________ seconds  
**Solution**: 3000 / 50 = 60 seconds  
**Correct?**: ☐

---

### Problem 22
**Question**: You want a response in < 5 seconds using Sonnet (40 tokens/sec). Max tokens to set?  
**Your Answer**: ____________  
**Solution**: 5 sec × 40 tok/sec = 200 max_tokens  
**Correct?**: ☐

---

### Problem 23
**Question**: How many 200-page PDFs fit in one context window? (Assume 500 words/page)  
**Your Answer**: ____________  
**Solution**: 200 pages × 500 words × 1.33 = 133K tokens per PDF, 200K / 133K = 1.5, so 1 PDF comfortably  
**Correct?**: ☐

---

### Problem 24
**Question**: Convert 15,000 characters to approximate tokens.  
**Your Answer**: ____________  
**Solution**: 15,000 / 4 = 3,750 tokens  
**Correct?**: ☐

---

### Problem 25
**Question**: You're processing 100K words through an API. Will it fit in one call?  
**Your Answer**: ____________  
**Solution**: 100K × 1.33 = 133K tokens < 200K limit. YES (but tight!)  
**Correct?**: ☐

---

## Section 3: API Technical (10 problems)

### Problem 26
**Question**: What's the correct way to set a system prompt? A) messages=[{"role":"system",...}] B) system="..."  
**Your Answer**: ____________  
**Solution**: B) system="..." (separate parameter)  
**Correct?**: ☐

---

### Problem 27
**Question**: Rate limit is 50 req/min. You need to process 200 items. Minimum time required?  
**Your Answer**: ____________ minutes  
**Solution**: 200 / 50 = 4 minutes  
**Correct?**: ☐

---

### Problem 28
**Question**: You get HTTP 429 error. What does it mean and what should you do?  
**Your Answer**: ____________  
**Solution**: Rate limit exceeded. Use exponential backoff retry.  
**Correct?**: ☐

---

### Problem 29
**Question**: Does streaming cost more than non-streaming?  
**Your Answer**: ____________  
**Solution**: NO - same cost (same tokens generated)  
**Correct?**: ☐

---

### Problem 30
**Question**: What roles are allowed in Claude's messages array?  
**Your Answer**: ____________  
**Solution**: "user" and "assistant" only (NO "system")  
**Correct?**: ☐

---

### Problem 31
**Question**: What temperature should you use for extracting structured JSON data?  
**Your Answer**: ____________  
**Solution**: 0.0 or close to 0 (deterministic)  
**Correct?**: ☐

---

### Problem 32
**Question**: What temperature for creative writing?  
**Your Answer**: ____________  
**Solution**: 0.8 - 1.0 (high randomness)  
**Correct?**: ☐

---

### Problem 33
**Question**: First retry after rate limit should wait how long in exponential backoff?  
**Your Answer**: ____________ seconds  
**Solution**: 2^0 = 1 second (+ jitter)  
**Correct?**: ☐

---

### Problem 34
**Question**: Third retry should wait how long?  
**Your Answer**: ____________ seconds  
**Solution**: 2^2 = 4 seconds (+ jitter)  
**Correct?**: ☐

---

### Problem 35
**Question**: You have context window limit issues. Best strategy: A) Delete old B) Summarize old C) Start new conversation D) Increase limit  
**Your Answer**: ____________  
**Solution**: B) Summarize old messages (preserves context)  
**Correct?**: ☐

---

## Section 4: Model Selection (10 problems)

### Problem 36
**Question**: High-volume customer service chatbot needing fast, cheap responses. Which model?  
**Your Answer**: ____________  
**Solution**: Haiku (fast + cheap)  
**Correct?**: ☐

---

### Problem 37
**Question**: Complex legal document analysis requiring highest accuracy. Which model?  
**Your Answer**: ____________  
**Solution**: Opus (highest quality)  
**Correct?**: ☐

---

### Problem 38
**Question**: General-purpose business chatbot, balanced needs. Which model?  
**Your Answer**: ____________  
**Solution**: Sonnet (balanced quality/cost/speed)  
**Correct?**: ☐

---

### Problem 39
**Question**: Code review agent analyzing 100 files/day. Which strategy is best?  
**Your Answer**: ____________  
**Solution**: Pipeline: Haiku for syntax → Sonnet for complex issues  
**Correct?**: ☐

---

### Problem 40
**Question**: Which model generates output fastest?  
**Your Answer**: ____________  
**Solution**: Haiku (~80-100 tokens/sec)  
**Correct?**: ☐

---

### Problem 41
**Question**: You need responses in < 2 seconds. Max output is 150 tokens. Can you use Opus?  
**Your Answer**: ____________  
**Solution**: NO - Opus at ~25 tok/sec = 6 seconds for 150 tokens  
**Correct?**: ☐

---

### Problem 42
**Question**: Sentiment analysis of 50K customer reviews/day. Budget: $50/day. Which model?  
**Your Answer**: ____________  
**Solution**: Haiku (only model that fits budget for this volume)  
**Correct?**: ☐

---

### Problem 43
**Question**: Real-time voice agent needing sub-1-second responses. Which model?  
**Your Answer**: ____________  
**Solution**: Haiku (fastest, can generate ~100 tokens in 1-1.5s)  
**Correct?**: ☐

---

### Problem 44
**Question**: Model routing: 70% simple queries, 30% complex. Original 100% Opus = $1000/month. Use Haiku for simple, Opus for complex. New cost?  
**Your Answer**: $____________  
**Solution**: 70% → $700/60 = $11.67, 30% stays = $300, Total = $311.67  
**Correct?**: ☐

---

### Problem 45
**Question**: You're getting 90% accuracy with Haiku but need 95%+. Next step?  
**Your Answer**: ____________  
**Solution**: Upgrade to Sonnet (better quality, still cost-effective)  
**Correct?**: ☐

---

## Section 5: Real-World Scenarios (5 problems)

### Problem 46
**Scenario**: Your production chatbot costs $3000/month (all Sonnet). You implement response caching (30% hit rate) and model routing (60% Haiku, 40% Sonnet). New monthly cost?

**Your Answer**: $____________

**Solution**: 
- After caching: $3000 × 0.70 = $2100
- Haiku portion: $2100 × 0.60 / 12 = $105
- Sonnet portion: $2100 × 0.40 = $840
- Total: $945
- Savings: $3000 - $945 = $2055 (68.5% reduction!)

**Correct?**: ☐

---

### Problem 47
**Scenario**: Your API rate limit is 50 req/min. You need to process 1000 items urgently. You have 2 options:
- A) Process sequentially (20 minutes)
- B) Parallel with rate limiter (1 req every 1.2s = 20 minutes)

Which is better and why?

**Your Answer**: ____________

**Solution**: Both take same time, but B is better - smoother API load, better for API health, scales better

**Correct?**: ☐

---

### Problem 48
**Scenario**: GreasyNuts voice agent streams audio in 100ms chunks. Each chunk triggers Claude API call (50 tokens in, 30 out). User speaks for 30 seconds. Using Sonnet, what's the cost per conversation?

**Your Answer**: $____________

**Solution**: 
- 30 sec / 0.1 sec = 300 chunks
- Per chunk: (50×$3 + 30×$15)/1M = $0.0006
- Total: 300 × $0.0006 = $0.18

**Correct?**: ☐

---

### Problem 49
**Scenario**: You're building a document Q&A system. Users will query a 100K word manual ~1000 times/month. Compare costs:
- Option A: Include full manual in each call (Sonnet)
- Option B: RAG - retrieve 10K words relevant context per query (Sonnet)

**Your Answer**: A: $_______ vs B: $_______

**Solution**:
- A: 1000 × (100K×1.33×$3/1M) = 1000 × $0.399 = $399
- B: 1000 × (10K×1.33×$3/1M) = 1000 × $0.0399 = $39.90
- B is 10x cheaper!

**Correct?**: ☐

---

### Problem 50
**Scenario**: You switch from single-model (Sonnet, $1000/month) to intelligent routing:
- 50% → Haiku (simple queries)
- 40% → Sonnet (medium)
- 10% → Opus (complex)

What's your new monthly cost?

**Your Answer**: $____________

**Solution**:
- Haiku: $500 / 12 = $41.67
- Sonnet: $400 = $400
- Opus: $100 × 5 = $500
- Total: $941.67
- Wait, that's MORE? Yes! Opus is expensive. Better strategy: 60% Haiku, 40% Sonnet = $450

**Correct?**: ☐

---

## 📊 Scoring Guide

Count your correct answers:

**45-50 correct (90-100%)**: 🏆 EXCELLENT! Ready for exam!

**40-44 correct (80-88%)**: ✅ GOOD! Review mistakes, you're almost there!

**35-39 correct (70-78%)**: ⚠️ OKAY - Need more practice on weak areas

**30-34 correct (60-68%)**: ⚠️ NEEDS WORK - Review fundamentals again

**< 30 correct (< 60%)**: ❌ RETRY - Go back to Day 1 materials

---

## 🎯 Analysis by Section

**Section 1 (Pricing)**: ___/15
**Section 2 (Tokens)**: ___/10
**Section 3 (API)**: ___/10
**Section 4 (Models)**: ___/10
**Section 5 (Scenarios)**: ___/5

**Weakest section**: ____________
**Action plan**: ____________

---

## ✅ Completion Checklist

- [ ] Completed all 50 problems
- [ ] Scored 40+ correct (80%)
- [ ] Reviewed all wrong answers
- [ ] Understood why I got each wrong
- [ ] Retried wrong problems and got them right
- [ ] Ready to move to Day 2!

---

**Complete these problems after finishing Day 1!** 🚀

**Target time**: 25 minutes (30 sec/problem)  
**Your actual time**: _______ minutes
