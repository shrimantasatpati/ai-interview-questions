LLM inference in 6 lines:

> you send a prompt 
> it gets broken into small pieces called tokens 
> the model reads all of them at once 
> then it writes the answer one token at a time 
> it keeps notes in gpu memory so it doesn't reread everything 
> you see the words appear as they're written

The entire inference engineer role revolves around how you can make this faster and cheaper, for thousands of users at once.

what's the hardest part of inference for you right now?