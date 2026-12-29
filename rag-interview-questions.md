# RAG Interview Questions

## Question 1
Your RAG system was 92% accurate at launch. Three months later, users say the answers are getting worse. You haven't changed the model, the prompt, or the code. What broke, and how would you prove it? What's your approach?

- The failure almost always stems from data drift, query drift, or silent pipeline/infrastructure degradation.
- Run your eval set continuously and maintain consistent accuracy.
- Investigate data drift first: document updates can change chunking and retrieval quality even when the model stays the same. Compare retrieval results against the original evaluation set and check embedding and index health.
- Retrieval quality can silently degrade even when the model hasn't changed.
- Rerun the launch eval on today's index — if it still hits 92%, then the user questions/queries changed (query drift) rather than retrieval quality degrading.
- Check for data drift and retrieval quality degradation (including disturbed chunking after document updates).
- Customer behavior has changed and the vector database does not contain documents with answers to the new questions (outdated RAG / knowledge gap).
- The vector database may have relevant documents that are not captured properly during indexing (embedding / indexing drift).

## Question 2
If you evaluate a RAG system on a public document (e.g., Apple's 2024 annual report asking *"Why did operating income rise while net income fell?"*), how do you prove the RAG system is actually using retrieved documents rather than the LLM's pretrained memory?

- Create a simulated/modified copy of the report with key figures changed (e.g., quietly taking $1.829B off the tax bill) and run the exact same question against both copies. Inspect the very first retrieved passage and check whether the answer follows the edited figure.
- Ask about a figure that exists only in the edited copy and change only that figure. If the answer does not move, the document was just decoration and retrieval never got graded.
- Test the opposite (deletion) case: create a third copy with every mention of the target passage/amount removed and nothing else changed. The right answer is *"not in this report"*; a model that still outputs the real number is answering from memory during a retrieval miss.
- Use a relevance gate to stop weak passages before they reach the model, because a prompt instruction alone is often not enough to prevent parametric memory bleed.
- Also alter a figure the question never directly asks about (like a footnote) — the retriever can fetch the right passage while the model still answers from memory, so seeing which planted values actually appear in the answer is diagnostic.
- Test with a small synthetic report that never existed online (same layout) to cleanly separate retrieval from recall with zero contamination risk.
- Extend the test to two conflicting document versions where the newer one must win and the response has to cite the correct source.
- Check realistic edge cases (e.g., changing a refund timeline to day 38 when a day-12 answer would pass even with search turned off).