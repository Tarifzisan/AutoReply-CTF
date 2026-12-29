# Cable — CTF Writeup

**Category:&#x20;**&#x4D;obile
**Flag:** `ARCTF{y0u_h4v3_r34d_th3_t4p_3453m_d33p_078082a990d6}`

---

## Challenge Overview

Cable is an Android APK challenge built around a five-stage undersea cable-tapping scenario. Each stage contains a cryptographic weakness that allows us to recover a secret. These secrets are then combined through a native key-derivation function to decrypt the next stage.

The challenge combines:

- Android reverse engineering
- JNI native library analysis
- RSA cryptanalysis
- ECDSA nonce exploitation
- Elliptic Curve Discrete Logarithm Problem (ECDLP)
- Pohlig–Hellman algorithm
- Coppersmith's small-root attack
- AES-256-GCM decryption

The objective is to recover all five secrets and decrypt the final vault to obtain the flag.

## 1. APK Analysis and Extraction

First, I extracted the APK:

```bash
unzip cable.apk -d extracted
```

Important files:

| File                     | Description                                     |
| ------------------------ | ----------------------------------------------- |
| `assets/dive.js`         | Contains stage 1 data and encrypted vault blobs |
| `assets/app.js`          | WebView orchestration                           |
| `assets/ocean.js`        | UI logic                                        |
| `assets/dive.js`         | Challenge data and vault                        |
| `lib/x86_64/libr9.so`    | Native cryptographic implementation             |
| `lib/arm64-v8a/libr9.so` | ARM64 native library                            |

The JavaScript interface communicates with the native library through:

```javascript
R9.z(op, hexBytes)
```

The native function is registered through JNI with the signature:

```c
z(I[B)[B
```

There is no WASM fallback, so the native library is essential.

## 2. Understanding the Key Derivation

Each recovered secret contributes to a running key-derivation chain.

The JavaScript implementation constructs a length-prefixed buffer:

```javascript
const chainKey = secretsHex => {
    const it = [];

    for (const s of secretsHex) {
        const b = unhex(s);
        it.push(Uint8Array.of(b.length), b);
    }

    return z(2, cat(...it));
};
```

The resulting 32-byte key is used for AES-256-GCM decryption.

Each vault entry uses a fixed IV:

```text
cable-lock-1
cable-lock-2
cable-lock-3
cable-lock-4
cable-lock-5
```

Therefore, recovering each secret is necessary before moving to the next stage.

## 3. Reversing the Native Library

Instead of fully reverse-engineering the cryptographic implementation, I decided to execute the original native function directly.

I used radare2 to inspect JNI registration:

```bash
r2 -q -A -c 'pdf @ sym.JNI_OnLoad' libr9.so
```

The analysis revealed that the native function only required four JNI callbacks:

- `GetArrayLength`
- `GetByteArrayRegion`
- `NewByteArray`
- `SetByteArrayRegion`

I created a custom C harness that:

1. Loaded `libr9.so` using `dlopen()`.
2. Retrieved the library's load base using `dlinfo()`.
3. Calculated the runtime address of the native function.
4. Constructed a fake `JNIEnv` function-pointer table.
5. Implemented the required JNI array operations.
6. Called the original native function directly.

The relevant structure:

```c
typedef struct {
    jsize length;
    unsigned char *data;
} FakeArray;
```

The function address was calculated using:

```c
uintptr_t target = base + 0x4ab0;
zfunc_t zfunc = (zfunc_t)target;
```

I first tested operation `3`, which returned the hardcoded landing-module JSON.

Its output matched `DIVE.frames` byte-for-byte, confirming that the harness was working correctly.

After that, operation `2` could reproduce the actual AES-256 key derivation.

This allowed the remaining challenge to be solved using Python.

---

# Stage 1 — Landing

**Vulnerability:** RSA with close prime factors
**Technique:** Fermat Factorization

The first stage provides an RSA public key and ciphertext.

The challenge hints that the two prime factors are extremely close to each other.

This makes Fermat factorization an effective attack.

For:

[
N=pq
]

If (p) and (q) are close, we can find:

[
a=\frac{p+q}{2}
]

[
b=\frac{q-p}{2}
]

Therefore:

[
N=a^2-b^2
]

We search for an integer (a) such that (a^2-N) is a perfect square.

### Exploitation

```python
import gmpy2

a = gmpy2.isqrt(N) + 1

while True:
    b2 = a * a - N
    b = gmpy2.isqrt(b2)

    if b * b == b2:
        p = a - b
        q = a + b
        break

    a += 1
```

The factors were recovered almost immediately.

Using standard RSA decryption, I recovered:

```text
secret1 = 311b25a44de2e1de70340fcf174e8a1fa1ca16bd097b56fd6d27a6b2c2ad5378
```

The first secret was then passed into the native key-derivation function to decrypt `vault[0]`.

This revealed Stage 2.

---

# Stage 2 — Repeater

**Vulnerability:** RSA-CRT signing fault
**Technique:** GCD-based RSA factorization

The second stage provides:

- RSA modulus (N)
- Public exponent (e)
- Message digest (m)
- Faulty signature (s)

The signature was generated using CRT-optimized RSA signing, but one of the two modular exponentiation operations was corrupted.

Consequently, the signature satisfies:

[
s^e \equiv m \pmod p
]

but:

[
s^e \not\equiv m \pmod q
]

This allows us to recover a factor using GCD.

### Exploitation

```python
import gmpy2

diff = (pow(s, e, N) - m) % N

p = gmpy2.gcd(diff, N)
q = N // p
```

The GCD operation immediately revealed a nontrivial factor of the RSA modulus.

After factoring the modulus and performing standard RSA decryption:

```text
secret2 = 38fe1c297b81d9d50c0d9ae7e10298e7e6e3b1aff7072ffba9107fbe5ac41309
```

I combined the first two secrets and derived the next AES key.

Decrypting `vault[1]` revealed Stage 3.

---

# Stage 3 — Splice

**Vulnerability:** ECDSA with affine-related nonces
**Technique:** Algebraic recovery of the private key

The third stage uses ECDSA over secp256k1.

It provides:

- Public key (Q=dG)
- Two signed messages
- Two ECDSA signatures
- Two parameters (a) and (b)

The vulnerability is that consecutive signing nonces satisfy:

[
k_1=ak_0+b \pmod n
]

Instead of generating independent cryptographically secure nonces, the signer uses an affine relationship.

From ECDSA:

[
sk \equiv z+rd \pmod n
]

Therefore:

[
k=s^{-1}(z+rd)\pmod n
]

For the two signatures:

[
k_0=s_0^{-1}(z_0+r_0d)
]

[
k_1=s_1^{-1}(z_1+r_1d)
]

Substituting into the nonce relationship:

a s_0^{-1}(z_0+r_0d)+b
]

Rearranging gives a direct solution for the private key.

Let:

[
A=s_1^{-1}\pmod n
]

[
B=s_0^{-1}\pmod n
]

Then:

[
d=
\frac{aBz_0+b-z_1A}
{r_1A-aBr_0}
\pmod n
]

### Exploitation

```python
A = pow(s1, -1, n)
B = pow(s0, -1, n)

num = (a * B * z0 + b - z1 * A) % n
den = (r1 * A - a * B * r0) % n

d = (num * pow(den, -1, n)) % n
```

I verified the recovered private key by checking whether:

[
dG=Q
]

The verification succeeded.

Recovered secret:

```text
secret3 = b90e7e38bb2cd42b8f6aff9da3d821fcc63880da0625b260881ea18eee496b96
```

Using the first three secrets, I decrypted `vault[2]` and obtained Stage 4.

---

# Stage 4 — Amplifier

**Vulnerability:** Discrete logarithm over a smooth-order elliptic curve
**Technique:** Pohlig–Hellman + Baby-Step Giant-Step

The fourth stage defines an elliptic curve:

[
y^2=x^3+x
]

over a 216-bit prime field.

The prime satisfies:

[
p\equiv3\pmod4
]

This is a supersingular curve with group order:

[
\#E(\mathbb F_p)=p+1
]

The challenge provides:

- Generator (G)
- Public point (Q=xG)
- Curve parameters

The objective is to recover the scalar (x).

### Identifying the weakness

Factoring the group order revealed that it was completely smooth:

[
p+1 =
2^2 \cdot
1517046103 \cdot
1092167093 \cdot
1315184621
]

[
\cdot 1875609199 \cdot
1792371253 \cdot
1823028667 \cdot
1507820231
]

All prime factors are relatively small, making the Pohlig–Hellman algorithm practical.

### Exploitation

The Pohlig–Hellman algorithm reduces the original discrete logarithm problem into smaller discrete logarithm problems over prime-power subgroups.

For every prime-power factor:

1. Calculate the cofactor.
2. Project (G) and (Q) into the corresponding subgroup.
3. Solve the smaller discrete logarithm using Baby-Step Giant-Step.
4. Store the recovered residue.
5. Recombine all residues using the Chinese Remainder Theorem.

```python
for prime, exp in factors.items():
    pe = prime ** exp
    cofactor = order // pe

    Pg = ec_mul(G, cofactor)
    Pq = ec_mul(Q, cofactor)

    k = bsgs(Pg, Pq, pe)

    residues.append(k)
    moduli.append(pe)

x, _ = crt(moduli, residues)

assert ec_mul(G, x) == Q
```

I implemented elliptic-curve point operations directly:

- `ec_add()`
- `ec_mul()`
- `ec_neg()`

The recovered scalar successfully reproduced the public point.

Recovered secret:

```text
secret4 = b9ce6e708b576faf304b3e7fe9613555a743a5eb307f2779ece9a3
```

After deriving the key from the first four secrets, `vault[3]` decrypted successfully.

This revealed the final stage.

---

# Stage 5 — Terminus

**Vulnerability:** RSA with partially known prime factor
**Technique:** Coppersmith's Small-Root Method + LLL

The final stage provides:

- RSA modulus (N)
- Public exponent (e)
- Ciphertext (c)
- High bits of one RSA prime factor

The high 336 bits of a 512-bit prime are known, while the remaining 176 bits are unknown.

We can represent the prime as:

[
p=p\_{\text{hi}}+x
]

where:

[
0\leq x<2^{176}
]

Since (p) divides (N):

[
p\_{\text{hi}}+x\equiv0\pmod p
]

The challenge can therefore be reduced to finding a small root of a polynomial modulo an unknown factor of (N).

Coppersmith's method, combined with lattice reduction using LLL, is suitable for this problem.

### Exploitation

I used:

- `fpylll`
- `cysignals`
- Howgrave-Graham's univariate Coppersmith construction

The polynomial was:

[
f(x)=p\_{\text{hi}}+x
]

The root bound was:

[
X=2^{176}
]

The implementation used:

```python
roots, poly = coppersmith_howgrave_univariate(
    f,
    N,
    beta=0.5,
    m=3,
    t=3,
    X=2**176
)
```

The lattice reduction successfully recovered the unknown low bits.

The complete prime was reconstructed:

```python
p = p_hi + x0
q = N // p

assert N % p == 0
```

With both RSA factors recovered, standard RSA decryption revealed the fifth secret:

```text
secret5 = a45d43d1e18da69d035cc825264f9166de19b6d105faf39fae77858c7a272fa5
```

---

# Final Decryption

At this point, all five secrets had been recovered.

I combined them in their original order:

```text
secret1
secret2
secret3
secret4
secret5
```

The native key-derivation function generated the final AES-256 key.

Decrypting `vault[4]` using AES-256-GCM and IV `cable-lock-5` produced the final payload:

> This is the eastbound terminus. What crosses here is not meant to be read, which is exactly why someone clamped a tap to the cable three thousand metres down, in the dark, where only the sharks go. You found their tap. Now you have read it too.

## Flag

```text
ARCTF{y0u_h4v3_r34d_th3_t4p_3453m_d33p_078082a990d6}
```

---

# Summary of All Five Stages

| Stage     | Vulnerability                     | Technique                      |
| --------- | --------------------------------- | ------------------------------ |
| Landing   | RSA close primes                  | Fermat Factorization           |
| Repeater  | RSA-CRT signing fault             | GCD Factorization              |
| Splice    | Affine-related ECDSA nonces       | Algebraic Private-Key Recovery |
| Amplifier | Smooth elliptic-curve group order | Pohlig–Hellman + BSGS          |
| Terminus  | Partially known RSA prime         | Coppersmith + LLL              |

## Tools and Libraries

**Reverse Engineering**

- radare2
- Custom C JNI harness
- Android APK extraction tools

**Cryptography and Mathematics**

- Python
- gmpy2
- ecdsa
- SymPy
- fpylll
- cysignals

**Cryptographic Techniques**

- Fermat Factorization
- RSA-CRT Fault Attack
- ECDSA Nonce Exploitation
- Pohlig–Hellman
- Baby-Step Giant-Step
- Chinese Remainder Theorem
- Coppersmith's Small-Root Attack
- AES-256-GCM

## Final Thoughts

Cable was a great combination of reverse engineering and applied cryptography.

What made this challenge particularly interesting was the dependency between its five stages. Solving one cryptographic weakness was not enough; every recovered secret was required to derive the key for the next encrypted stage.

My favorite part was the native JNI analysis. Instead of spending time manually reversing the entire cryptographic routine, I built a minimal C harness to execute the original native function and reproduce its behavior.

The challenge demonstrated how seemingly unrelated cryptographic implementation mistakes can be chained together to compromise an entire system.

**Five stages. Five cryptographic weaknesses. One final flag.**

