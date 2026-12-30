# Apogee Choir — ARCTF 

**Category:** Reverse Engineering  
**Flag:** `ARCTF{61559f2ae31fc179e3797c4d21ab1176b61f4b5f11c3b46c5aa27576b0913842}`

## Challenge Overview

Apogee Choir II is a reverse-engineering challenge involving a static x86-64 ELF binary. The program reads a 191-character serial using the Base32 alphabet (`A–Z2–7`) and prints the flag when the serial is valid.

The provided `NOTICE.txt` contains the libsodium license, hinting that the binary uses libsodium and Ed25519 signature verification.

The serial is not checked directly. Instead, the binary contains an embedded program blob that drives the validation process. Recovering and understanding that blob reveals a multi-stage checker.

The solution consists of four major tasks:

1. Recover the real program blob from signed, decoy-padded records.
2. Reverse the data-dependent serial shuffle.
3. Solve a 64-equation system to recover the first 64 values.
4. Use dynamic programming to recover the remaining 127 values from a tree grammar.

## Step 1 — Recovering the Embedded Blob

The binary contains a data structure with a header describing:

- `C = 49098` words
- `N = 112` records
- A starting record ID
- A key index

After the header, there is a table of 32-byte public keys and an array of fixed-size records. Each record occupies `0x104c` bytes.

The record layout is:

| Field | Size |
|---|---:|
| ID | 4 bytes |
| Next ID | 4 bytes |
| Key index | 4 bytes |
| Payload | 1024 × u32 |
| Signature | 64 bytes |

Multiple records can share the same ID, but only one candidate has a valid Ed25519 signature over the first `0x100c` bytes.

The signing key rotates between records. Each record's key index selects the key used for the next block.

Instead of reproducing the binary's loader logic, I used PyNaCl to verify candidate records and follow the valid chain from the starting ID.

The core verification logic is:

```python
vk = VerifyKey(keytab[32*r15 : 32*r15+32])
vk.verify(m, t)
```

Here, `r15` is the key index, `m` is the signed message, and `t` is the signature.

Only one candidate per ID passes verification. Following the valid `next id` links recovers the complete **49,098-word program blob**.

## Step 2 — Understanding the Blob Layout

The first four words describe the checker:

```text
n  = 191
n1 = 64
x  = 8
y  = 122
```

The next `n` words contain selector entries used by the serial shuffle.

The remaining words contain two sub-programs:

- Stage 1: 64 equations.
- Stage 2: A tree grammar used to validate the remaining 127 values.

This establishes the split between the two parts of the serial:

- First 64 values: each in the range `0–31`.
- Remaining 127 values: each in the range `0–7`.

## Step 3 — Reversing the Serial Shuffle

The input serial is not processed from left to right.

Instead, the checker maintains a list of free positions. At every step, it selects and removes one position using a data-dependent index.

The selection rule is:

```python
rule = (e >> 16) % 5

r8 = [
    v + p,
    p + 2*v + i,
    mm + p - 1,
    v + p + 3*i,
    mm + p - (v % mm)
][rule]

idx = ((e & 0xffff) + r8) % mm
```

Where:

- `e` is the selector entry.
- `v` is the previous value.
- `p` is the previous index.
- `i` is the current iteration.
- `mm` is the number of remaining positions.

The selected index is removed from the free-position list.

Because the calculation depends on previously recovered values, the permutation is data-dependent. The first 64 selected values belong to Stage 1, while the next 127 belong to Stage 2.

Once the values are known, the shuffle can be replayed to reconstruct the original serial positions.

## Step 4 — Stage 1: Recovering 64 Values

Stage 1 operates on 64 unknown values, each in the range `0–31`.

A small virtual machine generates 64 equations. Each equation is a linear combination of ordered-pair terms defined as:

\[
F(a,b)=(v_a+1)^2+3v_b
\]

At first glance, this looks like a nonlinear system because of the squared term.

However, the important observation is that each distinct ordered pair can be treated as an independent unknown.

The system contains 64 distinct ordered pairs and has full rank 64. Therefore, Gaussian elimination over the rationals recovers every \(F(a,b)\) exactly.

For each unordered pair, the two directional equations can then be solved together:

\[
(x+1)^2+3y=F(a,b)
\]

\[
(y+1)^2+3x=F(b,a)
\]

Both values must be in the range `0–31`.

The candidate search is:

```python
s = [
    (x, y)
    for x in range(32)
    for y in range(32)
    if (x+1)**2 + 3*y == F[a,b]
    and (y+1)**2 + 3*x == F[b,a]
]

assert len(s) == 1
```

Each pair has exactly one valid solution, allowing all 64 Stage 1 values to be recovered.

## Step 5 — Stage 2: Solving the 127-Node Tree Grammar

Stage 2 is more complex. It describes a grammar containing 48 node types.

Each node has eight possible productions, selected by a value in the range `0–7`.

A production is either:

- A leaf node.
- A split into two child nodes.

A valid derivation must form a tree containing exactly 127 nodes.

Since every internal node has exactly two children, valid subtree sizes must be odd.

The checker assigns a score to every node:

\[
\left(
\left(
73v+109\cdot node+971\cdot size_{left}
+317\cdot size
\right)\bmod 2^{32}
\right)\bmod 919
\cdot size-e+c
\]

The total score is summed across the tree and compared with the target:

```text
13433106
```

### Why brute force is impractical

The number of valid trees is approximately \(10^{103}\). Enumerating every possible derivation is therefore infeasible.

The key observation is that the target is the **minimum possible score**.

This transforms the problem into a dynamic-programming optimization task.

### Dynamic Programming

Define:

\[
f(node,s)
\]

as the minimum score achievable by a subtree rooted at `node` containing exactly `s` nodes.

For every available production, the node can either be a leaf or split into two smaller subtrees.

The recurrence is:

```python
f(node, s) = min(
    f(l, a) + f(r, s-1-a) + term(...)
    for each valid production (v, e, l, r, c)
    for odd a in range(1, s-1)
)
```

The implementation also tracks how many derivations achieve the minimum score.

Running the dynamic program for both extremes produced:

```text
Minimum score: 13433106
Maximum score: 118690434
```

The challenge's target matches the minimum exactly.

More importantly, **exactly one tree achieves that minimum**.

Therefore, the correct production choice at every node is uniquely determined. Reading those production indices in the pre-order specified by the blob's `Q[k]` ordering recovers the remaining 127 values.

## Step 6 — Reconstructing the Original Serial

At this point, both groups of values are known:

- 64 values recovered through Gaussian elimination.
- 127 values recovered through tree-grammar dynamic programming.

The final step is to replay the data-dependent shuffle in the forward direction.

For each recovered value:

1. Recalculate the selected free position.
2. Place the value at its original serial position.
3. Remove that position from the free-position list.
4. Continue until all 191 positions are reconstructed.

Mapping the resulting values to the Base32 alphabet gives the serial:

```text
AYADAHAGGGGDAHFGMGBAAAMGBFPA4AFG2AAG42K6EAGGGACGAQTGG7UEEAAGTGBEAZGMGJGALGGGWGGBG3NHLVGAANAGABGGAPQVKLAEGAEGBYQHOHAJFVGOAAAGAGDAEGGQS6BYYRBGCZANAZAAEGBYOGGGAAGGHBGXAHGBGNGTVBABGAGGTABYGGAKAAA
```

Running the recovered serial against the original binary confirms the solution:

```bash
./apogee-choir-ii < serial.txt
```

Output:

```text
ARCTF{61559f2ae31fc179e3797c4d21ab1176b61f4b5f11c3b46c5aa27576b0913842}
```

## Final Flag

```text
ARCTF{61559f2ae31fc179e3797c4d21ab1176b61f4b5f11c3b46c5aa27576b0913842}
```

## Key Takeaways

- **Decoy records and rotating keys:** Ed25519 verification can identify the authentic records without fully reproducing the binary's loader logic.
- **Linear algebra hidden inside nonlinear equations:** Treating each ordered-pair expression as an independent unknown turns the first stage into a standard full-rank linear system.
- **Optimization instead of brute force:** The second stage looks like an enormous tree-enumeration problem, but recognizing that the target is the minimum makes dynamic programming practical.
- **Data-dependent permutations:** A shuffle that depends on previously selected values must be reconstructed with the recovered values, not treated as a fixed permutation.

Apogee Choir II was a great example of how reverse engineering, cryptographic verification, linear algebra, and dynamic programming can fit together in one challenge.
