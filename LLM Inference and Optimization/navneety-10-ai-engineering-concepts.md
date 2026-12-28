# 10 Concepts Every AI Engineer Should Learn — Navneet (@navneety_dev)

> **Source:** [Navneet (@navneety_dev)](https://x.com/navneety_dev)
> **Original Post:** https://x.com/navneety_dev/status/2136808745644827078
> **Posted:** 6:27 PM · Dec 26, 2026
> **Post Text:** *"As an AI Engineer, please learn these 10 concepts:"*

---

## 01 / 10 — Tokenization
- **Subtitle:** How does a sentence turn into numbers?
- **Body:** A tokenizer breaks text into pieces and looks up an ID for each one. A piece can be a word, part of one or even a space.
- **The space matters:** A tokenizer might store `" cat"` as one piece. Take away that leading space and you can get a different ID.
- **Try it:** Paste `"cat"`, `" cat"` and `"Cat"` into the OpenAI tokenizer. Compare the IDs as well as the counts.
- **Reference:** OpenAI / Tokenizer

## 02 / 10 — Embeddings
- **Subtitle:** How does search find words you never typed?
- **Body:** An embedding model turns text into a list of numbers. Search can compare those lists to find passages with similar meanings.
- **Example:** `"I paid twice"` and `"duplicate charge"` share no words. A good search model can still put them close together.
- **Try it:** Search for `"my card was billed twice"`. Then try an order number. Which query needs an exact match?
- **Reference:** OpenAI / Embeddings guide

## 03 / 10 — Attention
- **Subtitle:** What does "it" refer to?
- **Body:** Attention lets each token combine information from other tokens. In a causal model it can look back, but never ahead.
- **Example:** `"The cup fell. It broke."` A head might give `"cup"` a high weight at `"It"`. Other heads can pick up different links.
- **Try it:** Replace `"cup"` with `"phone"`. Which words would help you predict what comes after `"It"`?
- **Reference:** Vaswani et al. / *Attention Is All You Need*

## 04 / 10 — KV Caching
- **Subtitle:** Why keep old calculations around?
- **Body:** As a model writes, it can save the keys and values it computed for earlier tokens. The next step can read them again.
- **Example:** After `"I love hot"`, the model predicts `"tea"`. On the next step it adds entries for `"tea"` and reuses the earlier ones.
- **Try it:** Run a short and a long prompt on the same model. Compare the cache space in use after each.
- **Reference:** Hugging Face / How caching works

## 05 / 10 — Continuous Batching
- **Subtitle:** Why wait for the longest reply?
- **Body:** A server can work on several requests together. As one finishes, another can join the next round of generation.
- **Example:** A haiku ends after two rounds while an essay keeps going. A new request takes its place immediately.
- **Try it:** Send a long request, then two short ones. Log when each starts and ends. Did the last one have to wait?
- **Reference:** Hugging Face / Continuous batching

## 06 / 10 — Speculative Decoding
- **Subtitle:** Can guessing ahead make a model faster?
- **Body:** A small model drafts several tokens. The larger model checks them together and can accept several in one pass.
- **Example:** The draft says `"a cup of ice"`. The check accepts `"a cup of"` and replaces `"ice"` with `"tea"`. Drafting costs time too.
- **Try it:** Compare speed with drafting on and off. Track the fraction of guesses accepted for code and for prose.
- **Reference:** Leviathan et al. / Speculative decoding

## 07 / 10 — Quantization
- **Subtitle:** How do you fit more weights in memory?
- **Body:** Quantization stores numbers using fewer bits. It can shrink a model enough to fit on your GPU, with some loss of precision.
- **Example:** For an 8B model, raw weights take **16 GB** at 16-bit vs **4 GB** at 4-bit. Scales, cache, and working memory cost extra.
- **Try it:** Run the same five tricky prompts at both precisions. Compare the answers, peak memory, and speed.
- **Reference:** Hugging Face / Quantization overview

## 08 / 10 — Model Routing
- **Subtitle:** Which requests need the expensive model?
- **Body:** A router chooses a model for each request. It can use a rule, a learned score, or a fallback after a failed check.
- **Example:** Use a small model for ticket labels and a larger one for complex refunds. Test that split before relying on it.
- **Try it:** Grade 20 answers from each model without seeing the names. Which requests justify paying more?
- **Reference:** Ong et al. / RouteLLM

## 09 / 10 — Inference Optimization
- **Subtitle:** Why does one reply feel so much faster?
- **Body:** Measure the wait for the first token (TTFT) separately from the speed of the rest. They can point to different bottlenecks.
- **Example:** Two replies both finish in 12 seconds — one starts after 1s, the other makes you stare at a spinner for 10s.
- **Try it:** Time the first token and the last. Repeat with a longer input and fixed output length. Which wait grew?
- **Reference:** Anyscale / LLM latency and throughput

## 10 / 10 — GPU Memory Management
- **Subtitle:** The model fits. Why did the chat crash?
- **Body:** The weights are only part of the bill. Requests also need space for cached context and temporary calculations.
- **Example:** On a 24 GB GPU, 16 GB weights + 3 GB working memory leaves only 5 GB for cache. A 6 GB cache causes OOM.
- **Try it:** Try fewer chats at once, then shorter prompts. Which change saves more memory?
- **Reference:** vLLM / Conserving memory
