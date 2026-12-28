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