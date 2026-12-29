# Parallax Lock 

**Category:** Misc  
**Flag:** `ARCTF{0n3_m4tr1x_t0_4l1gn_th3m_4ll}`

## TL;DR

The challenge provides a Blender scene containing multiple disconnected 3D frames, survey pins, payload meshes, and calibration data.

The objective is to reconstruct the correct global placement of seven frames (`P01`–`P07`) so that every required docking relationship has at least three exactly coincident survey pins.

The solution involves:

1. Enumerating all 48 signed-permutation matrices, including reflections.
2. Generating relative placements using exact integer pin coordinates.
3. Performing global backtracking search to satisfy all 11 docking constraints.
4. Applying the unique solution to the Blender scene.
5. Rendering the assembled payload and verifying its characters against the survey's pixel lattice.

The final flag is:

```text
ARCTF{0n3_m4tr1x_t0_4l1gn_th3m_4ll}
```

---

## 1. Challenge Analysis

The challenge provides four important files:

- `PARALLAX_LOCK.blend` — Blender scene containing parent empties, pin meshes, payload meshes, and cameras.
- `survey.json` — Exact integer pin coordinates and readout calibration.
- `dock-chart.csv` — Eleven required docking relationships.
- `field-trial.json` and `bench-notes.md` — Information about a failed workshop reconstruction.

Each survey pin is represented as a homogeneous column vector:

\[
p=(x,y,z,1)^T
\]

Its world position is:

\[
p_{\text{world}}=Mp
\]

where:

\[
M=
\begin{bmatrix}
R&t\\
0&1
\end{bmatrix}
\]

Here:

- \(R\) is a 3D signed-permutation matrix.
- \(t\) is an integer translation vector.

The legal linear transformations are the 48 signed-permutation matrices. Each row and column contains exactly one `+1` or `-1`, with all other entries equal to zero.

**Important:** Both determinant `+1` and determinant `-1` are legal. Therefore, reflections must also be considered.

The reference frame `P00` is fixed at the identity transformation:

\[
M_{P00}=I
\]

For every required docking edge, at least three distinct pin centres from the two frames must coincide exactly in world coordinates.

The docking graph contains eleven edges:

```text
P00-P01
P00-P02
P01-P03
P02-P03
P03-P04
P04-P05
P05-P06
P06-P07
P07-P01
P02-P05
P04-P07
```

The supplied workshop reconstruction satisfies some local docking relationships but fails the global closure constraints, particularly:

- `P07-P01`
- `P02-P05`
- `P04-P07`

This means independently aligning each frame against one neighbour is insufficient. A globally consistent search is required.

---

## 2. Enumerating Relative Placements

Instead of trying arbitrary translations, we can derive candidate translations mathematically.

For two frames, `A` and `B`, consider a pin \(q\) belonging to `B` and a pin \(a\) belonging to `A`.

For a selected rotation \(R\), the transformed pin from `B` is:

\[
Rq+t
\]

To make it coincide with pin \(a\):

\[
Rq+t=a
\]

Therefore:

\[
\boxed{t=a-Rq}
\]

This gives us a finite set of possible translations.

### Enumeration process

For every pair of frames:

1. Generate all 48 signed-permutation matrices.
2. Rotate every pin belonging to frame `B`.
3. Pair each rotated pin with every pin belonging to frame `A`.
4. Calculate the translation required to align them.
5. Transform all pins of `B` using that rotation and translation.
6. Count exact intersections with the pins of `A`.
7. Keep candidates with at least three coincident pins.

This exhaustive enumeration produces only **18 valid relative placements per directed docking edge**, each with exactly three coincident pins.

### Python implementation

```python
import itertools

# Generate all 48 signed-permutation matrices.
def all_rotations():
    rotations = []

    for perm in itertools.permutations(range(3)):
        for signs in itertools.product((-1, 1), repeat=3):
            rotations.append(
                tuple(
                    tuple(
                        signs[i] if perm[i] == j else 0
                        for j in range(3)
                    )
                    for i in range(3)
                )
            )

    return rotations


def apply_r(R, p):
    return tuple(
        sum(R[i][j] * p[j] for j in range(3))
        for i in range(3)
    )


def candidates_vs(world_a, pins_b):
    """
    Find placements of B relative to A at identity
    with at least three exact pin coincidences.
    """

    result = []

    for R in all_rotations():
        rotated = [
            apply_r(R, q)
            for q in pins_b
        ]

        translations = {
            (
                a[0] - rp[0],
                a[1] - rp[1],
                a[2] - rp[2]
            )
            for rp in rotated
            for a in world_a
        }

        for t in translations:
            moved = {
                (
                    rp[0] + t[0],
                    rp[1] + t[1],
                    rp[2] + t[2]
                )
                for rp in rotated
            }

            if len(moved & world_a) >= 3:
                result.append((R, t))

    return result
```

Because all coordinates are integers, the docking checks use exact set intersections without floating-point tolerances.

---

## 3. Global Backtracking Search

After generating the relative placements, the next step is to find a globally consistent configuration.

We start with:

```text
P00 = Identity
```

Then place the remaining frames in this order:

```text
P00
P01
P02
P03
P04
P05
P06
P07
```

### Candidate composition

Suppose frame `A` already has an absolute placement:

\[
(R_A,t_A)
\]

And a relative candidate for frame `B` is:

\[
(R_{\text{rel}},t_{\text{rel}})
\]

Then the absolute placement of `B` becomes:

\[
R_B=R_A R_{\text{rel}}
\]

\[
t_B=t_A+R_A t_{\text{rel}}
\]

This allows us to reuse locally generated candidates regardless of where the parent frame is positioned globally.

### Search procedure

For every new frame:

1. Generate candidate placements relative to an already placed neighbour.
2. Compose each candidate with the neighbour's absolute transformation.
3. Check all other already placed neighbours.
4. Reject candidates that fail any required docking relationship.
5. Continue recursively with the remaining frames.

The strongest pruning occurs when a frame has multiple already placed neighbours:

- `P03` must dock with both `P01` and `P02`.
- `P05` must dock with both `P04` and `P02`.
- `P07` must dock with `P06`, `P01`, and `P04`.

After checking all eleven docking constraints, exactly **one complete tuple** survives.

---

## 4. Unique Solution

The resulting transformations are:

| Frame | Rotation matrix rows | Translation ticks |
|---|---|---|
| `P00` | `(1,0,0), (0,1,0), (0,0,1)` | `(0,0,0)` |
| `P01` | `(0,0,-1), (0,1,0), (1,0,0)` | `(104,1,-42)` |
| `P02` | `(0,0,-1), (0,-1,0), (-1,0,0)` | `(119,-26,68)` |
| `P03` | `(0,0,1), (1,0,0), (0,1,0)` | `(56,69,-103)` |
| `P04` | `(0,0,-1), (-1,0,0), (0,-1,0)` | `(11,7,-94)` |
| `P05` | `(0,0,-1), (1,0,0), (0,-1,0)` | `(-14,-56,56)` |
| `P06` | `(-1,0,0), (0,0,1), (0,1,0)` | `(-88,104,-50)` |
| `P07` | `(1,0,0), (0,0,-1), (0,-1,0)` | `(26,-45,70)` |

All translations are expressed in integer survey ticks.

### Verification

Every required edge has exactly three coincident survey pins:

| Docking edge | Coincidences |
|---|---:|
| `P00-P01` | 3 |
| `P00-P02` | 3 |
| `P01-P03` | 3 |
| `P02-P03` | 3 |
| `P03-P04` | 3 |
| `P04-P05` | 3 |
| `P05-P06` | 3 |
| `P06-P07` | 3 |
| `P07-P01` | 3 |
| `P02-P05` | 3 |
| `P04-P07` | 3 |

This confirms that the reconstructed configuration satisfies the complete docking graph.

---

## 5. Applying the Solution in Blender

The survey uses integer ticks, while Blender uses its own scene units.

The challenge specifies:

```text
1 survey tick = 0.1 Blender units
```

Therefore:

- Keep the rotation matrix unchanged.
- Divide translation coordinates by 10.
- Leave `P00` at the identity.
- Apply transformations to the parent empties.
- Do not move child meshes independently.
- Do not modify the fixed `READOUT` camera.

### Blender Python code

```python
import bpy
from mathutils import Matrix

# R and t_ticks come from the solved transformation tuple.

M = Matrix((
    (
        R[0][0],
        R[0][1],
        R[0][2],
        t_ticks[0] / 10.0
    ),
    (
        R[1][0],
        R[1][1],
        R[1][2],
        t_ticks[1] / 10.0
    ),
    (
        R[2][0],
        R[2][1],
        R[2][2],
        t_ticks[2] / 10.0
    ),
    (0, 0, 0, 1)
))

bpy.data.objects[frame_name].matrix_world = M
```

Using `matrix_world` directly is important because some valid transformations have determinant `-1`.

Representing every transformation as an ordinary Euler rotation can lose the reflection component.

After applying the transformations to `P01` through `P07`:

1. Update the Blender view layer.
2. Keep the existing `READOUT` camera active.
3. Render the scene.
4. Read the assembled white payload.

The survey-pin collection is excluded from rendering, leaving the payload visible.

---

## 6. Reading the Flag

The rendered payload contains a 35-character dotted-pixel string.

However, the characters are distributed across multiple depths, making the final render a perspective assembly rather than a simple flat image.

The payload meshes contain 411 cubes in total:

| Payload | Cubes |
|---|---:|
| `P01_payload` | 50 |
| `P02_payload` | 69 |
| `P03_payload` | 62 |
| `P04_payload` | 63 |
| `P05_payload` | 66 |
| `P06_payload` | 54 |
| `P07_payload` | 47 |
| **Total** | **411** |

### Reconstructing the pixel lattice

Each cube has eight vertices. After applying the solved parent transformations, calculate the world centre of every cube:

\[
(X,Y,Z)
\]

The `READOUT` camera is positioned at:

\[
(0,0,30)
\]

and looks along the negative Z-axis.

Projecting a cube centre onto the \(Z=0\) plane gives:

\[
X_0=X\frac{30}{30-Z}
\]

\[
Y_0=Y\frac{30}{30-Z}
\]

Next, divide the projected coordinates by the public pixel pitch from `survey.json`:

```text
0.06971153846153846
```

This maps the cube centres onto integer lattice coordinates.

The maximum residual is approximately:

```text
2.6 × 10^-5
```

The resulting lattice spans:

```text
Columns: -104 to 104
Rows:    -3 to 3
```

Therefore, the reconstructed image has dimensions:

```text
209 × 7
```

Segmenting the lattice into glyphs of width 5 with stride 6 produces 35 characters.

### The `1` versus `l` trap

Two glyphs look almost identical when viewed quickly:

```text
digit 1          lowercase l

..#..            .##..
.##..            ..#..
..#..            ..#..
..#..            ..#..
..#..            ..#..
..#..            ..#..
.###.            .###.
```

The distinction matters when reading the leetspeak payload.

The digit `1` appears where the decoded text requires an *i* sound, while lowercase `l` appears where the text requires the letter *l*.

The exact pixel lattice resolves this ambiguity.

Additional checks confirm:

- The slashed character is `0`, not uppercase `O`.
- The descender in `align` is lowercase `g`, not digit `9`.
- The flag body uses lowercase leetspeak.
- The `ARCTF{` prefix remains uppercase.

The decoded body is:

```text
0n3_m4tr1x_t0_4l1gn_th3m_4ll
```

Which reads:

**"one matrix to align them all."**

---

## 7. Final Flag

```text
ARCTF{0n3_m4tr1x_t0_4l1gn_th3m_4ll}
```

---

## 8. Key Takeaways

This challenge combines discrete mathematics, 3D geometry, constraint solving, and visual reconstruction.

The most important lessons:

- Signed-permutation matrices can represent all axis-aligned rotations and reflections.
- Exact integer coordinates make geometric constraint checking reliable.
- Relative transformations can dramatically reduce the search space.
- Backtracking with constraint-based pruning is effective for global reconstruction.
- Blender's `matrix_world` is useful when transformations include reflections.
- A rendered image can be cross-checked mathematically using projection and pixel-lattice reconstruction.

The key insight was to stop treating the frames as independent Blender objects and instead model the entire scene as one global system of transformation constraints.

**One matrix to align them all.**
