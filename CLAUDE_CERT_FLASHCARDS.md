# Claude Certification - Digital Flashcard Deck

**Total Cards**: 50
**Study Method**: Spaced repetition (review daily)
**Goal**: Answer each in < 3 seconds

---

## 🔥 CRITICAL - Must Know (Cards 1-20)

### Card 1
**Q**: Opus input cost per 1M tokens?  
**A**: $15.00

---

### Card 2
**Q**: Opus output cost per 1M tokens?  
**A**: $75.00

---

### Card 3
**Q**: Sonnet input cost per 1M tokens?  
**A**: $3.00

---

### Card 4
**Q**: Sonnet output cost per 1M tokens?  
**A**: $15.00

---

### Card 5
**Q**: Haiku input cost per 1M tokens?  
**A**: $0.25

---

### Card 6
**Q**: Haiku output cost per 1M tokens?  
**A**: $1.25

---

### Card 7
**Q**: Context window for ALL Claude 4.x models?  
**A**: 200,000 tokens

---

### Card 8
**Q**: 1 word = ? tokens (English)?  
**A**: 1.33 tokens

---

### Card 9
**Q**: 1 token = ? words (English)?  
**A**: 0.75 words

---

### Card 10
**Q**: 100 words = ? tokens?  
**A**: 133 tokens

---

### Card 11
**Q**: 500 words = ? tokens?  
**A**: 665 tokens

---

### Card 12
**Q**: 1000 words = ? tokens?  
**A**: 1330 tokens

---

### Card 13
**Q**: How to set system prompt in Claude API?  
**A**: system="..." (separate parameter)

---

### Card 14
**Q**: What roles allowed in Claude messages array?  
**A**: "user" and "assistant" ONLY (no "system")

---

### Card 15
**Q**: Rate limit error HTTP code?  
**A**: 429

---

### Card 16
**Q**: Best retry strategy for rate limits?  
**A**: Exponential backoff with jitter

---

### Card 17
**Q**: Does streaming cost more than non-streaming?  
**A**: NO - same cost (same tokens)

---

### Card 18
**Q**: Temperature range?  
**A**: 0.0 to 1.0

---

### Card 19
**Q**: Default temperature?  
**A**: 0.5

---

### Card 20
**Q**: Temperature = 0.0 means what?  
**A**: Deterministic, focused, consistent output

---

## 💪 Important - Know Well (Cards 21-35)

### Card 21
**Q**: Opus is how many times more expensive than Haiku (input)?  
**A**: 60x ($15 / $0.25)

---

### Card 22
**Q**: Sonnet is how many times more expensive than Haiku (input)?  
**A**: 12x ($3 / $0.25)

---

### Card 23
**Q**: Opus is how many times more expensive than Sonnet (input)?  
**A**: 5x ($15 / $3)

---

### Card 24
**Q**: Which model is fastest?  
**A**: Haiku (~80-100 tokens/sec)

---

### Card 25
**Q**: Which model is slowest?  
**A**: Opus (~20-30 tokens/sec)

---

### Card 26
**Q**: Sonnet outputs at approximately how many tokens/second?  
**A**: ~40-60 tokens/second

---

### Card 27
**Q**: What's the formula to convert words to tokens?  
**A**: words × 1.33

---

### Card 28
**Q**: What's the formula to convert tokens to words?  
**A**: tokens × 0.75 (or tokens / 1.33)

---

### Card 29
**Q**: Temperature = 1.0 is best for what?  
**A**: Creative writing, brainstorming, poetry

---

### Card 30
**Q**: Temperature = 0.0 is best for what?  
**A**: Data extraction, structured output, factual Q&A

---

### Card 31
**Q**: What's top_p?  
**A**: Nucleus sampling parameter (controls diversity)

---

### Card 32
**Q**: What's max_tokens?  
**A**: Maximum output length limit

---

### Card 33
**Q**: Basic message structure in Claude API?  
**A**: {"role": "user", "content": "..."}

---

### Card 34
**Q**: How do you do multi-turn conversations?  
**A**: Array of messages alternating user/assistant

---

### Card 35
**Q**: What is exponential backoff?  
**A**: Retry with increasing wait times (1s, 2s, 4s, 8s...)

---

## 📊 Calculation Cards (Cards 36-50)

### Card 36
**Q**: Calculate: 250 words input, Haiku. Cost?  
**A**: ~$0.000083 (250 × 1.33 = 333 tokens, 333 / 1M × $0.25)

---

### Card 37
**Q**: Calculate: 500 words input, Sonnet. Cost?  
**A**: ~$0.002 (665 tokens × $3/1M)

---

### Card 38
**Q**: Calculate: 1000 words input, Opus. Cost?  
**A**: ~$0.02 (1330 tokens × $15/1M)

---

### Card 39
**Q**: Calculate: 100 tokens input, 50 tokens output, Haiku. Cost?  
**A**: $0.0000875 (100×0.25 + 50×1.25 = 0.025 + 0.0625 = 0.0875 per million)

---

### Card 40
**Q**: Calculate: 1000 calls/day, 100 in/50 out, Haiku. Daily cost?  
**A**: ~$0.09 (see card 39 × 1000)

---

### Card 41
**Q**: If I switch 80% of calls from Opus to Sonnet, what's the savings multiplier?  
**A**: Save ~64% (Sonnet is 5x cheaper, so 80% × 80% savings)

---

### Card 42
**Q**: 200K token document will fit in context?  
**A**: Yes (exactly at limit, but leaves no room for conversation)

---

### Card 43
**Q**: 300K token conversation, need to fit in 200K. Strategy?  
**A**: Summarize old 150K → 50K, keep recent 150K

---

### Card 44
**Q**: 200-page PDF ≈ how many tokens?  
**A**: ~133K tokens (200 pages × 500 words × 1.33)

---

### Card 45
**Q**: 500-token response at 50 tokens/sec = how long?  
**A**: 10 seconds

---

### Card 46
**Q**: Most impactful cost optimization strategy?  
**A**: Model routing (Haiku for simple, Sonnet/Opus for complex)

---

### Card 47
**Q**: Prompt caching can save how much?  
**A**: ~90% on cached portions (cached tokens cost ~10%)

---

### Card 48
**Q**: Response caching reduces calls by 30%. $1000/month → ?  
**A**: $700/month (save $300)

---

### Card 49
**Q**: Which costs more: reducing temperature or reducing max_tokens?  
**A**: Reducing max_tokens (temperature doesn't affect cost)

---

### Card 50
**Q**: RAG vs long context for 100K tokens queried 100 times?  
**A**: RAG is WAY cheaper (retrieve ~20K each time vs full 100K)

---

## 🎯 Study Method

### Day 1-3: Learn Mode
- Review all 50 cards
- Write answers on paper
- Check immediately
- Mark cards you got wrong

### Day 4-7: Drill Mode
- Only review cards you got wrong
- Must answer in < 3 seconds
- Move to "mastered" pile when correct 3x in row

### Day 8-14: Maintenance Mode
- Review all cards daily
- Should get 48+/50 correct
- Review wrong cards immediately

### Week 2+: Spaced Repetition
- Review 10 random cards daily
- Full deck review every 3 days
- Must stay at 98%+ accuracy

---

## 🏆 Mastery Levels

**Beginner** (0-25 cards mastered):  
- Keep studying daily
- Focus on cards 1-20 first

**Intermediate** (26-40 cards mastered):  
- Good progress!
- Focus on calculation cards

**Advanced** (41-49 cards mastered):  
- Almost there!
- Drill remaining cards

**EXPERT** (50/50 cards mastered):  
- You're ready for the exam!
- Review weekly to maintain

---

## 📱 Digital Study Tips

1. **Print these cards** - Physical review works better
2. **Use Anki app** - Import these as digital flashcards
3. **Quiz yourself randomly** - Don't memorize order
4. **Teach someone else** - Best way to remember
5. **Apply in practice** - Use in real API calls

---

## ✅ Daily Checklist

- [ ] Reviewed all 50 cards
- [ ] Got 45+ correct
- [ ] < 3 seconds per card
- [ ] Marked cards to review
- [ ] Applied in practice today

---

**Master these 50 cards = Master the exam!** 🎓
