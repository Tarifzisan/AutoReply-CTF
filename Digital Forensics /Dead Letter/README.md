# Dead Letter — CTF Writeup

**Category:** Digital Forensics 
**Platform:** ARCTF


---

## Challenge Overview

Dead Letter is a digital forensics and cryptography challenge involving recovered freight amendments, inconsistent receiving-desk records, encrypted databases, and signed filing decisions.

The objective is to reconstruct the surviving line items for every recipient and work order at acquisition time, then determine which lines were ultimately filed or withdrawn according to the signed custody decisions.

The challenge combines:

- Memory forensics
- Memcached artifact reconstruction
- Email parsing and revision tracking
- SQLite database recovery
- AES-256-GCM decryption
- Ed25519 and ECDSA signature verification
- HMAC-SHA256 matching
- AES key wrapping
- ChaCha20-Poly1305 decryption
- Hash-based report generation

The final flag is the SHA-256 hash of a reconstructed report containing all successfully filed line items.

## Evidence Analysis

The challenge provides several files:

| File | Description |
|---|---|
| `spool.raw` | 1.5 GiB memory image containing memcached email and receipt records |
| `restore.raw` | 1.5 GiB memory image from a later boot containing directory head receipts |
| `messages.bak` | AES-256-GCM encrypted SQLite database |
| `recovery.bin` | 32-byte decryption key |
| `spool.zip` | 182 JSONL shards containing signed and encrypted decisions |
| `custody.json` | Tenant information, KEK, HMAC index key, and operator public keys |
| `Custody-Spec.txt` | Rules governing valid filing decisions |

The base evidence record format is:

```text
recipient|work_order|receipt_id|tip_id|line_id|value|origin_id
```

The reconstruction process requires combining information from multiple independent evidence sources.

---

# 1. Recovering Memcached Items

The first step was analyzing the two raw memory images.

Running `strings` revealed memcached command-line artifacts and `set receipt:...` traffic.

However, network buffers contained incomplete records and deleted keys. Therefore, relying only on extracted strings would not be sufficient.

Instead, I parsed the underlying memcached item structures.

### Understanding the Item Structure

With CAS enabled, the key begins 56 bytes into each item.

The item header contains:

- `nbytes`
- `it_flags`
- `nkey`

These fields help validate candidate records and extract their associated values.

The most important field is `it_flags`.

Two relevant flags are:

```text
ITEM_LINKED  = 1
ITEM_SLABBED = 4
```

A linked item is considered live, while a freed item may retain its old bytes but has the slabbed flag.

This distinction is essential because stale records must not be treated as active evidence.

### Parsing Memcached Items

I used Python's `struct` module to inspect the binary structures:

```python
def items(path):
    d = open(path, 'rb').read()

    for m in re.finditer(
        rb'(?:mail|ack|receipt):[0-9a-f]{32}(?::\d{4})?',
        d
    ):
        o = m.start() - 56

        if o < 0 or o % 8:
            continue

        *_, nb, _ref, fl, _cls, nkey = struct.unpack_from(
            '<QQQIIiHHBB', d, o
        )

        if nkey != len(m[0]) or not 0 < nb < 100000:
            continue

        v = m.end() + 1 + (4 if fl & 256 else 0)

        yield (
            m[0].decode(),
            d[v:v+nb-2],
            bool(fl & 1)
        )
```

This recovered three important key families:

**From `spool.raw`:**

- `mail:<id>:<chunk>` — 1,536 messages stored as 256-byte chunks of compressed data.
- `ack:<receipt_id>` — delivery acknowledgments containing `message_id|desk|status`.

**From `restore.raw`:**

- `receipt:<id>` — directory pointers containing `thread|uuid`.

Recovered acknowledgment records:

- 724 live entries.
- 364 freed entries.
- All acknowledgment statuses were `250`.

Recovered directory records:

- 64 live entries.
- 192 freed entries.

An important distinction was that the two receipt families served different purposes:

- `ack:` records represented delivery receipts.
- `receipt:` records identified directory heads.

---

# 2. Reconstructing Surviving Email Lines

The next step was reconstructing the original freight amendments.

The recovered messages were sent to:

```text
desk@wharf.example
routing@wharf.example
```

Each email contained:

- Work order in the subject.
- `X-Revision` header.
- `In-Reply-To` parent reference.
- A ZIP attachment containing `lines.json`.

The attachment contained changes in the format:

```json
[
  ["LINE-001", "updated value"],
  ["LINE-002", null]
]
```

A `null` value represents the removal of a line.

### Rebuilding the Messages

First, I grouped all message chunks and reconstructed the compressed email data.

```python
chunks = collections.defaultdict(dict)
acks = []

for k, v, linked in items('spool.raw'):
    kind, ident, *n = k.split(':')

    if kind == 'mail':
        chunks[ident][n[0]] = v

    elif kind == 'ack' and linked:
        acks.append((ident, v.decode().split('|')))
```

Then I decompressed and parsed the emails:

```python
P = {}

for mid, c in chunks.items():
    e = email.message_from_bytes(
        zlib.decompress(
            b''.join(c[n] for n in sorted(c))
        )
    )

    z = next(
        p for p in e.walk()
        if p.get_content_type() == 'application/zip'
    )

    blob = io.BytesIO(z.get_payload(decode=True))

    P[mid] = dict(
        wo=re.search(r'WO-\d+', e['Subject'])[0],
        to=e['To'],
        rev=int(e['X-Revision']),
        parent=(e['In-Reply-To'] or '').strip('<>').split('@')[0] or None,
        lines=json.loads(
            zipfile.ZipFile(blob).read('lines.json')
        )
    )
```

### Identifying the Correct Revision

Only live acknowledgment records with status `250` were accepted.

For every recipient and work order combination, I selected the highest receipted revision.

That message became the `tip_id`.

The important detail was that the ancestry chain could cross between the two receiving desks.

Therefore, following only messages belonging to the same recipient would produce an incomplete reconstruction.

I followed every `In-Reply-To` reference back to the root, including messages without surviving receipts.

Then I replayed the changes from oldest to newest.

- A new value creates or updates a line.
- A `null` value removes a line.
- The last message setting a surviving value becomes its `origin_id`.

The reconstruction produced:

```text
128 recipient/work-order pairs
2,477 surviving lines
```

---

# 3. Recovering the Auxiliary Directory

The next evidence source was `messages.bak`.

It was an encrypted SQLite database.

The file structure was:

```text
12-byte nonce | ciphertext | 16-byte authentication tag
```

The encryption algorithm was AES-256-GCM with empty associated data.

The decryption key was available in `recovery.bin`.

### Decrypting the Database

```python
raw = open('messages.bak', 'rb').read()
key = open('recovery.bin', 'rb').read()

open('messages.db', 'wb').write(
    AESGCM(key).decrypt(
        raw[:12],
        raw[12:],
        b''
    )
)
```

After decryption, the SQLite database contained a table:

```text
message(thread, uuid, prior, patch)
```

There were 64 threads.

Each patch contained zlib-compressed JSON mapping SHA-256 hashes to 24-character hexadecimal reconciliation codes.

### Reconstructing the Directory

For every live `receipt:` entry in `restore.raw`:

1. Extract the thread ID and UUID.
2. Locate the corresponding database record.
3. Follow the `prior` references to the root.
4. Reverse the chain to replay patches chronologically.
5. Apply additions and deletions to the directory.

The implementation:

```python
T = {
    (t, u): (
        pr,
        json.loads(zlib.decompress(p))
    )
    for t, u, pr, p in
    sqlite3.connect('messages.db').execute(
        'select * from message'
    )
}

D = {}

for k, v, linked in items('restore.raw'):
    if not (k.startswith('receipt:') and linked):
        continue

    t, u = v.decode().split('|')
    t = int(t)

    chain = []

    while u:
        chain.append(u)
        u = T[t, u][0]

    for u in reversed(chain):
        for h, code in T[t, u][1]:
            if code is None:
                D.pop(h, None)
            else:
                D[h] = code
```

### Matching the Directory Entries

The lookup key was:

\[
H=\operatorname{SHA256}(tip\_id \; || \; line\_id)
\]

The corresponding reconciliation code was appended to each reconstructed evidence record.

All 2,477 surviving lines successfully resolved against the reconstructed directory.

This was an important consistency check: two independent reconstruction processes produced matching counts.

---

# 4. Validating the Signed Filing Decisions

The challenge contained 182 JSONL shards inside `spool.zip`, holding 37,155 distinct signed and encrypted decisions.

However, not every envelope was valid.

According to `Custody-Spec.txt`, an envelope had to satisfy three requirements.

### Requirement 1: Organization Validation

The envelope's organization had to match the configured tenant:

```python
h['org'] == C['tenant']
```

### Requirement 2: Operator Endorsements

Both of the following roles had to endorse the envelope:

- `control`
- `review`

The signatures had to be produced by operators belonging to the header's epoch.

The signed message was:

```text
header || 0x00 || payload
```

Two signature algorithms were supported:

- Ed25519
- ECDSA using P-256 with SHA-256

### Signature Verification

The solver loaded the operator public keys from `custody.json`:

```python
keys = {
    i: (
        o['valid'],
        o['role'],
        load_der_public_key(b64(o['spki']))
    )
    for i, o in C['operators'].items()
}
```

Each endorsement was verified against the exact signed data:

```python
args = (
    ()
    if isinstance(pk, ed25519.Ed25519PublicKey)
    else (ec.ECDSA(hashes.SHA256()),)
)

pk.verify(
    b64(sig),
    A + b'\0' + B,
    *args
)
```

Only envelopes containing both required roles were accepted.

In total:

```text
17,339 envelopes failed the endorsement check.
```

### Requirement 3: Payload Decryption

After validating the organization and endorsements, the solver unwrapped the Data Encryption Key using the configured KEK.

```python
dek = aes_key_unwrap(
    b64(C['kek']),
    b64(h['wrapped'])
)
```

Two authenticated encryption algorithms were supported:

- AES-256-GCM
- ChaCha20-Poly1305

The algorithm was selected from the envelope header:

```python
cls = (
    AESGCM
    if h['alg'] == 'A256GCM'
    else ChaCha20Poly1305
)

p = json.loads(
    zlib.decompress(
        cls(dek).decrypt(
            b64(h['iv']),
            B,
            A
        )
    )
)
```

Only successfully authenticated and decrypted decisions were considered further.

---

# 5. Matching Decisions to Evidence Records

Every evidence record had a corresponding HMAC-SHA256 identifier.

The HMAC was calculated using the index key from `custody.json`.

The formula was:

\[
match=HMAC\text{-}SHA256(index,evidence\_record)
\]

The implementation:

```python
want = {
    hmac.new(
        b64(C['index']),
        e.encode(),
        'sha256'
    ).hexdigest(): e
    for e in evidence
}
```

This created a mapping between valid decision identifiers and reconstructed evidence records.

The decision graph was then built using:

- `id`
- `prior`
- `epoch`
- `action`
- `stamp`

### Validating the Decision Chain

A decision could only become a valid successor if:

1. Its parent was already valid.
2. Its epoch was later than its parent's epoch.

Starting from `prior = null`, the solver reconstructed the valid decision chains.

```python
good = {}

for i, (ep, p) in sorted(
    d.items(),
    key=lambda x: x[1][0]
):
    if (
        p['prior'] is None
        or (
            p['prior'] in good
            and ep > good[p['prior']][0]
        )
    ):
        good[i] = (ep, p)
```

Every line had exactly one root and one final leaf.

The final actions were:

| Final Action | Number of Lines |
|---|---:|
| `file` | 1,199 |
| `withdraw` | 1,278 |
| **Total** | **2,477** |

Only the 1,199 lines ending in `file` were included in the final report.

---

# 6. Generating the Final Report

For each filed line, the report entry was constructed using:

```text
evidence_record|id|stamp
```

The complete report was sorted bytewise.

Each line ended with a newline character (`LF`).

Finally, SHA-256 was calculated over the entire report.

### Implementation

```python
out = []

for match, d in G.items():
    good = {}

    for i, (ep, p) in sorted(
        d.items(),
        key=lambda x: x[1][0]
    ):
        if (
            p['prior'] is None
            or (
                p['prior'] in good
                and ep > good[p['prior']][0]
            )
        ):
            good[i] = (ep, p)

    parents = {
        p['prior']
        for _, p in good.values()
    }

    leaves = [
        p
        for i, (_, p) in good.items()
        if i not in parents
    ]

    assert len(leaves) <= 1

    if leaves and leaves[0]['action'] == 'file':
        out.append(
            f"{want[match]}|"
            f"{leaves[0]['id']}|"
            f"{leaves[0]['stamp']}"
        )

report = ''.join(
    line + '\n'
    for line in sorted(out, key=str.encode)
).encode()

print(
    len(evidence),
    len(out),
    'ARCTF{%s}' % hashlib.sha256(report).hexdigest()
)
```

### Expected Output

```text
2477 1199 ARCTF{2c3e503465bd88f039d1b819be7ffb2525130d0fa431606c446ba4ea13ca6a5c}
```

---

# Final Flag

```text
ARCTF{2c3e503465bd88f039d1b819be7ffb2525130d0fa431606c446ba4ea13ca6a5c}
```

<sub>Note: The flag was reproduced by the solver, but scoreboard acceptance had not yet been confirmed at the time this writeup was written.</sub>

---

# Key Takeaways

1. **Memory forensics:** Always inspect allocator flags before trusting recovered records. Freed memcached items can retain their original contents.

2. **Evidence correlation:** Similar-looking key names do not necessarily represent the same type of evidence. The `ack:` and `receipt:` families served entirely different purposes.

3. **Revision reconstruction:** Email ancestry may cross recipients and receiving desks. Following only one recipient's messages can lead to incomplete results.

4. **Cryptographic validation:** A signed envelope should not be trusted merely because it contains a signature. Organization, operator roles, epoch, signature validity, and authenticated decryption all matter.

5. **Cross-source verification:** Matching all 2,477 reconstructed lines against 2,477 directory entries provided a strong consistency check.

6. **Deterministic reporting:** Sorting bytewise and preserving the exact LF newline format are essential when generating a hash-based final answer.

## Final Thoughts

Dead Letter was an interesting combination of memory forensics, data reconstruction, and applied cryptography.

The most challenging part was not breaking a single encryption algorithm. It was correctly connecting multiple independent evidence sources while distinguishing live records from stale ones.

The challenge demonstrated how memory artifacts, email revision histories, encrypted databases, and cryptographically signed decisions can be combined to reconstruct a complete chain of custody.

**Recover the records. Rebuild the history. Verify the decisions. Reconstruct the truth.**
