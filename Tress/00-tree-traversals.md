# Tree Interview Study Guide (Java)

> A cumulative, interview-focused guide. Built topic by topic.
> Scope is calibrated for **junior / new-grad** rounds at fundamentals-heavy shops.

**Contents**
- [Foundations — How Tree Recursion Actually Works](#foundations--how-tree-recursion-actually-works)
  - [The leap of faith](#the-leap-of-faith)
  - [Worked trace: clone](#worked-trace-clone)
  - [Bottom-up vs top-down](#bottom-up-vs-top-down)
  - [Converting recursive → iterative](#converting-recursive--iterative)
  - [Tree vocabulary — shapes & measurements](#tree-vocabulary--shapes--measurements)
- [Topic 0 — Tree Traversals](#topic-0--tree-traversals)
  - [The node](#the-node)
  - [Mental model: three orders, three engines](#mental-model-three-orders-three-engines)
  - [0.1 Preorder](#01-preorder)
  - [0.2 Inorder](#02-inorder)
  - [0.3 Postorder](#03-postorder)
  - [Decision guide: recursive vs iterative](#decision-guide-recursive-vs-iterative)
  - [Cheat sheet](#cheat-sheet)
- [Coming next](#coming-next)

---

# Foundations — How Tree Recursion Actually Works

Everything in this guide sits on one mechanic. If `clone(node.left)` or
`1 + max(height(node.left), height(node.right))` feels like magic, every pattern built on
it feels like magic too. So read this first.

**Why tree recursion feels different.** The recursion you're used to probably counts *down a
number* (factorial: `n → n-1 → … → 0`). Tree recursion recurses on *structure* — the
"smaller input" isn't a smaller number, it's **a subtree**. Same idea, different shrinking
thing. You can't watch a subtree shrink the way you watch `5,4,3,2,1`, which is exactly why
it trips people up.

## The leap of faith

Read a recursive function as a **promise (a contract)**, not as steps to trace. Example:

> `clone(x)` = "hand me the root of any tree, and I'll hand you back the root of a complete,
> brand-new copy of that whole tree."

*If you believe that promise*, then standing at one node you only do three things:
make one new node, ask the clone-machine to copy your left subtree, ask it to copy your
right subtree. **You do not clone the subtrees yourself — you call `clone` and trust it keeps
its promise.** That trust is the whole skill. The moment you try to trace four levels deep in
your head, you've lost; that is not how to read recursion.

So `copy.left = clone(node.left)` is **not** "go do stuff on the left." It's an expression
that *resolves to a finished object* — a complete copy of the whole left subtree — and
**then** the `=` attaches it. By the time the assignment runs, the right-hand side is already
a built subtree in memory.

**The three questions** — answer these for any tree function, and never trace deeper than one
level:

1. **Contract** — what do I return, for any input? (clone → a copy; height → the height; sum → the sum)
2. **Base case** — what's the answer for the empty tree (`null`)? That's where it stops.
   (clone → `null`; height → `0`; sum → `0`)
3. **Combine** — if a genie gave me the correct answers for my children, how do I build mine?
   (clone → make my node, attach the two returned subtrees; height → `1 + max(left, right)`;
   sum → `node.val + left + right`)

Step 3 — *assume the child calls already work and just combine them* — is the **leap of
faith**. You don't verify the children by tracing into them; you trust the contract, because
you wrote it to hold for every node, children included.

## Worked trace: clone

```java
TreeNode clone(TreeNode node) {
    if (node == null) return null;             // base case
    TreeNode copy = new TreeNode(node.val);    // make ONE node
    copy.left  = clone(node.left);             // attach a copy of the whole left subtree
    copy.right = clone(node.right);            // attach a copy of the whole right subtree
    return copy;                               // hand my finished subtree up
}
```

Trace on a 3-node tree (`1` with children `2`, `3`). Each indent is one deeper call:

```
clone(1)                              ← "copy the whole tree at 1"
│   make copyA = Node(1)
├── clone(2)                          ← copyA.left = clone(node.left)
│   │   make copyB = Node(2)
│   ├── clone(null) → returns null        ← copyB.left
│   ├── clone(null) → returns null        ← copyB.right
│   └── returns copyB   (node 2, done)
│   ...copyA.left is now copyB
├── clone(3)                          ← copyA.right = clone(node.right)
│   │   make copyC = Node(3)
│   ├── clone(null) → null
│   ├── clone(null) → null
│   └── returns copyC   (node 3, done)
│   ...copyA.right is now copyC
└── returns copyA   (node 1, left=copy-of-2, right=copy-of-3)  ← the finished tree
```

Three things to take from the trace:

- **The tree is assembled on the way *up* (as calls return), leaf-first.** The building is in
  the returns, which are invisible in the source — that's the part that confuses people.
- **`clone(null)` is the floor.** Every call passes a smaller tree; "smaller and smaller"
  always reaches `null`, which returns immediately. That's why it terminates.
- **You never held more than one node in your head.** At `clone(1)` you thought only about
  node 1 and trusted the two child-calls. The leap of faith did the rest.

## Bottom-up vs top-down

Both engines walk the whole tree; they differ in **which direction the information a node
needs flows from**. The classifier is *not* "when do you create things" — it's dependency
direction.

- **Bottom-up** — my answer is built **from my children's results** (their `return` values).
  Info flows **up**. *I must wait for my children to finish before I can finish.*
- **Top-down** — my answer/action is set **by what my ancestors passed down** (a parameter).
  Info flows **down**. *I can act the moment I'm called; I don't wait on children.*

The quick test: **who has to go first — my children or my parent?**

```java
// BOTTOM-UP — clone                          // TOP-DOWN — stamp each node's depth
TreeNode clone(TreeNode node){                 void stamp(TreeNode node, int depth){
  if(node==null) return null;                    if(node==null) return;
  TreeNode copy = new TreeNode(node.val);        node.depth = depth;         // act NOW, using
  copy.left  = clone(node.left);   // uses                                   // what parent gave me
  copy.right = clone(node.right);  // child      stamp(node.left,  depth+1); // pass EXTENDED
  return copy;      // sends result UP           stamp(node.right, depth+1); // context DOWN
}                                              }  // no return — nothing flows up
```

**"But clone makes the node first — isn't that top-down?"** No. Allocating the empty shell
early doesn't classify it, because the shell isn't the answer. The node isn't *done* until
the children's returns are attached. Order of statements ≠ direction of dependency.

The two tells, readable straight off the code:

- **Bottom-up** has a **meaningful return value**, and the recursive calls sit on the
  **right-hand side** of an assignment or inside a combine expression — `copy.left =
  clone(...)`, `1 + max(left, right)`, `node.val + l + r`. You consume what comes **up**.
- **Top-down** has an **extra parameter** beyond the node, each call passes a **modified**
  version of it down (`depth + 1`), and it's often `void`. You consume what came **down**.
  (Same shape powers Path Sum: `dfs(node, remainingTarget)`.)

This ties back to the three traversal positions:

- **Top-down acts in _preorder_ position** — before the recursive calls (acts on passed-down
  info immediately).
- **Bottom-up acts in _postorder_ position** — after the recursive calls (must wait for
  children's returns). Clone's real work (`copy.left = …; return copy`) is after the two
  calls → postorder → bottom-up.

> **Depth vs height — the classic gotcha.** These look alike but flow *opposite* ways, which
> is the cleanest example of the two engines:
> - **Depth** = distance from the **root down to the node** (root = 0). Measured from *above*,
>   so a node learns it from its **parent** → **top-down** (`stamp(child, depth+1)`).
> - **Height** = distance from the **node down to its deepest leaf** (leaf = 0). Measured from
>   *below*, so a node learns it from its **children** → **bottom-up** (`1 + max(left, right)`).
>
> The direction isn't a choice — it's forced by which end the quantity is measured from. (And
> *"maximum depth of the tree"* can be done **either** way: bottom-up as the root's returned
> height, or top-down by carrying depth down and maxing at the leaves — same answer, opposite
> directions.)

## Converting recursive → iterative

Don't memorize three iterative templates. There's one principle:

> **Recursion is already using a stack — you just can't see it. The iterative version is you
> holding that same stack in your own hand.**

Calling `f(node.left)` makes the runtime **push** your current spot onto a hidden call stack,
jump into the child, and **pop** back when the child returns. Converting to iterative = doing
that bookkeeping yourself with an explicit `Deque`.

| Recursive (hidden stack) | Iterative (your explicit stack) |
|---|---|
| the invisible **call stack** | your `Deque<TreeNode> st` |
| **making a call** `f(child)` | `st.push(child)` — "handle this later" |
| a call **returning** | `st.pop()` — resume a saved node |
| base case `if (node==null) return;` | `if (node==null) continue;` (or don't push nulls) |
| **where the line sits** (before / between / after the calls) | **when you `process`** relative to push and pop |
| locals kept alive across a call | whatever you store on the stack |
| 💥 stack overflow on a deep tree | no overflow — the Deque is heap-allocated |

**Preorder** maps cleanly — `process` is first in both; the two calls become two pushes:

```java
st.push(root);
while(!st.isEmpty()){
  TreeNode node = st.pop();
  if(node==null) continue;      // base case
  process(node);                // node first
  st.push(node.right);          // push RIGHT first...
  st.push(node.left);           // ...so LEFT pops first
}
```

*Derive* the "push right then left" rule instead of memorizing it: recursion visits **left
then right**; a stack is **LIFO**; to make left pop first I push it **last**. Rule:
**push children in the reverse of the order you want to visit them.**

**Inorder** — the stack holds exactly the nodes the call stack would: *the ancestors you've
descended through but haven't finished with.* `process` waits until the left subtree is done,
same as the `process(node)` line physically sitting after `in(node.left)`:

```java
while(cur != null || !st.isEmpty()){
  while(cur != null){ st.push(cur); cur = cur.left; }  // DIVE = the in(node.left) descent
  cur = st.pop();                                      // a call RETURNING = resume a node
  process(cur);                                        // runs where recursion resumes
  cur = cur.right;                                     // the in(node.right) call
}
```

Proof they're the same stack: pause both at `process(2)` in the 3-node tree — the recursive
call stack holds frames for `1` and `2`; the explicit stack has pushed `1` and `2` and just
popped `2`. Same two nodes.

**Postorder** is the hard one, and the map says *why*: the node is processed only after
**both** children return, so recursion needs to know "am I arriving, back from left, or back
from right?" — it has three distinct code spots for free. A plain stack loses that, so you
add bookkeeping (a `lastVisited` pointer, or the reverse-preorder trick) to recover the
"which return am I at" info. Postorder isn't harder by trick — it's harder because recursion
gives you multiple resume points per node and one stack doesn't.

**So you only hold:** one sentence (*"recursion is a hidden stack; I make it visible"*) plus
two derivable rules (*push in reverse order*; *`process` goes wherever the recursive line sat
relative to the calls*). From those you rebuild all three.

## Tree vocabulary — shapes & measurements

Quick reference for the terms problems hand you as constraints. Precise definitions matter —
"full," "complete," and "perfect" are constantly confused, and a word like "balanced" or
"complete" silently tells you which complexity applies.

### Measurements

- **Depth** of a node — edges from the **root down** to it. Root has depth 0. *Measured from
  above*, so a node learns it from its **parent** → **top-down**.
- **Height** of a node — edges from it **down to its deepest leaf**. A leaf has height 0.
  *Measured from below*, so a node learns it from its **children** → **bottom-up**.
- **Height of the tree** = height of the root = the maximum depth of any node.
- `h` is used throughout this guide for tree height — and it's the `h` in every `O(h)` result.

### Shapes

- **Binary tree** — every node has at most 2 children.
- **Binary search tree (BST)** — binary tree + ordering invariant (see 0.2): entire left
  subtree smaller, entire right subtree larger.
- **Full** (a.k.a. strict / proper) — every node has **0 or 2** children, never exactly 1.
- **Complete** — every level full **except possibly the last**, and the last level packed
  **left-to-right** with no gaps. (The heap shape — lets a heap live in an array.)
- **Perfect** — all internal nodes have 2 children **and** all leaves on the **same level**.
  Height `h` ⇒ exactly `2^(h+1) − 1` nodes. (Perfect ⟹ both complete and full.)
- **Balanced** (height-balanced / AVL sense) — for **every** node, left and right subtree
  heights differ by **at most 1**. This is what guarantees `h = O(log n)`, and what the
  `isBalanced` problem checks.
- **Degenerate / skewed** — one child per node, so it's effectively a linked list. `h = n−1`;
  the worst case for every operation, and the stack-overflow risk.

```
FULL — 0 or 2 children        COMPLETE — last level packed left
      1                             1
     / \                           / \
    2   3     (2 has 0, 3 has 2)  2   3
       / \                       / \  /
      4   5                     4  5 6      (no gap before 6)

PERFECT — leaves all level      SKEWED — a linked list        BALANCED — subtree
      1                           1                           heights differ by ≤ 1
     / \                           \                                1
    2   3   (height 2 →             2                              / \
   / \ / \   2^3−1 = 7 nodes)        \                            2   3
  4 5 6  7                            3                          /
                                                               4
```

### Why it matters

Every complexity in this guide is stated in `h`. The **shape** is what turns `h` into a real
number:
- **balanced / complete / perfect** → `h = O(log n)` → every `O(h)` result becomes `O(log n)`.
- **degenerate / skewed** → `h = O(n)` → the same `O(h)` results degrade to `O(n)`.

So "balanced" or "complete" in a prompt is handing you the `O(log n)` guarantee; "may be very
deep / skewed" is warning you about the `O(n)` worst case — and nudging you toward iterative,
to dodge the recursion-stack overflow.

---

# Topic 0 — Tree Traversals

Traversals are the alphabet: every later pattern is built on one of these. The whole
chapter reduces to a single distinction — **when you touch a node relative to its two
child-recursions.**

## The node

```java
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}
```

## Mental model: three orders, three engines

The three DFS orders differ *only* in where the node is processed. The prefix names the position:

| Order      | Visit sequence      | Root lands | Powers which engine        |
|------------|---------------------|------------|----------------------------|
| **Pre**order  | **node, left, right** | first  | **Top-down DFS** (state flows down) |
| **In**order   | **left, node, right** | middle | **BST family** (sorted order) |
| **Post**order | **left, right, node** | last   | **Bottom-up DFS** (results flow up) |

The fourth traversal, **level-order (BFS)**, visits by distance from the root and uses a
queue — it gets its own section (Topic 3).

**The full-circle insight** (the payoff of learning these slowly): *where `process` sits*
is the entire difference, and each position maps to an engine you learn later.
- Act **before** recursing → info flows **down** → top-down.
- Act **after** recursing → info flows **up** → bottom-up.
- Act **between** → **sorted** on a BST → BST family.

**Reference tree** used throughout:

```
        1
       / \
      2   3
     / \
    4   5
```

- Preorder  (N,L,R): `1, 2, 4, 5, 3`
- Inorder   (L,N,R): `4, 2, 5, 1, 3`
- Postorder (L,R,N): `4, 5, 2, 3, 1`

---

## 0.1 Preorder

**Property:** process a node **before** either child → **node, left, right**.
Consequence that matters: **a parent always appears before all its descendants.** This is
what makes preorder the traversal for *building things top-down*.

### Recursive

```java
void preorder(TreeNode node) {
    if (node == null) return;   // base case
    process(node);              // ROOT FIRST — act before recursing
    preorder(node.left);
    preorder(node.right);
}
```

### Iterative

Use an explicit **stack** (LIFO). To emit **left** before **right**, **push right first,
then left** — push in reverse of the order you want out.

```java
List<Integer> preorderIter(TreeNode root) {
    List<Integer> out = new ArrayList<>();
    if (root == null) return out;
    Deque<TreeNode> st = new ArrayDeque<>();
    st.push(root);
    while (!st.isEmpty()) {
        TreeNode node = st.pop();
        out.add(node.val);                            // process on pop
        if (node.right != null) st.push(node.right);  // RIGHT first...
        if (node.left  != null) st.push(node.left);   // ...so LEFT pops next
    }
    return out;
}
```

**Stack trace** → `1, 2, 4, 5, 3` (top of stack is rightmost):

| step | pop → output | push        | stack after (top →) |
|------|--------------|-------------|---------------------|
| 1    | —            | 1           | `[1]`               |
| 2    | 1            | 3, then 2   | `[3, 2]`            |
| 3    | 2            | 5, then 4   | `[3, 5, 4]`         |
| 4    | 4            | —           | `[3, 5]`            |
| 5    | 5            | —           | `[3]`               |
| 6    | 3            | —           | `[]`                |

### The relocation insight (links to inorder)

A second iterative form dives left like inorder — comparing them shows the whole difference:

```java
Deque<TreeNode> st = new ArrayDeque<>();
TreeNode cur = root;
while (cur != null || !st.isEmpty()) {
    while (cur != null) {
        process(cur);      // ← PREORDER processes on the way DOWN
        st.push(cur);
        cur = cur.left;
    }
    cur = st.pop();
    cur = cur.right;
}
```

Move `process(cur)` from *before the push* to *after the pop* and it becomes **inorder**.
The one-line relocation is the entire distinction between the two.

### Application: clone / deep-copy

You must create a node *before* attaching its children → node-first order.

```java
TreeNode clone(TreeNode node) {
    if (node == null) return null;
    TreeNode copy = new TreeNode(node.val);   // build node FIRST
    copy.left  = clone(node.left);
    copy.right = clone(node.right);
    return copy;
}
```

**Iterative clone** (stack-overflow insurance for deep trees) — carry `{orig, copy}` pairs:

```java
TreeNode cloneIter(TreeNode root) {
    if (root == null) return null;
    TreeNode newRoot = new TreeNode(root.val);
    Deque<TreeNode[]> st = new ArrayDeque<>();
    st.push(new TreeNode[]{root, newRoot});
    while (!st.isEmpty()) {
        TreeNode[] pair = st.pop();
        TreeNode orig = pair[0], copy = pair[1];
        if (orig.left != null) {
            copy.left = new TreeNode(orig.left.val);
            st.push(new TreeNode[]{orig.left, copy.left});
        }
        if (orig.right != null) {
            copy.right = new TreeNode(orig.right.val);
            st.push(new TreeNode[]{orig.right, copy.right});
        }
    }
    return newRoot;
}
```

**Clone with a `random` pointer** (the real follow-up) — plain recursion breaks because a
`random` may point to an uncreated node. Fix: a `Map<orig, copy>`, registered **before**
recursing, so every node is created once and pointers resolve regardless of order.

```java
Map<TreeNode, TreeNode> map = new HashMap<>();
TreeNode clone(TreeNode node) {
    if (node == null) return null;
    if (map.containsKey(node)) return map.get(node);   // already cloned → reuse
    TreeNode copy = new TreeNode(node.val);
    map.put(node, copy);                               // register BEFORE recursing
    copy.left   = clone(node.left);
    copy.right  = clone(node.right);
    copy.random = clone(node.random);
    return copy;
}
```

### Bridge: preorder *is* the shape of top-down DFS

Every top-down problem (Path Sum, Good Nodes — Topic 4) has this skeleton: act at the node,
then recurse with **extended state** passed down through the parameter.

```java
void dfs(TreeNode node, State s) {
    if (node == null) return;
    // use node + s here   ← PREORDER position: act, THEN recurse
    dfs(node.left,  extend(s, node));
    dfs(node.right, extend(s, node));
}
```

Minimal illustration — stamp each node's depth (depth is inherently top-down: a node only
knows its depth if the parent tells it):

```java
void stampDepth(TreeNode node, int depth) {
    if (node == null) return;
    node.depth = depth;                    // ACT at node (preorder position)
    stampDepth(node.left,  depth + 1);     // recurse with EXTENDED state
    stampDepth(node.right, depth + 1);     // state flows DOWN via the parameter
}
```

### Traps

- **Push right-then-left** in the iterative version; reversed pushes reverse the output.
- **Null-check before pushing** (or guard on pop), or `node.val` throws.
- **Stack vs queue is the whole ballgame:** a stack gives preorder; swap in a **queue**
  (FIFO) and the same loop shape becomes **level-order BFS**. Don't blur them.

### Complexity

Derive it live from two questions — interviewers listen for the reasoning, not the result.

**Time — O(n).** *How many nodes do I visit, and how much work per node?* Each node is pushed
and popped exactly once (2n stack ops) and processed once — all O(1) — so `n × O(1) = O(n)`.
The "O(1) per node" half is load-bearing: call an O(n) helper at every node (e.g. recomputing
height inside a check) and it becomes `n × O(n) = O(n²)`. Linear holds only because no node is
revisited.

**Space — O(h), h = height.** *What's the most I hold at once?* Not all n nodes — only the
current **root-to-node chain** (the ancestors of where you are) sits on the stack, at most `h`
long. So space depends on **shape, not size**:
- **balanced** → `h ≈ log n` → **O(log n)**
- **skewed** (a stick) → `h = n` → **O(n)**

**Why iterative is "safer" on deep trees.** Both forms are O(h) in big-O, but the *recursive*
chain lives on the **call stack** — a small fixed resource (a few thousand frames in Java), so
a skewed ~10⁵-node tree overflows it (`StackOverflowError`). The *iterative* chain lives in a
heap-allocated `Deque` with far more room, so it survives. Same big-O, different real-world
ceiling — *"the tree may be very deep"* is the cue to go iterative.

> **Saying it in an interview:** state the derivation, then *volunteer the shape caveat* —
> "Time O(n), each node visited once with constant work. Space O(h) for the stack — O(log n)
> balanced, O(n) worst case if skewed." Offering balanced-vs-skewed unprompted signals you
> understand *size vs shape*, not just a memorized "O(h)."

---

## 0.2 Inorder

**Property:** process a node **between** its children → **left, node, right**.
The consequence that makes inorder matter:

> On a **BST**, inorder visits values in **ascending sorted** order.

> **What makes a tree a BST?** For *every* node, all values in its **entire left subtree** are
> smaller and all values in its **entire right subtree** are larger (no duplicates, by
> convention). "Entire" is the catch — a node must beat *all* its ancestors, not just its two
> immediate children. This tree looks locally fine but is **not** a BST:
>
> ```
>      5
>     / \
>    3   8     3<5, 8>5, 2<8, 9>8 all look valid...
>       / \
>      2   9   ...but 2 is in 5's RIGHT subtree, so it must be > 5. It isn't → NOT a BST.
> ```
>
> **Equivalent definition:** a binary tree is a BST **iff its inorder traversal is strictly
> increasing** — the same fact as the line above, and the clean way to validate one. (Fuller
> treatment comes in the BST family section.)

Why (one line): the left subtree is all smaller, the right all larger. Inorder drains the
left (smaller) → emits the node → drains the right (larger). Recurse and the whole stream is
sorted. It *falls out* of "left, node, right" meeting the BST property.

```
        5
       / \
      3   8      inorder → 2, 3, 4, 5, 8, 9   (sorted, for free)
     / \   \
    2   4   9
```

### Recursive

```java
void inorder(TreeNode node) {
    if (node == null) return;
    inorder(node.left);      // drain smaller values first
    process(node);           // node in the MIDDLE
    inorder(node.right);     // then larger values
}
```

### Iterative

`process` happens **after the pop**, not on the way down. The stack holds ancestors you've
gone left through but not yet emitted.

```java
List<Integer> inorderIter(TreeNode root) {
    List<Integer> out = new ArrayList<>();
    Deque<TreeNode> st = new ArrayDeque<>();
    TreeNode cur = root;
    while (cur != null || !st.isEmpty()) {
        while (cur != null) {     // 1. dive: push every left node
            st.push(cur);
            cur = cur.left;
        }
        cur = st.pop();           // 2. deepest unvisited node
        out.add(cur.val);         // 3. PROCESS here (after left is done)
        cur = cur.right;          // 4. now handle its right subtree
    }
    return out;
}
```

**Why the loop is correct** (a common point of confusion): the outer condition is an **OR**,
and `cur` starts as `root` (non-null). The stack begins empty, but the first dive fills it.
From then on, whenever `cur` goes null the non-empty stack keeps the loop alive; whenever the
stack empties, a non-null `cur` (a right subtree just entered) keeps it alive. It ends only
when **both** are exhausted — exactly when every node is processed. Written with
`while (!st.isEmpty())` alone it would exit immediately on the empty start; the OR + the
`root` seed are what make it work.

**Stack trace** → `4, 2, 5, 1, 3`:

| step | action                          | output      | stack (top →) | cur  |
|------|---------------------------------|-------------|---------------|------|
| 1    | dive from 1                     | —           | `[1, 2, 4]`   | null |
| 2    | pop 4, emit, right(null)        | `4`         | `[1, 2]`      | null |
| 3    | pop 2, emit, right → 5          | `4,2`       | `[1]`         | 5    |
| 4    | dive from 5                     | `4,2`       | `[1, 5]`      | null |
| 5    | pop 5, emit, right(null)        | `4,2,5`     | `[1]`         | null |
| 6    | pop 1, emit, right → 3          | `4,2,5,1`   | `[]`          | 3    |
| 7    | dive from 3                     | `4,2,5,1`   | `[3]`         | null |
| 8    | pop 3, emit, right(null)        | `4,2,5,1,3` | `[]`          | null |

### Payoff: kth smallest in a BST

"Kth smallest in a BST" **is** iterative inorder + a counter + early return. Inorder is
sorted, so the kth node popped is the kth smallest. Stop the instant you hit it — the early
exit is the whole reason to use iterative here.

```java
int kthSmallest(TreeNode root, int k) {
    Deque<TreeNode> st = new ArrayDeque<>();
    TreeNode cur = root;
    while (cur != null || !st.isEmpty()) {
        while (cur != null) { st.push(cur); cur = cur.left; }
        cur = st.pop();
        if (--k == 0) return cur.val;   // ← the only additions: count + early exit
        cur = cur.right;
    }
    return -1;   // k out of range
}
```

- **kth *largest*** → mirror traversal **right, node, left** (dive right first). Reverse
  inorder is descending, so the kth popped is the kth largest.

### Applications (the trigger to recognize)

Any BST problem phrased around **sorted order or neighboring values** is an inorder problem:
- kth smallest / largest
- validate BST (inorder must be strictly increasing — Topic 2)
- BST → sorted array (inorder dump)
- min absolute difference / closest value (closest values are *adjacent* in sorted order —
  track the previous node)
- inorder successor (Topic 2)

### Traps

- **`while` for the left dive, not `if`** — push the entire left spine before popping.
- **Process after the pop, never during the dive** — emitting while diving = preorder again.
- **"Sorted" needs a BST** — inorder on an arbitrary tree is just left-node-right.
- **kth exit timing** — decrement and check *at the pop* (`--k == 0`), before going right.

### Complexity

**Full traversal — O(n) time, O(h) space.** Same reasoning as preorder (see 0.1): every node
is visited once with O(1) work → O(n); the stack only ever holds the current root-to-node
chain → O(h), i.e. O(log n) balanced, O(n) skewed.

**Kth smallest — O(h + k) time, O(h) space.** This is the one worth being able to derive,
because it's *output-sensitive*: it costs what it emits, not the whole tree. The clean
argument — you stop after **k pops**, so count the pushes at that moment. Every node ever
pushed is either already popped (that's `k`) or still on the stack — and the stack only holds
a root-to-node chain, so that's **≤ h**. Total pushes ≤ `k + h`, total pops = `k`, so total
work ≤ `2k + h = O(h + k)`:
- the **`h`** = the initial dive down the left spine to reach the smallest element,
- the **`k`** = emitting k elements after that.

Space is O(h) because the stack never exceeds one root-to-node chain. On a balanced BST this
is **`O(log n + k)`** — much better than dumping all nodes to a sorted array (`O(n)`) when `k`
is small, and no worse than `O(n)` when `k` is large. That early-exit saving is the entire
reason to use the *iterative* inorder here rather than the recursive full walk.

> **Saying it in an interview:** "It's output-sensitive — O(h + k), not O(n) — because I stop
> after k pops, and the stack never holds more than the height. On a balanced tree that's
> O(log n + k)." Naming *output-sensitive* and the push-counting argument is the signal.

---

## 0.3 Postorder

**Property:** process a node **after** both children → **left, right, node**.
Consequence: **a node is processed only after its entire subtree is done**, so both
children's results are already available. This is the property behind "combine children."

### Recursive

```java
void postorder(TreeNode node) {
    if (node == null) return;
    postorder(node.left);     // finish left subtree
    postorder(node.right);    // finish right subtree
    process(node);            // node LAST — children already handled
}
```

Trace → `4, 5, 2, 3, 1` (root is dead last — mirror of preorder).

### Iterative — Method 1: reverse-preorder trick (learn this one)

Postorder is **left, right, node**. Reversed = **node, right, left** = preorder with children
swapped. So: walk preorder-style pushing **left before right**, but **prepend** each value;
prepending reverses the sequence into postorder.

```java
List<Integer> postorderIter(TreeNode root) {
    LinkedList<Integer> out = new LinkedList<>();   // need addFirst
    if (root == null) return out;
    Deque<TreeNode> st = new ArrayDeque<>();
    st.push(root);
    while (!st.isEmpty()) {
        TreeNode node = st.pop();
        out.addFirst(node.val);                       // PREPEND → builds result backwards
        if (node.left  != null) st.push(node.left);   // LEFT first this time...
        if (node.right != null) st.push(node.right);  // ...so RIGHT pops first
    }
    return out;
}
```

Two things flip vs iterative preorder — that's the whole trick: push **left-then-right**
(not right-then-left), and **`addFirst`** instead of `add`.

**Trace** (result built backwards via prepend) → `4, 5, 2, 3, 1`:

| step | pop | `addFirst` → out (front is left) | push       | stack (top →) |
|------|-----|----------------------------------|------------|---------------|
| 1    | 1   | `[1]`                            | 2, then 3  | `[2, 3]`      |
| 2    | 3   | `[3, 1]`                         | —          | `[2]`         |
| 3    | 2   | `[2, 3, 1]`                      | 4, then 5  | `[4, 5]`      |
| 4    | 5   | `[5, 2, 3, 1]`                   | —          | `[4]`         |
| 5    | 4   | `[4, 5, 2, 3, 1]`                | —          | `[]`          |

Pop order was `1,3,2,5,4` (node-right-left preorder); prepending reversed it into postorder.
**This is your fallback if you blank in an interview** — "preorder with two tweaks."

### Iterative — Method 2: true single-pass with `lastVisited` (know it exists)

Produces postorder directly, no reversal — but fiddlier. Peek at the top; only pop/process
once you've returned from its right child (tracked via `lastVisited`).

```java
List<Integer> postorderIter2(TreeNode root) {
    List<Integer> out = new ArrayList<>();
    Deque<TreeNode> st = new ArrayDeque<>();
    TreeNode cur = root, lastVisited = null;
    while (cur != null || !st.isEmpty()) {
        while (cur != null) {          // dive left
            st.push(cur);
            cur = cur.left;
        }
        TreeNode peek = st.peek();
        if (peek.right != null && lastVisited != peek.right) {
            cur = peek.right;          // right subtree not done yet → go right
        } else {
            out.add(peek.val);         // both subtrees done → process
            lastVisited = st.pop();
        }
    }
    return out;
}
```

Carry Method 1; mention Method 2 exists. Only hand-roll Method 2 if forced.

### Applications: "node needs its children's results first"

You've already been using postorder without the name — the **entire bottom-up engine is
postorder position**.
- **Height, diameter, balanced, subtree sum, count** — `left = dfs(l); right = dfs(r);
  combine(node, left, right)`. That `combine` on the last line is postorder.
  **Bottom-up DFS = postorder with a return value.**
- **Deleting / freeing a tree** — free children before the parent or you lose the pointers.
- **Evaluating an expression tree** — a `+` node needs both operand subtrees evaluated first.
- **Prune / "remove subtrees that…"** (Topic 5) — decide based on children's returns, on the
  way back up.

### Traps

- **Method 1's two flips are a pair:** push **left-then-right** *and* **`addFirst`**. One
  without the other = garbage.
- **`addFirst` needs the right type:** `LinkedList` (or a `Deque` with `addFirst`). A plain
  `ArrayList` has no `addFirst` (pre-Java 21); using `add` silently gives reverse-preorder.
- **Don't hand-roll Method 2 unless asked** — Method 1 is less error-prone.
- **Recursive is fine most of the time** — postorder is the *iterative* headache only.

### Complexity

Both methods **O(n)** time (each node pushed/popped once; `addFirst` on `LinkedList` is O(1)).
Method 1 space **O(n)** (output + stack); the stack alone is **O(h)**.

---

## Decision guide: recursive vs iterative

**Default to recursive.** Reach for iterative only when one of these is true:

1. **You can bail early** — e.g. kth smallest stops after `k` pops; iteration lets you
   `return` mid-walk cleanly.
2. **"No recursion" or "the tree can be very deep"** — a deep skewed tree (~10⁵ nodes)
   overflows Java's call stack; the explicit stack survives. This is the main reason to
   carry the iterative versions.
3. **Pause/resume traversal** — e.g. a BST iterator with `next()` needs an explicit stack
   because you stop *between* calls.

None of those → recursive (3 lines, clearer). For interviews: know **preorder + inorder**
iteratively cold (asked often; kth-smallest needs inorder); write everything else recursively;
know the **postorder trick** so you're not stuck.

**Note — don't miswire "kth":** kth smallest in a *static BST* is **inorder**, not a heap.
A heap is for repeatedly grabbing min/max of a *changing* set ("top k", "kth largest in a
stream", "merge k sorted"). If the structure is already ordered, use the order. (Heaps are a
later, non-tree topic.)

---

## Cheat sheet

| Traversal   | Order        | Iterative structure          | Signature use                          | Engine     |
|-------------|--------------|------------------------------|----------------------------------------|------------|
| Preorder    | N, L, R      | stack, push **R then L**     | clone, serialize                       | top-down   |
| Inorder     | L, N, R      | stack, dive-left/pop/go-right| **sorted BST**, kth smallest           | BST family |
| Postorder   | L, R, N      | reverse-preorder + `addFirst`| height/diameter, free tree, eval expr  | bottom-up  |
| Level-order | by depth     | **queue**, freeze `q.size()` | levels, views (Topic 3)                | BFS        |

- All full traversals: **O(n)** time, **O(h)** recursion/stack space.
- **The one distinction:** *when* you process the node — before / between / after its
  children → top-down / BST-sorted / bottom-up.
- Iterative uses a **stack** (LIFO); switching to a **queue** (FIFO) turns it into BFS.

---

# Coming next

- **Topic 2 — BST · inorder family:** validate BST, kth smallest (revisited), LCA-in-BST,
  range sum, sorted-array → BST.
- **Topic 3 — Level-order (BFS):** the queue template, right/left side view, zigzag,
  per-level aggregates, min depth.
- **Topic 4 — Top-down DFS:** Path Sum I / II, sum root-to-leaf numbers, good nodes.
- **Topic 5 — Structural tail:** construct from traversals, serialize / deserialize,
  flatten, merge, prune, distance-K.
- **Bottom-up DFS** (already studied) to be written up: height, diameter, balanced
  (sentinel), same / symmetric, LCA, max path sum.
