# The Night Assembly

**Category:** Reverse Engineering  
**Difficulty:** Insane  

## Flag

```text
ARCTF{2bf2513466ae33b9d245517a592ee3c8fa9a53647d86869c98ad1e766220d9ec}
```

## 1. Challenge Overview

The challenge provides a stripped, statically linked x86-64 ELF binary named `the-night-assembly-ii`.

The binary expects a 317-character Base32 serial, where each character represents a value from 0 to 31.

A valid serial must pass three independent verification layers:

1. **Data-dependent shuffle:** Reorders the serial using a dynamically calculated permutation.
2. **Budgeted vote program:** Validates the first 64 output symbols using a layered state-transition graph and a stack-based virtual machine.
3. **Burrows–Wheeler transform:** Validates the remaining 253 symbols using a wavelet-matrix representation.

Rather than brute-forcing the serial or patching the binary, I reconstructed the validation logic and solved each layer mathematically.

---

## 2. Reconnaissance

The executable is approximately 7 MB and contains a libsodium notice. It is stripped, statically linked, and provides very little feedback for incorrect input.

A wrong serial simply produces:

```text
Rejected
```

The `main` function is located at:

```text
0x401820
```

Before reading the serial, the program assembles an internal data table from 4 KB pages.

Each page contains a 64-byte authentication tag. The tag is checked using one of four 32-byte keys, and only one copy of each page is accepted.

Reimplementing this page-validation mechanism is unnecessary. Instead, we can let the original binary construct the table and extract it using GDB.

### Extracting the internal data table

Set a breakpoint at `0x401906`, after the table has been assembled and the first input line has been read.

Prepare an input file containing 317 `A` characters:

```bash
python3 -c "print('A' * 317)" > a.txt
```

Create a GDB script named `d.gdb`:

```gdb
set pagination off
break *0x401906
run < a.txt
set $b=(unsigned int*)$r14
set $n=*(int*)0x4b6e08
dump binary memory blob.bin $b $b+$n+1024
kill
```

Execute:

```bash
gdb -q -batch -x d.gdb ./the-night-assembly-ii
```

This produces:

```text
blob.bin
```

The extracted header contains four important values:

| Offset | Value | Meaning |
|---|---:|---|
| `b[0]` | 317 | Serial length |
| `b[1]` | 64 | Number of vote layers |
| `b[2]` | 27 | Initial shuffle value `prev` |
| `b[3]` | 315 | Initial shuffle value `last` |

With the internal data available, we can reconstruct the three validation layers.

---

## 3. Layer 1 — Data-Dependent Shuffle

The serial is not processed from left to right.

Instead, the program maintains a list of unused input positions:

```python
perm = list(range(317))
```

At each step, an instruction determines which unused position to select. The selected character becomes the next output symbol, and its position is removed from the list.

The shuffle depends on the previously generated symbol and the previous selected index.

Define:

- `prev`: Previous output symbol.
- `last`: Previous selected index.
- `i`: Current output position.
- `rem = 317 - i`: Number of unused positions.
- `c`: Lower 16 bits of the instruction.
- `m`: Upper 16 bits of the instruction modulo 5.

The selected index is:

\[
r=(v+c)\bmod rem
\]

The addition is performed using 32-bit wrapping arithmetic.

The value of \(v\) depends on \(m\):

| `m` | Formula for `v` |
|---:|---|
| 0 | `prev + last` |
| 1 | `last + 2*prev + i` |
| 2 | `rem + last - 1` |
| 3 | `prev + last + 3*i` |
| 4 | `rem + last - (prev % rem)` |

### Reversing the shuffle

The important observation is that the permutation depends only on symbols already produced.

Therefore, once the correct output stream is known, the shuffle can be simulated forward to reconstruct the original serial.

At each step:

1. Read the instruction.
2. Calculate `m` and `c`.
3. Calculate `v`.
4. Compute the selected index `r`.
5. Remove that position from the unused-position list.
6. Write the current output symbol into the corresponding original position.
7. Update `prev` and `last`.

This completely reverses the shuffle without searching through possible permutations.

---

## 4. Layer 2 — The Budgeted Vote Program

The first 64 output symbols must belong to the range:

```text
0–7
```

Each symbol selects one of eight choices in a layered graph.

The graph contains:

- 64 layers
- 32 states per layer
- 8 possible choices per state

Each edge is represented by a small stack-machine program.

The instructions include operations such as:

- Push
- Multiply
- Subtract
- Store

The instruction operands are obfuscated, and execution order is determined by linked-list pointers.

Each edge returns three values:

```text
(next_state, cost, weight)
```

The cost is between 1 and 5, while the weight is approximately 100,000 to 1,000,000.

### Required conditions

Starting from state `0`, the selected path must satisfy:

1. Final state must be `17`.
2. Total cost must equal exactly `180`.
3. Total weight must equal `10192809`.

The challenge's story gives an important clue:

> Nobody could have passed the motion for less.

This suggests that the required weight is not simply a sum constraint. It is the minimum possible weight among all valid paths using the exact budget.

### Extracting the edge transitions

There are:

\[
64\times32\times8=16384
\]

possible edges.

We can precompute all of them by executing the stack machine once for every edge.

The resulting transition table is stored in `E`.

### Dynamic programming

Define:

\[
F[i][(state,left)]
\]

as the minimum remaining weight required to reach the final state from layer `i`, given the current state and remaining budget.

The base condition is:

\[
F[64][(17,0)]=0
\]

For every earlier layer, try all eight choices:

\[
F[i][(s,b)]
=
\min_c
\left(
weight(i,s,c)+F[i+1][(next,b-cost)]
\right)
\]

Only transitions that preserve a feasible remaining budget are considered.

The final condition is:

\[
F[0][(0,180)]=10192809
\]

Exactly one path achieves this minimum.

### Important observation

A tempting but incorrect approach is to minimize the total cost alone.

The minimum cost is only 64, which is much lower than the required 180.

The cost represents the available budget, while the weight is the quantity being minimized.

This distinction is essential to recovering the correct 64 vote symbols.

---

## 5. Layer 3 — Burrows–Wheeler Transform

The remaining 253 output symbols form a string:

\[
s
\]

The binary sorts all 253 cyclic rotations of this string and extracts the last column.

This is the Burrows–Wheeler Transform (BWT).

However, the resulting column is stored using a fixed index permutation and a wavelet-matrix representation.

### Understanding the wavelet matrix

The binary verifies the transformed column one bit plane at a time over five levels.

Each level contains:

- Run lengths
- A rotation offset
- A starting bit
- The bit position being reconstructed

After each level, entries are stably partitioned into:

```text
zeros followed by ones
```

This is the standard structure of a wavelet matrix.

### Reconstruction process

The column can be reconstructed directly because all five bit planes are specified.

For each level:

1. Decode the run lengths.
2. Reconstruct the bit sequence using the rotation offset.
3. Set the corresponding bit on the current entries.
4. Perform the stable zero/one partition.
5. Continue to the next level.

After all five levels:

1. Undo the fixed index permutation.
2. Recover the BWT last column.
3. Invert the Burrows–Wheeler transform.
4. Use the supplied row corresponding to the rotation starting at position zero.

This recovers the original 253-symbol suffix.

---

## 6. Complete Solver

The following solver reconstructs the vote sequence, reverses the BWT, and finally undoes the data-dependent shuffle.

**Requirements:**

- `blob.bin`
- `the-night-assembly-ii`
- Python 3

Run the script from the directory containing both files.

```python
import struct
import subprocess

d = open('blob.bin', 'rb').read()
b = struct.unpack('<%dI' % (len(d)//4), d)

M = 0xffffffff
n = b[0]
off = b[4+n]
sec = b[n+5:]
s2b = sec[off:]


# Stack machine
def run(pc):
    k = []
    out = [0, 0, 0]

    for _ in range(100000):
        w = sec[0x4006+2*pc]
        nx = sec[0x4007+2*pc]

        op = w & 0x7f
        a = ((w >> 7) - pc) & 0x1ffffff

        pc = nx

        if op == sec[0]:
            k.append(a)

        elif op == sec[1]:
            y = k.pop()
            k[-1] = (k[-1] * y) & M

        elif op == sec[2]:
            y = k.pop()
            k[-1] = (k[-1] - y) & M

        elif op == sec[3]:
            out[a] = k.pop()

        else:
            return out

    raise Exception('loop')


# Precompute all 16,384 edges
E = [
    [
        [
            run(sec[c + (st + 32*i)*8 + 6])
            for c in range(8)
        ]
        for st in range(32)
    ]
    for i in range(64)
]


# Dynamic programming
B = 180

F = [dict() for _ in range(65)]
F[64][(17, 0)] = (0, None)

for i in range(63, -1, -1):
    for st in range(32):
        for left in range(B+1):

            best = None

            for c, (nxt, cost, weight) in enumerate(E[i][st]):

                r = F[i+1].get((nxt, left-cost))

                if r and (
                    best is None or
                    r[0] + weight < best[0]
                ):
                    best = (r[0] + weight, c)

            if best:
                F[i][(st, left)] = best


assert F[0][(0, B)][0] == sec[5]


# Recover the 64 vote symbols
votes = []

st = 0
left = B

for i in range(64):

    c = F[i][(st, left)][1]

    votes.append(c)

    st, left = (
        E[i][st][c][0],
        left - E[i][st][c][1]
    )


# Reconstruct the wavelet matrix
N = 253

pos = list(range(N))
val = [0] * N

for l in range(5):

    sh, rot, e, bit = s2b[254+4*l:258+4*l]

    done = 0
    bits = [0] * N

    while done < N:

        ln = (
            s2b[0x112+2*e] - e % 19
        ) & M

        for j in range(ln):
            bits[(rot+done+j) % N] = bit

        done += ln
        e = s2b[0x113+2*e]
        bit ^= 1

    for p in range(N):
        val[pos[p]] |= bits[p] << sh

    pos = (
        [pos[p] for p in range(N) if not bits[p]]
        +
        [pos[p] for p in range(N) if bits[p]]
    )


# Inverse Burrows-Wheeler transform
idx = s2b[1:254]

L = [0] * N

for k in range(N):
    L[idx[k]] = val[k]

order = sorted(
    range(N),
    key=lambda i: (L[i], i)
)

row = s2b[0]
s = []

for _ in range(N):
    row = order[row]
    s.append(L[row])


# Undo the data-dependent shuffle
out = votes + s

A = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567'

perm = list(range(n))
inp = [None] * n

prev = b[2]
last = b[3]

for i in range(n):

    w = b[4+i]

    c = w & 0xffff
    m = (w >> 16) % 5
    rem = n-i

    v = [
        prev+last,
        last+2*prev+i,
        rem+last-1,
        prev+last+3*i,
        rem+last-prev%rem
    ][m]

    r = ((v+c) & M) % rem

    inp[perm.pop(r)] = A[out[i]]

    prev, last = out[i], r


serial = ''.join(inp)

print(serial)

# Verify against the original binary
result = subprocess.run(
    ['./the-night-assembly-ii'],
    input=serial+'\n',
    capture_output=True,
    text=True
)

print(result.stdout)
```

---

## 7. Result and Verification

The solver reconstructs the following 317-character Base32 serial:

```text
2SFJOUWOHGC3HLQYHBHFCOV3ADZSLHDJEA7CKQGLLEHM6PHBPFSQA7DTKAL26L7BCFJLSHBWGSDVKVT4PD42C5ACGSEGH2XAS4QERADVDPQQCYCKJ4FCNG5BCFCRI4LAY5FNAXIQN3EG73VYBQMOTRQDUBWMSUILGU4GIHJXEIFLBNCTI3JL2BIH3FMQCZ62RCCIYTRBC2FAG2OBQCTCAHGDRW4RE5PQDLEENWQVHIBZNGBJJZTTY6LVLOUEEQPU4QCA33SQ6H62IJK7ESAG5THK2PKJDXADAC5AJVHGBEOR6X6ABC46JLC2CLTWD
```

The reconstructed serial is then submitted to the original, unmodified executable.

The binary accepts it, confirming that all three validation layers have been satisfied.

---

## 8. Final Flag

```text
ARCTF{2bf2513466ae33b9d245517a592ee3c8fa9a53647d86869c98ad1e766220d9ec}
```

---

## 9. Key Takeaways

This challenge combines several interesting reverse-engineering techniques:

- **GDB memory extraction:** Recovering runtime-generated internal data without reimplementing its authentication mechanism.
- **Dynamic permutation reversal:** Reconstructing an input ordering whose selection depends on previously recovered symbols.
- **Custom VM analysis:** Understanding an obfuscated stack machine and extracting its transition behavior.
- **Dynamic programming:** Finding a minimum-weight path under an exact budget and final-state constraint.
- **Wavelet matrices:** Reconstructing bit planes and reversing a compact representation.
- **Burrows–Wheeler inversion:** Recovering the original string from its transformed last column.

The key was to avoid brute force and recognize that each layer exposes enough structure to be solved independently.

Instead of patching the binary, the solver reconstructs the exact accepted input and verifies it against the original executable.
