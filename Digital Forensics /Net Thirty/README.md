# Net Thirty — ARCTF 

**Challenge:** Net Thirty  
**Category:** Forensics
**Platform:** ARCTF 
## Result

```text
ARCTF{c11bdfbc4d9420e4957fa8f8e5e29736efcfe74a8a5c17a63776b6e320407281}
```

> **Note:** The flag has not been submitted, so the scoreboard has not confirmed it.

## Challenge Overview

The objective was to identify every payment across all offices that:

1. Was still `POSTED`.
2. Used a route different from the approved destination at the time of posting.

The resulting records had to be processed through a reconciliation directory and a collection of signed, encrypted filing decisions.

### Investigation Summary

| Stage | Count |
|---|---:|
| Total payments (3 offices × 36 batches × 512) | 55,296 |
| Misrouted at posting time | 2,619 |
| Misrouted and still `POSTED` | 1,286 |
| Filed | 631 |
| Withdrawn | 655 |

## Evidence

| File | Contents |
|---|---|
| `accounts.E01` | NTFS volume containing posting databases, logs, snapshots, and receipt emails |
| `branch.dd` | NTFS volume containing the reconciliation directory and its rotation log |
| `endorsements.db` | SQLite inbox containing 19,920 envelopes |
| `custody.json` | KEK, HMAC index key, and operator public keys |

---

## 1. Recovering the Volumes

The E01 image exports to a bare NTFS volume without a partition table.

The `branch.dd` image has a zeroed primary boot sector, but its NTFS backup boot sector survives at the end of the volume. I restored the boot sector on a copy before recovering live and deleted files.

```bash
ewfexport -t accounts -f raw -u accounts.E01

cp branch.dd branch.fix

dd if=branch.dd of=branch.fix \
   bs=512 skip=327679 count=1 conv=notrunc

tsk_recover -e accounts.raw A
tsk_recover -e branch.fix B
```

This provided access to the posting databases, WAL files, receipt archives, reconciliation shards, and rotation log.

## 2. Recovering Routes at Posting Time

Each office has a posting database containing three relevant tables:

- `payee(id, route, approved)`
- `item(seq, ref, vendor, cents)`
- `batch(id, office, counter)`

The final database state was not useful because the last commit of the failed rotation emptied it.

The required history was preserved in the write-ahead logs:

- **Central:** `history.wal`, identical to the deleted `posting.db-wal`
- **East:** A deleted file renamed to `376a6108133946c79901289b90a7f43e.tmp`
- **West:** `history.wal`

I replayed the WAL one commit at a time to reconstruct the database state for each batch, covering counters `0` through `35`.

```python
def states(wal, db):
    db = bytearray(db)
    off = 32
    pending = {}

    while off + 24 + 4096 <= len(wal):
        page = int.from_bytes(wal[off:off+4], 'big')
        commit = int.from_bytes(wal[off+4:off+8], 'big')

        pending[page] = wal[off+24:off+24+4096]
        off += 24 + 4096

        if commit:
            if len(db) < commit * 4096:
                db += bytes(commit * 4096 - len(db))

            for n, data in pending.items():
                db[(n-1)*4096:n*4096] = data

            db = db[:commit * 4096]

            snapshot = bytearray(db)
            snapshot[18] = snapshot[19] = 1  # Open without a WAL

            yield bytes(snapshot)
            pending = {}
```

An important detail was that payee routes changed between batches.

Therefore, each payment had to be compared against the payee record from its own batch's commit—not against the final database state or a single snapshot.

As an independent check, the 18 snapshots under `Accounting/Previous` (counters `0`, `6`, `12`, `18`, `24`, and `30` for each office) matched the replayed states exactly.

## 3. Determining Payment Status

The 27 receipt emails each contained a ZIP attachment holding `acks.ndjson`.

The acknowledgement records included:

- `run`
- `transaction`
- `event`
- `supersedes`
- `status`

Across all attachments, there were:

- **106,582** acknowledgement lines
- **101,201** unique events
- No conflicting duplicates or forks

To determine a transaction's final status, I identified the terminal event: the event that was not superseded by another event.

The event's arrival order was irrelevant. A transaction was retained only when its terminal event had status `POSTED`.

### The UUID Endianness Trap

The databases stored UUIDs in little-endian byte order.

Using:

```python
uuid.UUID(bytes=x)
```

did not correctly join database transactions to the acknowledgement records.

The correct conversion was:

```python
uuid.UUID(bytes_le=x)
```

This allowed all **55,296 payments** to match their corresponding acknowledgement records.

After combining the posting-time route comparison with terminal payment status, **1,286 payments** remained.

## 4. Recovering Reconciliation Codes

The contract required a reconciliation code from the final authorized revision of the directory.

The `Reconciliation` directory contained 256 JSON shards:

- 64 partitions
- 4 revisions per partition
- Different revisions containing different codes

The `rotation.sqlite` database recorded operations in:

```text
ops(lsn, slot, action, frn, version)
```

Its WAL contained seven commits. The final commit removed the data, so the relevant state was the one after the sixth commit.

That state contained:

- 256 `STAGE` operations
- 256 `ACCEPT` operations
- 192 `VOID` operations

Following the accepted and non-voided revisions left exactly one authorized shard per partition.

The `frn` field identified the NTFS record number, while `version` corresponded to the shard's `id`.

```python
voided = {
    (slot, frn, ver)
    for _, slot, act, frn, ver in ops
    if act == 'VOID'
}

directory = {}

for _, slot, act, frn, ver in ops:
    if act == 'ACCEPT' and (slot, frn, ver) not in voided:
        shard = json.loads(icat('branch.fix', frn))

        assert shard['id'] == ver
        assert shard['partition'] == slot

        directory.update(shard['entries'])

key = sha256(
    f'{batch_uuid}|{item_seq}'.encode()
).hexdigest()

record = f'{base_row}|{directory[key]}'
```

The selected shards contained exactly **1,286 entries**—one for every base row, with none left over.

This provided a strong independent consistency check for the earlier route and payment-status analysis.

## 5. Recovering Filing Decisions

The filing decisions were stored in encrypted envelopes inside `endorsements.db`.

Each envelope required several processing steps.

### 5.1 Decrypting the Envelopes

For each envelope:

1. Unwrap the content key using the KEK and RFC 3394.
2. Decrypt using AES-256-GCM or ChaCha20-Poly1305.
3. Use the header bytes as associated authenticated data.
4. Decompress the resulting JSON using zlib.

### 5.2 Verifying Signatures and Authority

Each signature had to be verified over:

```text
header || 0x00 || payload
```

However, a cryptographically valid signature did not automatically mean that the signer was authorized.

Each decision required:

- A valid control operator.
- A valid review operator.
- Both operators had to be authorized for the envelope's epoch.
- Their `org` had to match the tenant.

There were **4,642 decisions** signed by operators outside their authorized epoch. These could not be treated as authoritative decisions.

### 5.3 Matching Decisions to Records

Each decision's `match` field was calculated as:

```python
HMAC-SHA256(index_key, record)
```

Only decisions matching the reconstructed record were relevant.

### 5.4 Reconstructing Decision Chains

The decisions formed chains using the `prior` field.

A decision could only become effective if:

- It was a root decision (`prior is None`), or
- Its parent was already effective for the same match and had an earlier epoch.

```python
effective = {}

for (match, ident), (p, epoch) in sorted(
    valid.items(),
    key=lambda x: x[1][1]
):
    prior = p['prior']

    if prior is None or (
        (match, prior) in effective
        and effective[match, prior][1] < epoch
    ):
        effective[match, ident] = (p, epoch)

parents = {
    (m, p['prior'])
    for (m, _), (p, _) in effective.items()
    if p['prior']
}

terminal = {
    k: v
    for k, v in effective.items()
    if k not in parents
}
```

This prevented a later decision from being accepted if its chain passed through a rejected parent.

The resulting counts were:

| Decision-chain stage | Count |
|---|---:|
| Unique valid decisions | 10,288 |
| Decisions reachable from a root | 5,144 |
| Records with terminal decisions | 1,286 |
| `file` decisions | 631 |
| `withdraw` decisions | 655 |

Every one of the 1,286 records ended with exactly one terminal decision.

## 6. Generating the Final Report

Only records with a terminal `file` decision were included in the final report.

Each filed record produced one line with the following fields:

```text
office|batch_counter|item_seq|batch_uuid|transaction_uuid|terminal_event_id|route_used|cents|code|id|stamp
```

The report had to be generated deterministically:

1. Sort all lines bytewise.
2. Append a line feed (`LF`) to every line.
3. Encode the complete report as bytes.
4. Calculate SHA-256 over the entire report.
5. Wrap the digest in the required flag format.

```python
lines.sort(key=str.encode)

report = ''.join(
    line + '\n'
    for line in lines
).encode()

print(
    'ARCTF{%s}' %
    hashlib.sha256(report).hexdigest()
)
```

This produced the candidate flag:

```text
ARCTF{c11bdfbc4d9420e4957fa8f8e5e29736efcfe74a8a5c17a63776b6e320407281}
```

**The flag has not yet been submitted, so scoreboard acceptance remains unconfirmed.**

---

## Pitfalls and Lessons Learned

Several details were critical to reaching the correct result.

### 1. Comparing Against the Wrong Route

Using the final database state or a single snapshot would miss route changes between batches.

The approved destination must be recovered from the database state at the exact posting commit.

### 2. UUID Endianness

Using `uuid.UUID(bytes=x)` instead of `uuid.UUID(bytes_le=x)` breaks the transaction-to-acknowledgement join.

### 3. Selecting the Wrong Reconciliation Revision

The newest-looking shard is not necessarily the authorized one.

The accepted and voided operations in the rotation log determine the final authorized revision.

### 4. Reading the Wiped Rotation State

The final WAL commit removes the relevant data.

The required rotation state is the one after the sixth commit, not the final state.

### 5. Confusing Valid Signatures With Valid Authority

A signature may be cryptographically valid while the operator is outside the authorized epoch.

Both cryptographic validity and authorization must be checked.

### 6. Ignoring Decision-Chain Integrity

A later decision must not be accepted when its parent is rejected or otherwise ineffective.

The chain must be reconstructed using valid, reachable decisions.

---

## Final Thoughts

Net Thirty combines filesystem forensics, SQLite WAL reconstruction, event-history analysis, cryptographic verification, authorization checks, and deterministic report generation.

The most important lesson is that **the final state is not always the authoritative state**.

Correctly reconstructing historical database states, payment status, directory revisions, and decision chains was essential to identifying the 631 filed records.

**Final candidate flag:**

```text
ARCTF{c11bdfbc4d9420e4957fa8f8e5e29736efcfe74a8a5c17a63776b6e320407281}
```
