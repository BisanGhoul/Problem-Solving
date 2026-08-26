# Opposite Direction (Branch A)

Two pointers start at the **two ends** of the array and walk **toward each other**.
`l` at `0`, `r` at `n-1`, loop while `l < r`. Each step you look at the pair
`(a[l], a[r])`, make one decision, and move one pointer (sometimes both) inward.

Sub-patterns below are **ordered by ROI** — do them top to bottom.

**Priority badges:** 🔴 own cold · 🟡 nice to have · ⚪ awareness
**List badges:** 🟩 NeetCode 150 · 🟦 Blind 75

---

## The one move: the elimination argument

This is the whole branch. Get this and everything else is a variation.

Brute force checks all pairs `(i, j)` — the **n² grid**. Two pointers walks a single
line through that grid because **one comparison lets you delete an entire row or
column** and never look at it again.

Concretely, on a **sorted** array looking for a pair summing to `target`:

```
sum = a[l] + a[r]
```

- **`sum > target`** → too big. `a[r]` is the largest value left; paired with the
  *smallest* value left (`a[l]`) it's already too big, and with anything larger it's
  worse. So **`a[r]` can't be in any answer.** Delete it: `r--`. (Killed a column.)
- **`sum < target`** → mirror. `a[l]` paired with the largest value left is still too
  small. **`a[l]` can't be in any answer.** Delete it: `l++`. (Killed a row.)
- **`sum == target`** → found it.

Each step removes a full row or column in O(1). At most `2n` steps → **O(n)**.

> [!IMPORTANT]
> **Sortedness is the license.** The whole argument rests on "moving `l` right makes
> the sum go up," which is only true if the array is sorted. Remove sortedness and
> the elimination is invalid — you're back to a hashmap. This one sentence separates
> **LC 1** (unsorted → hashmap) from **LC 167** (sorted → two pointers), and
> interviewers probe exactly here.

> [!NOTE]
> **What the lever buys you.** Same-direction (Branch B) was already O(n); two
> pointers there buys **space**. Opposite-direction starts from an O(n²) brute force;
> two pointers buys **time**. Naming the right lever ("here it's a time optimization")
> signals you understand *why* the pattern applies, not just that it does.

---

## A1 — Sorted Two-Sum &nbsp; 🔴 own cold

The foundation. Everything below is this plus a wrapper. If you own one Branch-A
problem cold, make it this one.

### LC 167 — Two Sum II · Input Array Is Sorted &nbsp; 🟩
> [1-indexed sorted array; return the indices of the two numbers adding to `target`.
> Exactly one solution; can't reuse an element.](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

The phrase doing all the work: **"constant extra space."** That's what rules out the
hashmap you'd use on unsorted LC 1 and forces the two-pointer walk. *Sorted* +
*constant space* = this pattern.

```java
int[] twoSum(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l < r) {
        int sum = a[l] + a[r];
        if (sum == target) return new int[]{l + 1, r + 1};  // 1-indexed
        if (sum < target)   l++;                            // need bigger → raise the floor
        else                r--;                            // need smaller → lower the ceiling
    }
    return new int[]{-1, -1};
}
```

> [!NOTE]
> **The invariant, say it out loud.** Every pair that could sum to `target` still
> lies inside the window `[l, r]`. Each move discards only pairs that provably can't.
> When `l` and `r` meet, every candidate has been checked or ruled out.

**Trap:** the `+1` on the return is LC 167's 1-indexing, not part of the pattern.
Read the index base every time — some variants are 0-indexed.

---

## A2 — Symmetric scan (palindrome / reverse) &nbsp; 🔴 own cold · basically free

Same setup, but the ends are *compared* or *swapped* rather than summed. Trivial to
write, shows up constantly as a warm-up or a sub-step of a harder problem.

### LC 344 — Reverse String
> [Reverse an array of characters.](https://leetcode.com/problems/reverse-string/)

The tell: **"in-place with O(1) extra memory."** In-place + constant space = swap the
ends and converge.

```java
void reverseString(char[] s) {
    int l = 0, r = s.length - 1;
    while (l < r) {
        char t = s[l]; s[l] = s[r]; s[r] = t;
        l++; r--;
    }
}
```

### LC 125 — Valid Palindrome &nbsp; 🟩 🟦
> [Is the string a palindrome, considering only alphanumeric characters and ignoring
> case?](https://leetcode.com/problems/valid-palindrome/)

That clause — **"only alphanumeric … ignoring cases"** — *is* the problem. You skip
non-alphanumeric characters as you converge, rather than pre-cleaning the string
(which costs O(n) space and throws away the point).

```java
boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        while (l < r && !Character.isLetterOrDigit(s.charAt(l))) l++;   // skip junk
        while (l < r && !Character.isLetterOrDigit(s.charAt(r))) r--;
        if (Character.toLowerCase(s.charAt(l)) != Character.toLowerCase(s.charAt(r)))
            return false;
        l++; r--;
    }
    return true;
}
```

> [!TIP]
> **The inner `while`s need `l < r` too.** A string of all punctuation (`",.,"`) would
> run `l` off the end without it. Guard the outer and inner loops with the same
> condition — that's the habit to build.

---

## A5 — 3Sum & k-Sum &nbsp; 🔴 own cold

The most-asked problem in the whole family. It's A1 with an outer loop — the pointer
logic is identical. **The dedup is the real work,** and the statement tells you so.

### LC 15 — 3Sum &nbsp; 🟩 🟦
> [Return all unique triplets that sum to zero.](https://leetcode.com/problems/3sum/)

The line that defines the difficulty: **"must not contain duplicate triplets."**
Without it, easy. With it, clean dedup is 80% of the problem.

Plan: **sort**, then fix the leftmost element `i` and run sorted-two-sum on the rest
for `target = -nums[i]`.

```java
List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);                                  // sorting licenses the walk
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < nums.length - 2; i++) {
        if (nums[i] > 0) break;                         // sorted: 3 positives can't hit 0
        if (i > 0 && nums[i] == nums[i - 1]) continue;  // dedup the ANCHOR
        int l = i + 1, r = nums.length - 1, need = -nums[i];
        while (l < r) {
            int sum = nums[l] + nums[r];
            if (sum < need)      l++;
            else if (sum > need) r--;
            else {
                res.add(Arrays.asList(nums[i], nums[l], nums[r]));
                while (l < r && nums[l] == nums[l + 1]) l++;   // dedup the PAIR (left)
                while (l < r && nums[r] == nums[r - 1]) r--;   // dedup the PAIR (right)
                l++; r--;
            }
        }
    }
    return res;
}
```

> [!IMPORTANT]
> **Dedup happens in two places, for two reasons.**
> 1. **The anchor** — `if (i > 0 && nums[i] == nums[i-1]) continue;`. Two anchors with
>    the same value generate the same triplets. Note it's `nums[i-1]` (the value you
>    just *finished*), not `nums[i+1]`.
> 2. **The pair** — after recording a triplet, slide `l`/`r` past copies of the values
>    you just used, so the next triplet uses different numbers.
>
> Both are the same "don't re-emit a value you already committed" idea from
> same-direction dedup, one level up.

> [!TIP]
> **Two lines that read as fluency.** `if (nums[i] > 0) break;` — once the anchor is
> positive, three positives can't reach zero, so stop entirely. And sorting first is
> not overhead: it's what makes the elimination legal. Say that if asked why you sort.

### LC 16 — 3Sum Closest
> [Return the triplet sum closest to `target`.](https://leetcode.com/problems/3sum-closest/)

Same skeleton, **no dedup** (you return one number, not a set). Track the closest sum;
move by comparing `sum` to `target` exactly as before.

```java
int threeSumClosest(int[] nums, int target) {
    Arrays.sort(nums);
    int best = nums[0] + nums[1] + nums[2];
    for (int i = 0; i < nums.length - 2; i++) {
        int l = i + 1, r = nums.length - 1;
        while (l < r) {
            int sum = nums[i] + nums[l] + nums[r];
            if (Math.abs(sum - target) < Math.abs(best - target)) best = sum;
            if (sum < target)      l++;
            else if (sum > target) r--;
            else return sum;                 // exact hit — can't do better
        }
    }
    return best;
}
```

> [!NOTE]
> **k-Sum in one sentence, for the follow-up.** 4Sum, 5Sum, … are all "wrap another
> loop, dedup at every level, bottom out in sorted-two-sum." You don't drill them —
> you say that sentence. Each extra loop adds a factor of `n`: 3Sum is O(n²), 4Sum is
> O(n³).

---

## A3 — Container With Most Water &nbsp; 🟡 nice to have

One clean greedy argument. The *reasoning* is the interview, not the code.

### LC 11 — Container With Most Water &nbsp; 🟩 🟦
> [Each value is a vertical line; pick two lines that with the x-axis hold the most
> water. Return the max area.](https://leetcode.com/problems/container-with-most-water/)

"May not slant the container" just means area = width × the **shorter** wall.

```java
int maxArea(int[] h) {
    int l = 0, r = h.length - 1, best = 0;
    while (l < r) {
        best = Math.max(best, Math.min(h[l], h[r]) * (r - l));
        if (h[l] < h[r]) l++;    // move the SHORTER wall
        else             r--;
    }
    return best;
}
```

> [!NOTE]
> **Why moving the shorter wall is safe — elimination, on area.** Area is capped by the
> shorter wall. Say `h[l] < h[r]`. The widest partner `l` will ever have is the current
> `r`; any closer partner means smaller width *and* height still capped at `h[l]`. So no
> pair using `l` can beat what you just recorded. `l` is used up; discard it. Move the
> shorter wall, and only the shorter wall.

**Trap:** when the walls are equal, move exactly one, not both, or you can skip the
optimal pair.

---

## A6 — Dutch National Flag / Sort Colors &nbsp; 🟡 nice to have

Three pointers, one pass. A genuinely different shape (a partition, not
converge-and-compare), but it sweeps from both ends inward.

### LC 75 — Sort Colors
> [Sort an array of 0s, 1s, and 2s (red / white / blue) in
> place.](https://leetcode.com/problems/sort-colors/)

The follow-up is the target: **"one-pass … constant extra space."** The easy answer
(count each color, overwrite) is two passes; they want one.

Three regions grow at once: `[0, lo)` all 0s, `[lo, mid)` all 1s, `(hi, n-1]` all 2s.
`mid` scans; `[mid, hi]` is the unknown middle.

```java
void sortColors(int[] a) {
    int lo = 0, mid = 0, hi = a.length - 1;
    while (mid <= hi) {
        if (a[mid] == 0)      swap(a, lo++, mid++);   // send 0 left, both advance
        else if (a[mid] == 1) mid++;                  // 1 is already home
        else                  swap(a, mid, hi--);     // send 2 right, mid stays
    }
}
```

> [!CAUTION]
> **The one subtlety: after swapping with `hi`, do NOT advance `mid`.** The value that
> came *from* `hi` is unexamined — it could be 0/1/2, so you must look at it next
> iteration. But after swapping with `lo` you *do* advance `mid`, because the value from
> `lo` was already scanned (a 1, or `lo == mid`). Getting this backwards is the classic
> Dutch-flag bug.

---

## A4 — Trapping Rain Water &nbsp; ⚪ awareness

The hardest in the branch. Know the insight and that an O(1)-space two-pointer solution
exists; don't grind it. The prefix-max / DP version is an equally acceptable answer.

### LC 42 — Trapping Rain Water &nbsp; 🟩
> [An elevation map of bar heights; compute how much rain water it
> traps.](https://leetcode.com/problems/trapping-rain-water/)

Key fact: water above position `i` is `min(maxLeft(i), maxRight(i)) − h[i]`.

```java
int trap(int[] h) {
    int l = 0, r = h.length - 1, lMax = 0, rMax = 0, water = 0;
    while (l < r) {
        if (h[l] < h[r]) {                 // left side is the binding constraint
            lMax = Math.max(lMax, h[l]);
            water += lMax - h[l];
            l++;
        } else {
            rMax = Math.max(rMax, h[r]);
            water += rMax - h[r];
            r--;
        }
    }
    return water;
}
```

> [!NOTE]
> **Why it's safe to commit water on the shorter side.** If `h[l] < h[r]`, then
> `rMax ≥ h[r] > h[l]`, so the right wall is guaranteed taller than anything limiting
> the left. The left's water depends only on `lMax` — whatever is between the pointers
> can't change it. Finalize position `l` now and move on. The shorter side always moves,
> mirroring Container With Most Water.

---

## Complexity

| Problem | Time | Space |
|---|---|---|
| 167, 125, 344 | O(n) | O(1) |
| 11, 42, 75 | O(n) | O(1) |
| 15 (3Sum) | O(n²) | O(1) + output |
| 16 (3Sum Closest) | O(n²) | O(1) |
| *k*-Sum | O(n^(k−1)) | O(1) + output |

> [!NOTE]
> **The sort cost in 3Sum.** O(n log n), dominated by the O(n²) two-pointer loops → total
> O(n²). Remarking that you *checked* the sort isn't the bottleneck reads as careful.

---

## Traps

| Trap | Fix |
|---|---|
| Two pointers on an **unsorted** array for two-sum | Sortedness licenses the elimination. Unsorted → hashmap (LC 1) |
| Forgetting to sort before 3Sum | The whole walk is invalid without it |
| Deduping 3Sum with a `Set` of triplets | Works but wasteful; the `nums[i]==nums[i-1]` skip is intended |
| Advancing `mid` after a swap-with-`hi` in Dutch flag | Don't — the incoming value is unexamined |
| Moving both walls in Container | Move exactly the shorter one |
| Off-by-one on 1-indexed returns (LC 167) | Read the index base every time |
| `while (l <= r)` when the answer needs distinct indices | Use `l < r` — a pair needs two different positions |

---

## Recognition — trigger phrases for Branch A

| Phrase in the problem | Pattern |
|---|---|
| "sorted" + "two elements summing to" + "constant extra space" | A1 |
| "palindrome" / "reverse … in place" | A2 |
| "triplets" / "no duplicate triplets" | A5 |
| "quadruplets" / "k numbers summing to" | A5 (k-Sum) |
| "container" / "most water" / "max area" | A3 |
| "0s, 1s, and 2s" / "one pass, constant space" | A6 |
| "elevation map" / "trap water" | A4 |

---

## Practice checklist

The full NeetCode 150 Two Pointers category — all of it is Branch A:

- [ ] 125 · Valid Palindrome · Easy · 🟩 🟦 · **A2**
- [ ] 167 · Two Sum II · Medium · 🟩 · **A1**
- [ ] 15 · 3Sum · Medium · 🟩 🟦 · **A5**
- [ ] 11 · Container With Most Water · Medium · 🟩 🟦 · **A3**
- [ ] 42 · Trapping Rain Water · Hard · 🟩 · **A4**

Worth adding for full pattern coverage (not NC150):

- [ ] 344 · Reverse String · Easy · **A2**
- [ ] 16 · 3Sum Closest · Medium · **A5**
- [ ] 18 · 4Sum · Medium · **A5** (k-Sum — know the reduction, don't grind)
- [ ] 75 · Sort Colors · Medium · **A6**

---

**Next:** [`02-same-direction.md`](./02-same-direction.md) — reader/writer compaction and
the `w ≤ r` invariant.
