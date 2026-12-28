# 12 Production AI Engineering Concepts

> **Source:** [Tamina (@tamina_queen_s)](https://x.com/tamina_queen_s)
> **Original Post:** https://x.com/tamina_queen_s/status/2137175706958483887
> **Posted:** 6:46 PM · Dec 27, 2026
> **Post Text:** *"I'm begging you to learn these 12 production AI engineering concepts before shipping another LLM app:"*

---

## FIG. 01 — Prompt Caching & KV Reuse (`LATENCY & COST`)
*Diagram caption:* an unchanged prefix is read from the KV cache; one changed byte forces a full recompute

- **The Idea:** Prompt caching stores the attention key-value states of a shared prompt prefix, so later requests that start with the same prefix skip recomputing it. It cuts time to first token and input cost, but only while the prefix is byte-identical and the entry is still alive.
- **What to Know:**
  1. **Keep the static prefix identical.** Providers match an exact prefix, so a timestamp, request ID or reordered tool list near the start turns a cache hit into a full recompute.
  2. **Put stable content first, dynamic content last.** System instructions, tool schemas and long documents belong in the prefix; the user's changing question belongs in the suffix, after the cache breakpoint.
  3. **Watch the TTL and the write premium.** On Anthropic's API the default lifetime is 5 minutes and refreshes on reuse, so sparse traffic can miss; a 1-hour TTL keeps entries longer but costs more to write.
- **Best Free Resources:** Prompt caching (*Anthropic Docs*); Prompt caching (*OpenAI API Docs*); SGLang: Efficient Execution of Structured Language Model Programs (*Zheng et al.*)
- **Paper:** *Prompt Cache: Modular Attention Reuse for Low-Latency Inference*, Gim et al. (2024)

---

## FIG. 02 — Constrained Decoding (`RELIABILITY`)
*Diagram caption:* the schema compiles to a grammar; at each step illegal tokens are masked before sampling

- **The Idea:** Constrained decoding compiles a JSON schema or grammar into a state machine that knows which tokens are legal at each step. Before sampling, every illegal token is masked out, so the output is structurally valid without a parse-and-retry loop.
- **What to Know:**
  1. **Mask logits before sampling.** Invalid tokens are set to negative infinity, so they get zero probability and the decoder cannot leave the grammar even when the raw model prefers them.
  2. **Valid structure is not correct content.** A schema guarantees keys, types and shape, not that the values are true, so still check business rules and facts after parsing.
  3. **Prefer constraints over retries.** Retry loops add latency and cost and can still fail, while a grammar mask rejects illegal tokens on the first pass.
- **Best Free Resources:** Structured model outputs (*OpenAI API Docs*); Structured outputs (*Claude Platform Docs*); Grammar-Constrained Decoding for Structured NLP Tasks without Finetuning (*Geng et al.*)
- **Paper:** *Efficient Guided Generation for Large Language Models*, Willard and Louf (2023)

---

## FIG. 03 — Hybrid Retrieval & Reranking (`RETRIEVAL`)
*Diagram caption:* BM25 and dense search run in parallel, RRF fuses their ranks, and a cross-encoder reranks the shortlist

- **The Idea:** Hybrid retrieval runs lexical BM25 and dense vector search in parallel, then fuses their ranked lists. A cross-encoder reranker then rescores the shortlist, because fusion gathers candidates while the reranker judges each query and passage together.
- **What to Know:**
  1. **Lexical and dense search fail differently.** BM25 catches exact terms, ids and rare names, while dense vectors catch paraphrases, so running both raises recall before any ranking.
  2. **Fuse ranks, not raw scores.** BM25 and cosine scores sit on different scales, so Reciprocal Rank Fusion combines positions and avoids brittle score normalisation.
  3. **Rerank a shortlist, not the corpus.** A cross-encoder reads the query and each candidate jointly, which is accurate but too slow for the full index, so apply it only to the fused top candidates.
- **Best Free Resources:** Hybrid Search (*Qdrant Docs*); Contextual Retrieval in AI Systems (*Anthropic*); Passage Re-ranking with BERT (*Nogueira and Cho*)
- **Paper:** *Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods*, Cormack, Clarke and Büttcher (2009)

---

## FIG. 04 — Eval Harnesses & LLM Judges (`EVALUATION`)
*Diagram caption:* every change runs on a golden set; code checks and a calibrated judge score it, and the gate decides

- **The Idea:** An eval harness runs every prompt or model change against a fixed golden dataset before release. Deterministic checks cover what code can verify, a calibrated LLM judge scores open-ended quality, and a regression gate blocks changes that drop below the baseline.
- **What to Know:**
  1. **Build the golden set from real failures.** Cases drawn from production traffic and past bugs catch the regressions that synthetic examples miss.
  2. **Use code checks before model judges.** Schema, exact-match and unit tests are cheap and repeatable, so save the judge for qualities that rules cannot measure.
  3. **Calibrate the judge against humans.** LLM judges show position and verbosity bias, so compare their verdicts with human labels and randomise answer order before trusting the score.
- **Best Free Resources:** Define success criteria and build evaluations (*Claude Platform Docs*); Evaluation of LLM Applications (*Langfuse Docs*); Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences (*Shankar et al.*)
- **Paper:** *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*, Zheng et al. (2023)

---

## FIG. 05 — Context Compaction (`MEMORY & CONTEXT`)
*Diagram caption:* bulky tool outputs are pruned and old turns summarised, while pinned instructions and recent turns stay

- **The Idea:** Context compaction shrinks a long agent session by clearing stale tool results and summarising older turns, while keeping the system prompt and pinned state intact. It matters because long contexts cost more, slow down prefill, and bury key facts in the middle of the window.
- **What to Know:**
  1. **Clear old tool results first.** Once a tool call is far back in the history, its raw output is rarely needed again, so clearing it is the lightest and safest form of compaction.
  2. **Summarise with intent.** A vague summary silently drops decisions and unresolved bugs, so tell the model what to preserve and check the result against the original trace.
  3. **Pin what must never be compressed.** System instructions, the current plan and durable state should survive every compaction, or the agent forgets its constraints mid-task.
- **Best Free Resources:** Effective context engineering for AI agents (*Anthropic*); Lost in the Middle: How Language Models Use Long Contexts (*Liu et al.*); MemGPT: Towards LLMs as Operating Systems (*Packer et al.*)
- **Guide:** *Effective context engineering for AI agents*, Anthropic (2025)

---

## FIG. 06 — Speculative Decoding (`INFERENCE SPEED`)
*Diagram caption:* a draft model proposes K tokens, the target verifies them in one pass, and the first mismatch is resampled

- **The Idea:** Speculative decoding lets a small draft model propose several tokens, then has the large target model check all of them in one parallel forward pass. The accepted prefix is kept and the first mismatch is resampled, so the output follows the target model's distribution.
- **What to Know:**
  1. **Speed comes from parallelism, not shortcuts.** Decoding is usually memory-bound, so verifying K draft tokens in one pass uses the target model more fully than generating one token at a time.
  2. **The gain depends on acceptance rate.** If the draft model often disagrees with the target, most proposals are rejected and the extra draft compute can erase the speed-up.
  3. **It speeds up generation, it does not change quality.** With the right rejection sampling the output matches the target model's distribution, so it is safe to enable without re-evaluating accuracy.
- **Best Free Resources:** Speculative Decoding (*vLLM Docs*); Speculation (*Hugging Face TGI Docs*); Accelerating Large Language Model Decoding with Speculative Sampling (*Chen et al.*)
- **Paper:** *Fast Inference from Transformers via Speculative Decoding*, Leviathan, Kalman and Matias (2023)

---

## FIG. 07 — Tool Schemas & MCP (`AGENT INTERFACES`)
*Diagram caption:* strict schemas and clear descriptions sit between model and server; errors return as hints, not stack traces

- **The Idea:** A tool schema is the contract between the model and your code: typed parameters plus a description of when to use the tool. MCP standardises how servers expose those tools, so one client can call many integrations, and errors should come back as structured hints the model can act on.
- **What to Know:**
  1. **Write descriptions like documentation.** The model picks tools from their names and descriptions, so vague or overlapping descriptions cause wrong tool choices and invented arguments.
  2. **Keep schemas strict and small.** Required fields, enums and tight types reject bad arguments early, and fewer, well-scoped tools reduce confusion in the model's context.
  3. **Return errors the model can fix.** MCP marks tool execution errors with `isError`, so a message like "date must be in the future" lets the model correct itself, while a raw stack trace wastes tokens and leaks internals.
- **Best Free Resources:** Tools specification (*Model Context Protocol*); Define tools (*Claude Platform Docs*); Function calling (*OpenAI API Docs*)
- **Paper:** *Toolformer: Language Models Can Teach Themselves to Use Tools*, Schick et al. (2023)

---

## FIG. 08 — Agent Sandboxing (`EXECUTION SAFETY`)
*Diagram caption:* untrusted code runs inside an isolated boundary; egress is allowlisted and irreversible writes need approval

- **The Idea:** Agent sandboxing runs model-generated code and commands inside an isolated microVM or container with limited permissions. If the agent is tricked or simply wrong, the damage stays inside the sandbox instead of reaching host secrets, internal networks or production data.
- **What to Know:**
  1. **Treat generated code as untrusted.** Prompt injection can steer an agent into running harmful commands, so isolation must hold even when the code looks legitimate.
  2. **Restrict mounts and network egress.** Read-only mounts stop tampering with code and data, and an egress allowlist blocks calls to cloud metadata endpoints and internal services.
  3. **Gate irreversible actions.** Deleting data, sending messages or spending money should pause for human approval, because a sandbox cannot undo effects outside itself.
- **Best Free Resources:** What is gVisor? (*gVisor Docs*); E2B Documentation (*E2B Docs*); OpenHands: An Open Platform for AI Software Developers as Generalist Agents (*Wang et al.*)
- **Paper:** *Firecracker: Lightweight Virtualization for Serverless Applications*, Agache et al. (2020)

---

## FIG. 09 — Semantic Caching (`COST OPTIMISATION`)
*Diagram caption:* embed, look up, and compare against a threshold: a hit skips the model; a miss calls it and stores the answer

- **The Idea:** A semantic cache embeds each incoming query and looks for a stored query with a similar embedding. If similarity clears a threshold, the stored answer is returned in milliseconds without a model call; otherwise the LLM answers and the pair is stored.
- **What to Know:**
  1. **Tune the threshold on your own traffic.** Too low a threshold serves a cached answer to a different question, and too high a threshold misses near-duplicates, so measure false hits and misses on labelled query pairs.
  2. **Similar wording can hide different intent.** "How do I enable caching?" and "How do I disable caching?" can sit close in embedding space, so add checks on entities, intent or filters before serving a hit.
  3. **Scope and expire cache entries.** Keys should include tenant, model and prompt version, and entries need a TTL, or users can receive another user's or an outdated answer.
- **Best Free Resources:** GPTCache: A Library for Creating Semantic Cache for LLM Queries (*GPTCache Docs*); GPTCache: An Open-Source Semantic Cache for LLM Applications (*Bang*); GPTCache: Semantic cache for LLMs (*GitHub, zilliztech*)
- **Paper:** *GPTCache: An Open-Source Semantic Cache for LLM Applications Enabling Faster Answers and Cost Savings*, Bang (2023)

---

## FIG. 10 — Prompt Injection Defense (`SECURITY`)
*Diagram caption:* untrusted data crosses into the model, and every tool call must pass a policy validator before it acts

- **The Idea:** Prompt injection hides instructions inside untrusted content such as web pages, emails, documents or tool output, which the model may follow as if they came from the developer. Robust defence separates trusted instructions from untrusted data and checks every proposed tool call against a policy before it runs.
- **What to Know:**
  1. **Treat all external content as data.** Anything the agent reads can carry instructions, so mark its source and never let retrieved text grant new permissions.
  2. **Enforce policy outside the model.** A deterministic validator on tool calls can block unauthorised sends, deletes or payments even if the model has been persuaded.
  3. **Limit the blast radius.** Least-privilege credentials and human approval for sensitive actions mean a successful injection cannot reach private data or external channels.
- **Best Free Resources:** The lethal trifecta for AI agents (*Simon Willison*); Design Patterns for Securing LLM Agents against Prompt Injections (*Beurer-Kellner et al.*); The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions (*Wallace et al.*)
- **Paper:** *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*, Greshake et al. (2023)

---

## FIG. 11 — RAG vs LoRA vs Fine-Tuning (`ARCHITECTURE`)
*Diagram caption:* changing facts point to RAG, behaviour changes point to LoRA or SFT, and needing both means combining them

- **The Idea:** RAG, LoRA and full fine-tuning solve different problems. RAG supplies changing facts at query time, while LoRA and fine-tuning change how the model behaves, so the right choice depends on whether you need fresh knowledge, new behaviour, or both.
- **What to Know:**
  1. **Use RAG for facts that change.** Updating an index is far cheaper than retraining, and retrieved passages can be cited, filtered by permission and refreshed at any time.
  2. **Use LoRA or SFT for behaviour.** Style, output format and domain-specific reasoning are patterns in the weights, which adapters learn from examples without serving a large retrieval stack.
  3. **Combine them when both are needed.** A domain-adapted model can still retrieve fresh documents, and studies comparing the two found retrieval stronger for injecting new knowledge.
- **Best Free Resources:** LoRA Without Regret (*Thinking Machines Lab*); Retrieval-Augmented Generation for Large Language Models: A Survey (*Gao et al.*); Fine-Tuning or Retrieval? Comparing Knowledge Injection in LLMs (*Ovadia et al.*)
- **Paper:** *LoRA: Low-Rank Adaptation of Large Language Models*, Hu et al. (2021)

---

## FIG. 12 — Tracing & Trajectory Replay (`OBSERVABILITY`)
*Diagram caption:* one request becomes a tree of spans with timing and cost; failed trajectories flow into the eval dataset

- **The Idea:** Tracing records one user request as a tree of spans, such as retrieval, model calls, tool calls and retries, each with its latency, tokens and cost. Replaying a failed trajectory shows exactly where it went wrong, and those failures can be exported straight into the eval dataset.
- **What to Know:**
  1. **Propagate one trace id across every step.** Without a shared id, retrieval, model and tool logs cannot be joined, so multi-step failures look like unrelated errors.
  2. **Record inputs, outputs and cost per span.** Token counts, latency and arguments on each span show whether a slow or expensive request came from retrieval, a long prompt or a retry loop.
  3. **Turn failed traces into eval cases.** Adding real production failures to the golden dataset makes the regression gate test the problems users actually hit.
- **Best Free Resources:** LLM Observability and Application Tracing (*Langfuse Docs*); LangSmith Observability (*LangChain Docs*); Generative AI semantic conventions (*OpenTelemetry*)
- **Spec:** *OpenTelemetry Semantic Conventions for Generative AI*, OpenTelemetry
