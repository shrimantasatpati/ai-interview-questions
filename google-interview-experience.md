# Google Interview Experience — Cleared Phone Screens, Rejected at Onsite

> **Source:** [Sudhanshu (@yadavji_codes)](https://x.com/yadavji_codes)
> **Original Post:** https://x.com/yadavji_codes/status/2137164504060616885
> **Posted:** 6:01 PM · Dec 27, 2026
> **Post Text:** *"This Google interview experience is literally the cheat code to crack MnCs !"*
> **Original Thread:** `r/interviews` • `u/nian2326076`

---

## Summary

Cleared phone screens, rejected at onsite. Sharing because the failure mode is worth understanding — **pattern recognition wasn't the gap, onsite implementation speed was.** Different muscles than I'd realized.

---

## Round 1 — DSA (Phone Screen) ✅ Cleared

Custom array problem with rounds-based operations:
- Given array + starting position + value `x`, iterate over multiple rounds
- On odd rounds: from current index, scan **left** for the closest index whose value is exactly double the current
- On even rounds: same, but scan **right**
- When found, add `x` to current index. Continue while operations are possible.

Wrote brute force first, then discussed an optimized approach. Interviewer was visibly distracted (kept looking at something off-screen), which was disorienting — flagged it to the recruiter afterward, she said feedback was positive anyway.

---

## Round 2 — Googlyness ✅ Cleared

Best interviewer of the loop, based in Japan, very natural conversational style. Topics: collaboration, ownership, conflict resolution, decision-making. Felt like a discussion, not a test.

Recruiter confirmed both cleared and moved to onsite.

---

## Round 3 — Onsite DSA (Trie Prefix)

Classic: given a list of words and a query prefix, return all words starting with it.

```text
words = ["abc", "abd", "abef", "xyz"]
prefix = "ab"
output: ["abc", "abd", "abef"]
```

Recognized it as a Trie immediately, walked through the structure (`TrieNode` + children map + `isWord` flag + DFS from prefix node). **Couldn't finish the full implementation in time.** Interviewer was strict — no nudges, just watched me struggle. That silence is brutal at Google.

---

## Round 4 — Onsite DSA (LC 2188 — Minimum Time to Finish the Race)

Hard DP. Interviewer broke it into two parts. Solved part 1 (per-tire minimum cost lookup with the geometric-series cutoff), couldn't get the DP follow-up cleanly under time.

Got the rejection call a week later.

---

## Honest Diagnostic — Where the Prep Gap Was

- **What worked:** Pattern recognition. R1's array-walk + R3's Trie identification were both instant — drilled patterns on **PracHub** and immediately knew each problem's shape.
- **What failed:** Implementation speed on hard patterns under pressure. Recognizing *"this is a Trie"* isn't the same as coding `TrieNode` + `insert` + `prefix-search` cleanly in the 25 minutes left after problem discussion. Same for LC 2188 — recognizing the DP transition isn't the same as writing it cleanly with a strict interviewer watching in silence.

### Key Lesson
> Pattern recognition gets you to the right approach fast, which is hugely valuable, but Google onsite separately tests whether you can **implement that approach cleanly under pressure with zero nudges**.

### What I Would Do Differently
1. Keep pattern drilling for recognition speed — at phone-screen + first-onsite difficulty it's enough on its own.
2. **Layer on top:** 20–30 timed implementations of each "involved" pattern in an IDE — Trie, segment tree, advanced DP transitions, monotonic stack, union-find (patterns where implementation is more involved than the algorithm). Time-boxed, no autocomplete, no hints, no LC test runner.
3. Pair-program with someone who stays silent like a Google interviewer would. Doing it in silence is a separate skill from doing it with feedback.
