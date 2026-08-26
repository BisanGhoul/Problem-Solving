# Same Direction (Branch B)

Both pointers start at one end and only ever move toward the other. One reads, one
writes — or both read, on two different sequences. The whole branch rests on a single
inequality.

**Priority badges:** 🔴 own cold · 🟡 nice to have · ⚪ awareness
**List badges:** 🟩 NeetCode 150 · 🟦 Blind 75

> [!NOTE]
> **These aren't a NeetCode 150 category.** NeetCode doesn't drill array compaction as
> its own pattern, so none of these carry an 🟩. They're LeetCode-tagged fundamentals
> worth owning anyway — they teach the `w ≤ r` invariant that the rest of the family
> reuses, and they're common warm-ups and phone-screen questions.

Sub-patterns are **ordered by ROI** — top to bottom.

---

## The model: `w ≤ r`

Two heads on a tape.

| pointer | motion | meaning |
|---|---|---|
| `r` — **reader** | scans `0 → n-1` **unconditionally** | every element must be examined; nothing to skip |
| `w` — **writer** | trails behind | where the next kept element goes |
| `r − w` | the gap | how many you've discarded so far |

At each step: look at `a[r]`. Keep it → write to `a[w]`, then `w++`. Reject it → do
nothing, just `r++`. At the end, `w` is the new length.

The tape has three zones:

- `a[0..w-1]` — **committed.** The answer, in original order.
- `a[w..r-1]` — **garbage.** Read, resolved, free to overwrite.
- `a[r..n-1]` — **unread.** Pristine input. Never touch it.

> [!NOTE]
> **Say this out loud — it's the entire correctness story.**
> `w ≤ r` always. Both start at 0; `r` advances every iteration; `w` advances *at most*
> once per iteration — so `w` can never outpace `r`. When I write to `a[w]`, either
> `w == r` (writing a cell to itself, a no-op) or `w < r` (that cell was already read and
> resolved). **I can never clobber data I haven't read yet.** That's an induction proof
> in two sentences, and it covers the whole branch.

> [!TIP]
> **Why `w` never needs `+1` or `-1`.** `w` is a **count and an index at the same time** —
> elements written so far equals the index of the next free slot. So `return w` is bare,
> and this branch has fewer off-by-ones than any other.

**One notation, locked:** `w` = writer = **next free slot**, `r` = reader. Never mix it
with the "`w` = last written index" convention — mixing them is how the dedup bug below
survives in notes.

---

## B1 — Reader/writer compaction &nbsp; 🔴 own cold · basically free

> [!TIP]
> **Why two pointers here — name the right lever.** Everywhere else two pointers is a
> *time* optimization. **B1 is the exception:** brute force is already O(n) (copy keepers
> to a new array). The pointers buy **space**, not time — O(n) auxiliary → O(1). Saying
> "time" here signals you pattern-matched instead of reasoning.

### The template

```java
int w = 0;
for (int r = 0; r < a.length; r++)
    if (keep(a[r]))
        a[w++] = a[r];   // keep() is the ONLY thing that varies
return w;                // new length AND next write index
```

> [!NOTE]
> **`for`, not `while`.** The `for` header makes `r++` structurally unconditional —
> impossible to forget. As a `while` you own the increment on *both* branches; missing it
> on the skip branch is the classic infinite loop. The only place `while` wins is
> multi-cell writes, where `r` jumps by a whole run.

### The keep-condition

The skeleton is fixed. The one design decision is the boolean. It lands in one of two
buckets:

| Type | Depends on | Use when | Condition |
|---|---|---|---|
| **A — stateless** | `a[r]` only | you know what to drop up front | `a[r] != val` |
| **C — prefix-aware** | `a[w-k]` | keep at most `k` copies (sorted input) | `a[r] != a[w-k]` |

("Uniqueness" is just **C at k = 1** — no separate case.)

| Type | `w` starts | `r` starts | Guard |
|---|---|---|---|
| A | 0 | 0 | none — empty array falls out free |
| C(k) | k | k | `if (n <= k) return n;` |

> [!CAUTION]
> **The `a[w-k]` rule — `a[r-k]` is a landmine.**
> *The reader's past is being overwritten. The writer's past is the answer. Compare
> against the answer.*
>
> `a[r-1]` survives only **by coincidence** — the writer reaches index `r-1` exactly
> once, via a self-write. `a[r-2]` gets no such protection. Watch LC 80 break with
> `a[r] != a[r-2]` on `[1,1,1,2,2,3]`:
>
> - `r=3`: `a[3]=2` vs `a[1]=1` → differ → keep → `a[2]=2`. Array: `[1,1,`**`2`**`,2,2,3]`
> - `r=4`: `a[4]=2` vs `a[2]=`**`2`** — but that cell held `1` until you clobbered it →
>   reads equal → **wrongly skips a copy it should keep**
>
> Returns `[1,1,2,3]`/4; correct is `[1,1,2,2,3]`/5. `a[w-2]` passes. On LC 26 both
> happen to work, which is exactly why the bad habit forms and then fails one problem
> later.

### At most k — LC 26 and LC 80 are the same function

```java
// LC 26 is k = 1. LC 80 is k = 2. That is the only difference.
int keepAtMostK(int[] a, int k) {
    if (a.length <= k) return a.length;   // first k always survive
    int w = k;
    for (int r = k; r < a.length; r++)
        if (a[r] != a[w - k])
            a[w++] = a[r];
    return w;
}
```

> [!NOTE]
> **Why `a[w-k]` is the right question.** Input is sorted, so the committed prefix is
> sorted. If `a[r] == a[w-k]`, everything between them is squeezed between two equal
> values → all `k` are copies of `a[r]` → quota full → skip. If `a[r] != a[w-k]`, then
> `a[w-k] < a[r]` → at most `k-1` copies committed → room → keep.

> [!TIP]
> **Don't keep a counter.** The obvious "at most k" uses a `count` local — and it's where
> almost every wrong LC 80 comes from (see the case study below). The written prefix
> already stores the state: `a[w-k]` *is* the counter, in O(1), with nothing to desync.
> Reaching for a counter inside a reader/writer loop? Ask first whether the prefix already
> knows. (Sorted input is load-bearing — unsorted needs a `HashMap` of counts and loses
> the O(1) space.)

### Write vs swap

| | Write | Swap |
|---|---|---|
| line | `a[w++] = a[r];` | `swap(a, w++, r);` |
| use when | rejects are **garbage** | rejects must **survive** |
| problems | 26, 27, 80, 443 | 283, 905 |
| cost | 1 assignment | 3 assignments |

Getting it backwards is asymmetric: swap-on-26 is harmless but slower; **write-on-905
silently destroys** the values you were told to keep.

**LC 27 — Remove Element.**
> [Remove all occurrences of `val` in place; return the new length. Order may
> change.](https://leetcode.com/problems/remove-element/)

Note **"the order of the elements may be changed"** — 27 is the *only* one here that
frees you from preserving order, which is an invitation (see the tip below).

```java
int removeElement(int[] a, int val) {
    int w = 0;
    for (int r = 0; r < a.length; r++)
        if (a[r] != val) a[w++] = a[r];
    return w;
}
```

> [!TIP]
> **27's hidden follow-up.** When order is free, don't compact — plug the hole from the
> back, writing only on a hit (optimal when `val` is rare). And notice it's
> **opposite-direction**: "preserve order" is exactly what forces same-direction.
> ```java
> int w = 0, n = a.length;
> while (w < n) {
>     if (a[w] == val) a[w] = a[--n];   // pull a survivor back from the tail
>     else w++;
> }
> return n;
> ```

**LC 283 — Move Zeroes** — rejects (zeros) must survive at the tail → swap.
> [Move all 0s to the end, keeping the non-zeros in
> order.](https://leetcode.com/problems/move-zeroes/)

```java
// write + fill (two phases)
void moveZeroes(int[] a) {
    int w = 0;
    for (int r = 0; r < a.length; r++)
        if (a[r] != 0) a[w++] = a[r];
    while (w < a.length) a[w++] = 0;
}
```

```java
// swap (one pass, no tail loop)
void moveZeroes(int[] a) {
    for (int w = 0, r = 0; r < a.length; r++)
        if (a[r] != 0) { int t = a[w]; a[w] = a[r]; a[r] = t; w++; }
}
```

> [!TIP]
> **Why swap needs no tail loop — a stronger invariant.** Plain B1 says the gap is
> *garbage*. The swap version says something sharper: **the gap is all zeros.** Each swap
> trades a non-zero at `r` for a zero at `w` — the zero lands exactly where a discarded
> cell would go, and the tail fills itself. When `w == r` it's a self-swap, no-op.

### Multi-cell writes &nbsp; — LC 443

> [Run-length compress a char array in place: each group becomes the character followed by
> its count (counts > 1). Return the new length.](https://leetcode.com/problems/string-compression/)

The writer writes several cells per run (the char, then its count digits), so the danger
is: could it ever write **more** cells than the reader already consumed? If so, `w`
overtakes `r` and eats unread input. Compare, run by run, **emit vs. consume**:

| run length `k` | reader **consumes** | writer **emits** | emit ≤ consume? |
|---|---|---|---|
| 1 | 1 | 1 — just `a` (count of 1 is dropped) | ✅ equal |
| 2 | 2 | 2 — `a2` | ✅ equal |
| 5 | 5 | 2 — `a5` | ✅ writer falls behind |
| 12 | 12 | 3 — `a12` | ✅ writer falls behind |
| 100 | 100 | 4 — `a100` | ✅ writer falls behind |

Emit is `1 + digits(k)`, consume is `k`, and `1 + digits(k) ≤ k` for every `k ≥ 1`. So
the writer never gets ahead of the reader — at worst it **ties** (runs of 1 and 2). `w`
can touch `r` but never pass it. That's why `w ≤ r` survives even though you're writing
multiple cells per step.

```java
int compress(char[] c) {
    int w = 0, r = 0;
    while (r < c.length) {                       // while — r jumps by a whole run
        char ch = c[r];
        int run = 0;
        while (r < c.length && c[r] == ch) { r++; run++; }   // consume the run FIRST
        c[w++] = ch;                                         // then emit
        if (run > 1)
            for (char d : Integer.toString(run).toCharArray())
                c[w++] = d;
    }
    return w;
}
```

Consume the whole run *before* emitting — emitting as you go breaks the inequality.

### When forward breaks — backward writing &nbsp; 🔴 own cold · cheap

Forward compaction works because the writer *trails*. It dies the moment output can be
**longer** than what you've consumed: the writer catches up, passes the reader, eats
unread input. Fix: **write toward the free space.** Free space at the back → start at the
back, walk left. `w ≤ r` becomes `w ≥ r`.

> [!TIP]
> **Direction is arithmetic, not memorization.** Ask: *does the output fit in the space
> I've already consumed?* Yes → forward. No → backward. LC 88 isn't a special case; it's
> the arithmetic coming out the other way.

**LC 88 — Merge Sorted Array.**
> [Merge sorted `nums2` into sorted `nums1` in place; `nums1` has size `m + n` with the
> last `n` slots set to 0.](https://leetcode.com/problems/merge-sorted-array/)

That sentence — **"nums1 has extra space at the end"** — *is* the hint. A forward merge
would overwrite `nums1[0]` while it's still unread.

```java
void merge(int[] a, int m, int[] b, int n) {
    int ra = m - 1, rb = n - 1, w = m + n - 1;
    while (rb >= 0)                              // b drained ⇒ rest of a is already home
        a[w--] = (ra >= 0 && a[ra] > b[rb]) ? a[ra--] : b[rb--];
}
```

> [!NOTE]
> **Safety, one line:** `w == ra + rb + 1` always, and `rb ≥ 0` inside the loop, so
> `w > ra` — writer strictly ahead of reader. Perfect mirror of `w ≤ r`. **Loop on `rb`,
> not `w`:** if `b` drains, the rest of `a` is already in place (zero work); only `rb`'s
> exhaustion means "done".

**LC 1089 — Duplicate Zeros** (output grows) — ⚪ awareness.
> [Duplicate each zero in place, shifting the rest right, dropping whatever falls off the
> end.](https://leetcode.com/problems/duplicate-zeros/)

```java
void duplicateZeros(int[] a) {
    int n = a.length, z = 0;
    for (int x : a) if (x == 0) z++;
    for (int r = n - 1, w = n + z - 1; r >= 0; r--, w--) {
        if (w < n) a[w] = a[r];
        if (a[r] == 0 && --w < n) a[w] = 0;
    }
}
```

Reusable shape: **count → compute the virtual end → write backward, discarding overflow.**

---

## B2 — Two-sequence scan &nbsp; 🟡 nice to have

Same direction, different shape. No writer, no in-place hazard — both pointers read, they
just read *different arrays*. Notation shifts with the roles: `i`/`j` for two readers.

```java
int i = 0, j = 0;
while (i < len1 && j < len2) {
    if (match(seq1[i], seq2[j])) i++;   // only the matched side advances
    j++;                                // the scanned side always advances
}
return i == len1;
```

### LC 392 — Is Subsequence
> [Is `s` a subsequence of `t`?](https://leetcode.com/problems/is-subsequence/)

```java
boolean isSubsequence(String s, String t) {
    int i = 0, j = 0;
    while (i < s.length() && j < t.length()) {
        if (s.charAt(i) == t.charAt(j)) i++;
        j++;
    }
    return i == s.length();
}
```

> [!NOTE]
> **Why greedy is correct — this is what gets graded.** Matching `s[i]` at the *earliest*
> spot in `t` is never worse. If some valid embedding matches `s[i]` at position `p` and
> greedy matched it at `q ≤ p`, anything the other can match after `p`, greedy can match
> after `q` — it has at least as much of `t` left. So if any embedding exists, greedy
> finds one. (An exchange argument: swap the optimum's choice for mine, nothing gets
> worse.)

> [!IMPORTANT]
> **392's stated follow-up — expect it.** 10⁹ queries against the same `t`? The scan is
> O(|t|) *per query* — dead. Preprocess `t` once into per-character sorted position lists,
> binary-search the next occurrence `> prev`. O(|t|) once, then O(|s| log|t|) per query.
> **The scan doesn't get tuned — it gets replaced.**
> ```java
> List<Integer>[] pos = new List[26];
> for (int c = 0; c < 26; c++) pos[c] = new ArrayList<>();
> for (int j = 0; j < t.length(); j++) pos[t.charAt(j) - 'a'].add(j);
>
> boolean isSubsequence(String s) {                 // per query
>     int prev = -1;
>     for (char ch : s.toCharArray()) {
>         List<Integer> p = pos[ch - 'a'];
>         int lo = 0, hi = p.size();
>         while (lo < hi) {                          // first index > prev
>             int mid = (lo + hi) >>> 1;
>             if (p.get(mid) > prev) hi = mid; else lo = mid + 1;
>         }
>         if (lo == p.size()) return false;
>         prev = p.get(lo);
>     }
>     return true;
> }
> ```

**Same skeleton, variable step size.** The match branch can advance by 2, by k, or
conditionally — the *structure* is what makes it the pattern:

```java
// "broken keyboard": each typed char doubles, except at most one single "fix"
boolean typed(String s, String t) {
    int i = 0, j = 0, fixes = 0;
    while (i < s.length() && j < t.length()) {
        if (t.charAt(j) != s.charAt(i)) return false;
        if (j + 1 < t.length() && t.charAt(j + 1) == s.charAt(i)) j += 2;
        else { j += 1; fixes++; }
        i++;
    }
    return i == s.length() && j == t.length() && fixes <= 1;
}
```

The three-part return is the lesson: a `&&` loop exit leaves **two** pointers unresolved.
Check both, plus your budget.

---

## B1 + B2 fused

Two readers *and* a writer. Direction still falls out of the arithmetic.

### LC 350 — Intersection of Two Arrays II
> [Return the intersection of two arrays, with each element appearing as many times as it
> shows in both.](https://leetcode.com/problems/intersection-of-two-arrays-ii/)

```java
int[] intersect(int[] a, int[] b) {
    Arrays.sort(a); Arrays.sort(b);
    int i = 0, j = 0, w = 0;
    while (i < a.length && j < b.length) {
        if (a[i] < b[j])      i++;
        else if (a[i] > b[j]) j++;
        else { a[w++] = a[i++]; j++; }   // w <= i always ⇒ safe to write into a
    }
    return Arrays.copyOf(a, w);
}
```

**LC 349 — Intersection of Two Arrays** wants each value **once** → bolt on the C(1)
dedup:

```java
else {
    if (w == 0 || a[w - 1] != a[i]) a[w++] = a[i];   // "unique" is a component
    i++; j++;
}
```

---

## Case study — the LC 80 attempt that failed

**LC 80 — Remove Duplicates from Sorted Array II.**
> [Keep each value at most twice, in place, preserving order; return the new
> length.](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)

A common wrong attempt:

```java
// broken
int w = 0, count = 0;
for (int r = 1; r < nums.length; r++) {
    if (nums[r] == nums[r - 1]) count++;
    if (count < 2) { w++; nums[w] = nums[r]; }
    else count = 0;                              // the bug lives here
}
return w + 1;
```

> [!CAUTION]
> **It passes both of LC 80's own examples** (`[1,1,1,2,2,3]`→5, `[0,0,1,1,1,1,2,3,3]`→7)
> and **fails 670 of the 1023** sorted shapes of length ≤ 10. The visible tests were never
> going to catch it.

**Root cause:** `count` should describe *the run*, but it's written by *the write
decision*. One variable, two owners → two bugs pulling opposite ways.

| | Bug 1 — keeps too few | Bug 2 — keeps too many |
|---|---|---|
| what | never reset on a new value — carries across the boundary | reset when the cap fires, not when the run ends |
| minimal input | `[0,0,1,1]` → returns 3 `[0,0,1]` | `[0,0,0,0]` → returns 3 `[0,0,0]` |
| correct | 4 `[0,0,1,1]` | 2 `[0,0]` |

> [!NOTE]
> **Why the bugs hide each other.** One drops copies, one adds them. On the given examples
> they either don't fire or the damage lands on equal values, so the output is still
> right. **Bugs that cancel are worse than bugs that don't — they delete your feedback.**

```java
// fix 1 — keep the counter, let the RUN own it (correct, but reads a[r-1] + a local)
int w = 1, count = 1;
for (int r = 1; r < a.length; r++) {
    count = (a[r] == a[r - 1]) ? count + 1 : 1;
    if (count <= 2) a[w++] = a[r];
}
return w;

// fix 2 — delete the counter (safe by construction, generalizes by one digit)
int w = 2;
for (int r = 2; r < a.length; r++)
    if (a[r] != a[w - 2]) a[w++] = a[r];
return w;
```

**The bug wasn't the reset. The bug was having a counter at all.**

---

## Complexity

| Problem | Time | Space |
|---|---|---|
| 26 / 27 / 80 / 283 / 905 | O(n) | O(1) |
| 443 | O(n) — inner loop amortized | O(1) |
| 88 | O(m+n) | O(1) |
| 392 | O(\|t\|) | O(1) |
| 392 follow-up | O(\|t\|) once, then O(\|s\| log\|t\|) / query | O(\|t\|) |
| 349 / 350 | O(n log n + m log m) — **the sort dominates** | O(1) aux |

---

## Traps

| Trap | Fix |
|---|---|
| `a[r-k]` for an output question | Use `a[w-k]` — the writer's past is the answer |
| Mixing "next slot" and "last index" conventions | Pick next-slot, `return w` bare |
| a `count` local for "at most k" | Delete it — `a[w-k]` is the counter |
| Type C on unsorted input | Only works sorted; else `HashMap`, loses O(1) |
| writing when rejects must survive (283, 905) | Swap |
| merging 88 from the front | Backward — forward overwrites unread input |
| emitting mid-run in 443 | Consume the whole run first |
| checking only `i` at a B2 loop end | `&&` exit leaves two pointers — check both |
| `while` loop, forgotten `r++` on skip | Use `for` |

---

## Recognition — trigger phrases for Branch B

| Phrase in the problem | Pattern |
|---|---|
| "in place" + "return the new length" / "order preserved" | B1 |
| "sorted" + "each element appears once / at most twice" | B1 (dedup, Type C) |
| "move … to the end" / "partition by" | B1 (swap) |
| "compress" / run-length | B1 (multi-cell) |
| "nums1 has extra space at the end" | B1 (backward) |
| "is s a subsequence of t" | B2 |
| "intersection of two arrays" | B1 + B2 |

---

## Practice checklist

None are in the NeetCode 150 Two Pointers category, but all are common LeetCode
fundamentals:

- [ ] 27 · Remove Element · Easy · **B1 (Type A)**
- [ ] 26 · Remove Duplicates from Sorted Array · Easy · **B1 (Type C, k=1)**
- [ ] 80 · Remove Duplicates from Sorted Array II · Medium · **B1 (Type C, k=2)**
- [ ] 283 · Move Zeroes · Easy · **B1 (swap)**
- [ ] 905 · Sort Array By Parity · Easy · **B1 (swap)**
- [ ] 443 · String Compression · Medium · **B1 (multi-cell)**
- [ ] 88 · Merge Sorted Array · Easy · **B1 (backward)**
- [ ] 1089 · Duplicate Zeros · Easy · **B1 (backward)**
- [ ] 392 · Is Subsequence · Easy · **B2**
- [ ] 350 · Intersection of Two Arrays II · Easy · **B1 + B2**
- [ ] 349 · Intersection of Two Arrays · Easy · **B1 + B2**

---

## Bonus — where you've already seen this

> [!TIP]
> **B1 with swap is quicksort's Lomuto partition.** Same reader/writer, `keep = a[r] <
> pivot`:
> ```java
> int partition(int[] a, int lo, int hi) {
>     int pivot = a[hi], w = lo;
>     for (int r = lo; r < hi; r++)
>         if (a[r] < pivot) { int t = a[w]; a[w] = a[r]; a[r] = t; w++; }
>     int t = a[w]; a[w] = a[hi]; a[hi] = t;   // pivot into place
>     return w;
> }
> ```
> And B1 with write *is* C++'s `std::remove_if` / `std::unique`. Naming that connection in
> an interview reads as fluency, not trivia.

---

**Back to** [`README.md`](./README.md) · **Prev:** [`01-opposite-direction.md`](./01-opposite-direction.md)
