# Curtain Call — ARCTF Write-up

**Category:** Reverse Engineering  
**Difficulty:** Insane  

## Challenge Overview

The challenge provides a stripped x86-64 Linux binary named `curtain-call-ii`.

The program accepts a 271-character serial using the Base32 alphabet:

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ234567
```

If the serial satisfies all internal validation conditions, the program prints the flag.

The challenge description provides two hints:

- The invoice survived to the last cent.
- The cue sheet is missing.

These hints point toward two major components of the validation logic: a minimum-cost tree reconstruction problem and a constraint-based grid puzzle.

## Flag

```text
ARCTF{c797ff20cb9497fb3c17450d4e09e9a1754d470b6c7a6d0ecf98dde263265d05}
```

## Solution Overview

The validation logic can be divided into four stages:

1. Recover the runtime data table from the binary.
2. Reconstruct the first 127 shuffled values using a minimum-cost binary tree.
3. Recover the remaining 144 values by solving a toroidal nonogram.
4. Reverse the value-dependent shuffle to reconstruct the original serial.

The complete process is:

```text
curtain-call-ii
       |
       v
Runtime table extraction
       |
       v
      blob.bin
       |
       +-------------------------+
       |                         |
       v                         v
 Minimum-cost tree          Toroidal nonogram
   (127 values)               (144 values)
       |                         |
       +------------+------------+
                    |
                    v
             271 shuffled values
                    |
                    v
             Reverse the shuffle
                    |
                    v
              271-char serial
                    |
                    v
             Binary validation
                    |
                    v
                  Flag
```

---

## 1. Dumping the Runtime Data Table

At startup, the binary reconstructs its internal data table from chunks stored inside the executable.

Rather than manually reverse-engineering the table assembly, I used GDB to dump the completed table directly from memory.

The important breakpoint is:

```text
0x4018c7
```

At this point, the table has already been assembled.

The number of 32-bit words is stored at:

```text
0x4b6dd8
```

### GDB commands

```gdb
break *0x4018c7
run < /dev/null

set $p = *(long*)($rsp+8)

dump binary memory blob.bin \
    $p \
    $p+(*(int*)0x4b6dd8)*4

kill
```

Run the commands using:

```bash
gdb -batch -x dump.gdb ./curtain-call-ii
```

This produces:

```text
blob.bin
```

### Table Layout

The extracted table contains:

- Header information.
- 271 shuffle operations.
- Tree data containing 1328 words.
- Grid and line-clue data.

The header provides:

| Field | Value |
|---|---:|
| Input length (`n`) | 271 |
| Tree size (`m`) | 127 |
| Initial shuffle state `a0` | 19 |
| Initial shuffle state `b0` | 41 |

The extracted data is sufficient to reconstruct the serial without reimplementing the program's startup table-generation logic.

---

## 2. Understanding the Value-Dependent Shuffle

The binary does not simply permute the input using a fixed permutation.

Instead, it maintains a list of unused input positions. At every step, the next position depends on the values decoded from previously selected characters.

Let:

- `i` be the current output position.
- `rem = 271 - i` be the number of remaining positions.
- `a` and `b` be the current state values.
- `op` be the operation word for the current step.

The operation selects one of five formulas.

| `(op >> 16) % 5` | Base formula |
|---:|---|
| 0 | `a + b` |
| 1 | `b + 2a + i` |
| 2 | `rem + b - 1` |
| 3 | `a + b + 3i` |
| 4 | `rem + b - (a % rem)` |

The selected position is:

```python
pos = ((op & 0xffff) + base) % rem
```

The character at that position is decoded into a value from 0 to 31.

The state is then updated:

```python
a = v
b = pos
```

The selected position is removed from the unused-position list.

### Why the Shuffle Is Interesting

The position selected at each step depends on previously decoded values.

Therefore, the original input permutation cannot be calculated independently of the shuffled values.

The correct approach is to reconstruct all 271 shuffled values first, then simulate the shuffle forward to determine where each value originated.

---

## 3. Recovering the First 127 Values: The Invoice

The first 127 shuffled values represent a binary tree constructed in preorder.

Each node has:

- One of 48 possible node types.
- A cycle of 8 possible rules.
- A rule-selected value and weight.

Each of the first 127 values, ranging from 0 to 7, selects a rule for a node.

The node traversal order is determined by the extracted table.

### 3.1 Tree Construction

For a selected rule, let `v` be its associated value.

The node is a leaf if:

```python
v % 49 == 48
```

Otherwise, its children have types:

```python
left_type = v % 49
right_type = v // 49
```

The tree is constructed recursively in preorder.

### 3.2 Node Cost

For a node with:

- Rule index `e`
- Choice `s`
- Weight `w`
- Subtree size `size`
- Left subtree size `L`

The cost is:

\[
C =
\left(
(73s + 109t + 971L + 317\,size)
\bmod 919
\right)size-e+w
\]

Here, \(t\) is the node type.

The complete tree must satisfy:

```text
Number of nodes = 127
Total cost      = 8,785,215
```

### 3.3 Dynamic Programming

A dynamic programming approach over `(node_type, subtree_size)` finds the minimum possible cost.

For each possible node type and odd subtree size, the solver considers:

- Every available rule.
- Whether the rule produces a leaf.
- Every valid odd-sized left and right subtree combination.

The minimum-cost state is retained.

The result shows that the required invoice cost is the minimum possible cost:

```text
best[0, 127] = 8,785,215
```

Backtracking through the DP reconstructs the rule choices.

There are no ties, so the resulting tree is unique.

### 3.4 Mapping Tree Choices to Shuffled Values

The tree is traversed in preorder to recover the 127 selected choices.

The table maps each recovered choice into its corresponding shuffled position:

```python
choice = []

def walk(nd, sz):
    _, s, kids, L = best[nd, sz]
    choice.append(s)

    if kids:
        walk(kids[0], L)
        walk(kids[1], sz - 1 - L)

walk(0, m)

first = [0] * m

for k, s in enumerate(choice):
    first[T[1+k]] = s
```

This reconstructs the first 127 shuffled values.

---

## 4. Recovering the Remaining 144 Values: The Cue Sheet

The remaining 144 shuffled values range from 0 to 15.

Each value contributes four bits, most significant bit first.

Therefore:

\[
144 \times 4 = 576 \text{ bits}
\]

These bits represent a 24×24 binary grid.

The extracted table maps the values onto the grid and contains 96 line clues.

### 4.1 Toroidal Nonogram

Each clue specifies:

- A starting cell.
- A horizontal step.
- A vertical step.
- A sequence of run lengths.

A clue describes a walk of 24 cells.

The coordinates wrap around the grid boundaries:

```python
x = (x + dx) % 24
y = (y + dy) % 24
```

This makes the puzzle a **toroidal nonogram**.

One important detail is that runs are counted along the 24-cell walk. The final run does not connect to the initial run, even though the grid itself wraps around.

### 4.2 SAT Encoding

I encoded each clue as a small automaton and used PySAT to solve the resulting Boolean formula.

For each line:

1. Generate the expected binary pattern from the run lengths.
2. Create automaton states for each position in the walk.
3. Encode valid state transitions as SAT clauses.
4. Enforce the final-state condition.
5. Combine all 96 clue constraints.

The automaton prevents invalid transitions and ensures that each line follows its required run-length pattern.

### 4.3 Checking Uniqueness

After finding a satisfying assignment, I added a blocking clause that excludes the recovered grid.

Then I solved the formula again.

```python
assert sat.solve()

model = sat.get_model()

bits = [
    int(model[i] > 0)
    for i in range(576)
]

sat.add_clause([
    -(i+1) if bits[i] else i+1
    for i in range(576)
])

assert not sat.solve()  # unique
```

The second solve is unsatisfiable, confirming that the recovered grid is unique under the encoded constraints.

### 4.4 Recovering the 144 Values

The 576 bits are grouped into 144 groups of four bits.

Each group is interpreted as a binary number, most significant bit first:

```python
second = [
    int(''.join(map(str, bits[4*i:4*i+4])), 2)
    for i in range(144)
]
```

This gives the remaining 144 shuffled values.

---

## 5. Reversing the Shuffle

At this point, both sections have been reconstructed:

```python
out = first + second
```

The complete shuffled output contains 271 values.

The original input can now be recovered by simulating the binary's shuffle algorithm.

Maintain the original list of available input positions:

```python
idx = list(range(n))
serial = [None] * n
```

For each output position:

1. Recalculate the corresponding base formula.
2. Calculate the selected position.
3. Remove that position from the available-index list.
4. Place the reconstructed character at its original input position.
5. Update the shuffle state.

The Base32 alphabet is:

```python
alpha = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567'
```

The reconstructed value is converted back to its corresponding character.

Because the shuffle is value-dependent, this forward simulation is what maps the recovered output values back to the original serial positions.

---

## 6. Complete Solver

### Requirements

- Python 3
- `python-sat`
- `blob.bin`, extracted from the challenge binary
- `curtain-call-ii`, for final validation

Install the SAT solver dependency:

```bash
pip install python-sat
```

### `solve.py`

```python
import struct
from pysat.solvers import Solver

raw = open('blob.bin', 'rb').read()
B = struct.unpack('<%dI' % (len(raw)//4), raw)

n, m, a0, b0 = B[:4]
ops, S = B[4:4+n], B[4+n]
T, G = B[5+n:5+n+S], B[5+n+S:]

# invoice: minimum-cost tree
def rules(nd):
    e = T[128+nd]

    for s in range(8):
        v = T[176+3*e]
        kids = None if v % 49 == 48 else (v % 49, v // 49)

        yield s, e, T[177+3*e], kids
        e = T[178+3*e]


R = [list(rules(i)) for i in range(48)]


def cost(nd, s, e, w, L, sz):
    return (
        (73*s + 109*nd + 971*L + 317*sz) % 919
    ) * sz - e + w


best = {}

for sz in range(1, m+1, 2):
    for nd in range(48):
        c = []

        for s, e, w, kids in R[nd]:
            if kids is None:
                if sz == 1:
                    c.append((cost(nd, s, e, w, 0, 1), s, None, 0))
                continue

            for L in range(1, sz-1, 2):
                l, r = (kids[0], L), (kids[1], sz-1-L)

                if l in best and r in best:
                    c.append((
                        best[l][0] + best[r][0] +
                        cost(nd, s, e, w, L, sz),
                        s, kids, L
                    ))

        if c:
            best[nd, sz] = min(c, key=lambda t: t[0])


assert best[0, m][0] == T[0]

choice = []


def walk(nd, sz):
    _, s, kids, L = best[nd, sz]
    choice.append(s)

    if kids:
        walk(kids[0], L)
        walk(kids[1], sz-1-L)


walk(0, m)

first = [0] * m

for k, s in enumerate(choice):
    first[T[1+k]] = s


# cue sheet: toroidal nonogram
grid, lines = G[:576], G[576:]

top, clauses = 576, []

for li in range(96):
    r = lines[16*li:16*li+16]

    y, x = divmod(r[0], 24)
    cells = []

    for _ in range(24):
        cells.append(grid[y*24+x] + 1)
        x, y = (x+r[1]) % 24, (y+r[2]) % 24

    pat = [0]

    for L in r[4:4+r[3]]:
        pat += [1]*L + [0]

    N = len(pat)

    st = [
        [top + t*N + q + 1 for q in range(N)]
        for t in range(25)
    ]

    top += 25*N

    clauses += [[st[0][0]]] + [[-v] for v in st[0][1:]]

    for t, c in enumerate(cells):
        for q in range(N):
            for bit in (0, 1):
                nxt = []

                if pat[q] == 0 and not bit:
                    nxt = [q]

                elif q+1 < N and pat[q+1] == bit:
                    nxt = [q+1]

                clauses.append(
                    [-st[t][q], -c if bit else c] +
                    [st[t+1][j] for j in nxt]
                )

            for j in range(q+1, N):
                clauses.append([
                    -st[t+1][q],
                    -st[t+1][j]
                ])

    ok = [st[24][N-1]]

    if N > 1 and pat[N-2]:
        ok.append(st[24][N-2])

    clauses.append(ok)


with Solver(name='cd15', bootstrap_with=clauses) as sat:
    assert sat.solve()

    model = sat.get_model()

    bits = [
        int(model[i] > 0)
        for i in range(576)
    ]

    sat.add_clause([
        -(i+1) if bits[i] else i+1
        for i in range(576)
    ])

    assert not sat.solve()  # unique


second = [
    int(''.join(map(str, bits[4*i:4*i+4])), 2)
    for i in range(144)
]


# undo the shuffle
out = first + second

alpha = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567'

idx = list(range(n))
serial = [None] * n

a, b = a0, b0

for i in range(n):
    rem = n - i

    base = [
        a+b,
        b+2*a+i,
        rem+b-1,
        a+b+3*i,
        rem+b-(a % rem)
    ][(ops[i] >> 16) % 5]

    pos = (
        ((ops[i] & 0xffff) + base) & 0xffffffff
    ) % rem

    serial[idx.pop(pos)] = alpha[out[i]]

    a, b = out[i], pos


print(''.join(serial))
```

---

## 7. Reconstructed Serial

Running the solver:

```bash
python3 solve.py > serial.txt
```

produces the 271-character serial:

```text
NAFAAAAPAFENNILOICEEGHAJEAAIENBFDMLPFOCKEEBHKFAMPJOHCBDBECFAAMJGJHFGFECEAAHLLEAMCKAJBFIAEMEACEAFIEEFLKAEPMBHFCCBMLCNAMLCHECEEABNCCCCFFBMBAADPEOACJBHCCBEHGEJJOHDOBNCHMOEIFBEBFNCMFMGJBAAACACEEAGFOBBAEHECPCCPHANCKCLBCEHEMMFIPEEFCHBAACCENECOGMHHCFAKIABEBAIACKEMBBKDECABEAICEM
```

## 8. Final Validation

Submit the recovered serial to the original challenge binary:

```bash
./curtain-call-ii < serial.txt
```

The binary accepts the serial and prints:

```text
ARCTF{c797ff20cb9497fb3c17450d4e09e9a1754d470b6c7a6d0ecf98dde263265d05}
```

## Key Takeaways

- **Runtime extraction:** Dumping an already assembled in-memory table can be much easier than manually reversing its construction.
- **Value-dependent shuffling:** A permutation can depend on the values being permuted, making reconstruction dependent on solving the underlying constraints first.
- **Dynamic programming:** The minimum-cost tree condition turns the invoice hint into a well-defined optimization problem.
- **SAT solving:** Automaton-based SAT encoding is effective for complex line constraints, including toroidal nonograms.
- **Uniqueness verification:** A blocking clause provides a practical way to test whether a SAT solution is unique.
- **End-to-end validation:** The recovered serial must still be checked against the original executable.

## Final Result

```text
ARCTF{c797ff20cb9497fb3c17450d4e09e9a1754d470b6c7a6d0ecf98dde263265d05}
```
