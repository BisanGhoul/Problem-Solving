# Two Pointers — A Complete Interview Guide

Java. Built one pattern at a time. Every section is **intuition first**, then the
invariant you say out loud, then the template, then every variation and trap —
with the exact LeetCode trigger phrase that tells you which pattern you're in.

This is a study repo, not a solutions dump. The goal is *recognition and
reconstruction under pressure*, not memorizing 40 answers.

---

## The one idea behind all of it

Almost every two-pointer problem is the same move. The brute force examines all
pairs `(i, j)` — an **n² grid** of possibilities. You prove that after **one
comparison** you can throw away an entire **row or column** of that grid in O(1).
Two pointers is a linear path through the grid that never revisits a discarded row.

That proof — *why is it safe to move this pointer and never look back?* — **is the
interview.** The code is eight lines. The argument is the answer.

> [!NOTE]
> **The amortization fact — you will be asked it.**
> An inner `while` loop looks like O(n²). It usually isn't. A pointer that only
> ever advances moves at most `n` times across the **entire** run — the inner
> loop doesn't reset it. Total work is bounded by total advancement → **O(n)
> amortized.** True for array compaction and for every sliding-window problem.

---

## Which pattern? — the decision tree

Two questions, in order.

**Q1 — Is the answer a *pair of positions*, or a *contiguous region*?**
- pair / two ends / two lists → **two pointers**
- region ("subarray", "substring") → **sliding window**

**Q2 — narrow it down:**

| If **pair**… | → | File |
|---|---|---|
| input is **sorted** (or symmetric) | **A. Opposite direction** — `l=0, r=n-1`, converge | [`01-opposite-direction.md`](./01-opposite-direction.md) |
| two sequences to zip, or a keep/skip call | **B. Same direction** — both start left | [`02-same-direction.md`](./02-same-direction.md) |
| linked list, or array-as-successor | **C. Fast / slow** | *coming soon* |

| If **region**… | → | File |
|---|---|---|
| size `k` is given | **D. Fixed window** | *coming soon* |
| size is what you're optimizing | **E. Dynamic window** | *coming soon* |
| contains **negatives** | **F. Neither — prefix sum + hashmap** | *coming soon* |

---

## Family map

| | Sub-pattern | Anchor problems | Priority | Status |
|---|---|---|---|---|
| **A1** | Sorted two-sum | 167 | 🔴 own cold | ✅ [Branch A](./01-opposite-direction.md) |
| **A2** | Symmetric scan (palindrome / reverse) | 125, 344 | 🔴 own cold · free | ✅ [Branch A](./01-opposite-direction.md) |
| **A5** | 3Sum & k-Sum + dedup | 15, 16 | 🔴 own cold | ✅ [Branch A](./01-opposite-direction.md) |
| **A3** | Container / max-area greedy | 11 | 🟡 nice to have | ✅ [Branch A](./01-opposite-direction.md) |
| **A6** | Dutch-flag partition | 75 | 🟡 nice to have | ✅ [Branch A](./01-opposite-direction.md) |
| **A4** | Trapping rain water | 42 | ⚪ awareness | ✅ [Branch A](./01-opposite-direction.md) |
| **B1** | Reader/writer compaction | 26, 27, 80, 283, 905, 443 | 🔴 own cold · free | ✅ [Branch B](./02-same-direction.md) |
| **B1-back** | Backward write (output grows) | 88, 1089 | 🔴 own cold · cheap | ✅ [Branch B](./02-same-direction.md) |
| **B2** | Two-sequence scan | 392, 349, 350 | 🟡 nice to have | ✅ [Branch B](./02-same-direction.md) |
| **C** | Fast / slow, cycle detection | 141, 142, 876, 19, 287 | 🔴 own cold | ⏳ next |
| **D/E/F** | Sliding window | 121, 3, 424, 76, 239, 567 | 🔴 own cold | ⏳ planned |

---

## How to read the badges

**Priority — where to spend your time:**

| Badge | Meaning | Time budget |
|---|---|---|
| 🔴 **own cold** | write it without thinking; shows up constantly | drill until automatic |
| 🟡 **nice to have** | understand the argument, can rebuild it live | one focused pass |
| ⚪ **awareness** | recognize the trigger, know the idea exists | read once, don't grind |

**List membership** — is the problem on a famous curated list?

| Badge | List |
|---|---|
| 🟩 `NC150` | in the NeetCode 150 |
| 🟦 `Blind75` | in the original Blind 75 |

Within each file, sub-patterns are ordered **by ROI** — top to bottom. If you only
have an hour, the first three of each file *are* the hour.

---

## NeetCode 150 coverage

NeetCode 150's official **Two Pointers** category is exactly 5 problems — all
opposite-direction, all in [`01-opposite-direction.md`](./01-opposite-direction.md):

| # | Problem | Sub-pattern | Difficulty | Lists |
|---|---|---|---|---|
| 125 | Valid Palindrome | A2 | Easy | 🟩 🟦 |
| 167 | Two Sum II — Input Array Is Sorted | A1 | Medium | 🟩 |
| 15 | 3Sum | A5 | Medium | 🟩 🟦 |
| 11 | Container With Most Water | A3 | Medium | 🟩 🟦 |
| 42 | Trapping Rain Water | A4 | Hard | 🟩 |

The same-direction problems (26, 27, 80, 283, 88, 392 …) are **not** a NeetCode 150
category — NeetCode doesn't drill array compaction as its own pattern. They're
LeetCode-tagged fundamentals worth owning anyway, because they teach the
`w ≤ r` invariant that everything else reuses.

---

## Files

1. [`01-opposite-direction.md`](./01-opposite-direction.md) — Branch A. Sorted /
   converging pointers. All 5 NeetCode 150 two-pointer problems live here.
2. [`02-same-direction.md`](./02-same-direction.md) — Branch B. Reader/writer
   compaction and two-sequence scan. The `w ≤ r` invariant.
3. *Fast / slow (Branch C) — coming soon.*
4. *Sliding window, fixed & dynamic (D / E / F) — coming soon.*

> The LeetCode problem statements here are **paraphrased**; only the short trigger
> phrase that reveals the pattern is quoted, so you learn to read the signal
> without reproducing the full prompt. Always confirm details on the LeetCode page.
