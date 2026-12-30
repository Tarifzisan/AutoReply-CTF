# Second Parent — ARCTF Write-up

**Category:** Forensics  
**Platform:** ARCTF

## Challenge Summary

The rollout was frozen at sequence:

```text
F = 963
```

The investigation required reconstructing the active image for every edge at three historical cutoffs:

- 321
- 642
- 963

For each active image, the deployed files under:

```text
/etc/dispatch/hubs/
```

had to be compared against the approved `hubs/` files in Git.

Every finding then needed a reconciliation code. Finally, only findings whose final authorized filing decision was `file` were included in a deterministically generated report.

The report's SHA-256 hash produced the candidate flag.

## Flag

```text
ARCTF{51c13c7f97fcfcfe7bf37dfe1588b00ab8805722fe60bb82e1b1733847ed416e}
```

> **Note:** This flag was computed from the reconstructed report but has not yet been confirmed on the scoreboard.

## Investigation Overview

| Stage | Result |
|---|---:|
| Rollout cutoffs | 321, 642, 963 |
| Reconciliation cache objects examined | 256 |
| Live cache publications | 64 |
| Reconciliation entries | 4,523 |
| Findings generated | 4,523 |
| Registry deliveries | 70,036 |
| Distinct deliveries | 67,845 |
| Envelopes with both required endorsements | 36,184 |
| Final `file` decisions | 2,277 |

---

## Evidence

| File | Contents |
|---|---|
| `custody.json` | Operator public keys, key-encryption key, and HMAC index key |
| `events.sqlite` | Rollout requests, verdicts, and freeze sequence |
| `source.tar.gz` | Bare Git repository |
| `workspace.E01` | Image of the retired build workstation |
| `registry.log` | Encrypted and signed filing decisions |

---

## 1. Recovering the Workstation's Linux Disk

The workstation image, `workspace.E01`, contains an NTFS volume beginning at offset zero.

The interesting file was:

```text
ext4.vhdx
```

Although this file had been deleted, its NTFS MFT record survived, including its data runs.

A normal directory walk was insufficient because the deleted file was no longer present in the active directory structure.

### 1.1 Recovering the MFT Record

The MFT record was located at disk offset:

```text
89088
```

The recovery process required:

1. Reading the MFT record.
2. Applying the update sequence fixups.
3. Parsing the non-resident `$DATA` attribute.
4. Decoding its data runs.

The data attribute contained sparse runs, which had to be represented as zero-filled regions.

After reconstructing the data stream, it was truncated to its real size:

```text
25,165,824 bytes
```

### 1.2 Reconstructing the VHDX

The recovered file was a VHDX virtual disk.

It was converted to raw by walking its block allocation table.

The VHDX log GUID was zero, so no log replay was necessary.

The resulting raw image was:

```text
ext4.raw
```

### 1.3 Extracting the ext4 Filesystem

The ext4 filesystem was extracted using `debugfs`:

```bash
debugfs -R 'rdump / fs' ext4.raw
```

The recovered filesystem contained several useful sources:

| Location | Contents |
|---|---|
| `/var/log` | Gzipped build logs |
| `/var/lib/buildkit/export` | Build cache objects |
| `/home/james/exports/registry.tar.gz` | OCI registry export |

These artifacts were essential for reconstructing the reconciliation directory and deployed images.

---

## 2. Reconstructing the Rollout State

The next task was to determine which image was active on each edge at each historical cutoff.

The rollout information was stored in `events.sqlite`.

Two important data sources were involved:

- Rollout events
- Request verdicts

### 2.1 Determining the Final Verdict

A request could have multiple attempts.

Its final verdict was the outcome associated with its highest attempt.

```python
for r, a, o in db.execute(
    'select request,attempt,outcome from verdict order by attempt'
):
    final[r] = o
```

This produced a mapping from each request to its final outcome.

### 2.2 Replaying Rollout Events

The rollout events were processed in sequence order.

A request could take effect only when:

1. Its sequence number was not greater than the current cutoff.
2. Its final verdict was `APPLIED`.
3. Its parent matched the edge's currently active request.

```python
for seq, edge, parent, req, image in events:
    if (
        seq <= cut
        and final.get(req) == 'APPLIED'
        and active.get(edge, (None,))[0] == parent
    ):
        active[edge] = (req, image)
```

This reconstructed the active request and image for each edge.

The replay was performed independently at all three cutoffs:

```text
321
642
963
```

The parent check was particularly important: an applied request did not automatically become active if its expected parent was no longer the edge's current request.

---

## 3. Comparing Approved and Deployed Files

Once the active images were reconstructed, the next step was to compare their deployed configuration files against the approved Git versions.

The relevant paths were:

```text
/etc/dispatch/hubs/
```

### 3.1 Applying OCI Image Layers

For each active image:

1. Read its manifest.
2. Apply the image layers in order.
3. Honor `.wh.` whiteout files.
4. Reconstruct the final filesystem state.

Whiteouts are important because an image layer can represent the deletion of a file from a previous layer.

Ignoring them would leave deleted files incorrectly present in the reconstructed image.

### 3.2 Finding the Approval Commit

The image configuration contains:

```text
org.opencontainers.image.revision
```

This identifies a Git revision.

However, the approved version was not the revision itself.

The challenge's approval commit was the **second parent** of that revision.

```python
approval = git(
    'rev-list',
    '--parents',
    '-n1',
    revision
).split()[2]
```

This is the central idea behind the challenge name: **Second Parent**.

Using the image revision directly instead of its second parent would select the wrong source of approved files.

### 3.3 Comparing File Hashes

For every file under `hubs/` at the approval commit:

1. Retrieve its raw Git blob.
2. Calculate its SHA-256 hash.
3. Compare it with the deployed file's SHA-256 hash.
4. Report changed or missing approved files.

If an approved file was missing from the deployed image, its deployed hash was represented by:

```text
-
```

Each finding was represented by:

```text
cutoff|edge|active_request|manifest_digest|approval_commit|filename|approved_sha256|deployed_sha256
```

The comparison produced:

<text weight="semibold" tabularNums>4,523 findings</text>

These rows became the input to the reconciliation stage.

---

## 4. Recovering the Reconciliation Directory

The reconciliation codes were not directly stored in one directory.

They had to be reconstructed from build logs and BuildKit cache objects.

### 4.1 Analyzing Build Logs

The recovered `/var/log` directory contained gzipped build logs.

The relevant events were:

- `start`
- `publish`
- `undo`

A `start` event associated a request with the SHA-256 hash of a cache object.

An important detail was that this hash referred to the cache object's bytes **as stored**, meaning the compressed representation—not the decompressed JSON.

### 4.2 Reconstructing Live Publications

The logs had to be processed across rotations.

All events were sorted by their global log sequence number.

After removing publications that were subsequently undone, the results were:

| Stage | Count |
|---|---:|
| Cache objects examined | 256 |
| Live publications | 64 |
| Reconciliation lanes represented | 64 |

There was exactly one live publication per lane.

### 4.3 Merging the JSON Maps

The 64 surviving cache objects contained JSON maps.

Merging them produced a reconciliation directory with:

```text
4,523 entries
```

Each finding was matched to its reconciliation code using:

```python
key = sha256(
    f'{cutoff}|{edge}|{filename}'.encode()
).hexdigest()

record = '|'.join(row + [directory[key]])
```

All 4,523 findings successfully matched an entry.

This provided a consistency check between the reconstructed rollout findings and the recovered reconciliation directory.

---

## 5. Evaluating the Filing Decisions

The encrypted filing decisions were stored in:

```text
registry.log
```

Despite its name, this was not a conventional text log.

It contained a sequence of JSON envelopes, each preceded by a big-endian unsigned 32-bit length.

### 5.1 Parsing the Registry

The registry contained:

| Metric | Count |
|---|---:|
| Total deliveries | 70,036 |
| Distinct deliveries | 67,845 |
| Envelopes with both required endorsements | 36,184 |

The processing pipeline had to distinguish between successful decryption and an actually authorized filing decision.

### 5.2 Decrypting Each Envelope

For every envelope:

1. Check that its `org` matches the tenant.
2. Unwrap the content key using the custody KEK and RFC 3394.
3. Decrypt using AES-256-GCM or ChaCha20-Poly1305.
4. Use header bytes `A` as associated authenticated data.
5. Decompress the decrypted payload using zlib.

The signature verification message was:

```text
A || 0x00 || B
```

Both required signatures had to be present:

- `control`
- `review`

Each signer also needed a key valid for the relevant epoch.

A successfully decrypted envelope was not automatically authoritative.

### 5.3 Matching Decisions to Findings

For each reconstructed evidence record, the matching identifier was:

```text
HMAC-SHA256(index_key, record)
```

This linked a filing decision to its corresponding reconciliation record.

### 5.4 Validating Decision Chains

Each decision could reference a previous decision through its `prior` field.

A decision counted only if its parent chain reached a root:

```text
prior: null
```

Every link in the chain had to be valid, and epochs had to increase along the chain.

The candidate decisions were processed in epoch order:

```python
for epoch, endorsed, p in sorted(
    candidates,
    key=lambda x: x[0]
):
    if endorsed and (
        p['prior'] is None or
        (
            p['prior'] in valid
            and valid[p['prior']][0] < epoch
        )
    ):
        valid[p['id']] = (epoch, p)
```

This excluded decisions that lacked the required endorsements or depended on an invalid or unavailable parent.

Every record ended with exactly one valid leaf decision.

Of the 4,523 records:

<text weight="semibold" tabularNums>2,277</text> had a final authorized action of `file`.

Only these records were included in the final report.

---

## 6. Generating the Final Report

Each filed record became one line:

```text
evidence_record|id|stamp
```

The final report had to be deterministic.

The required process was:

1. Collect all records whose final authorized action was `file`.
2. Generate the corresponding report line for each record.
3. Sort all lines bytewise.
4. Append an LF (`\n`) to every line.
5. Encode the complete report as bytes.
6. Calculate SHA-256 over the entire report.
7. Wrap the digest in the `ARCTF{...}` format.

The resulting candidate flag was:

```text
ARCTF{51c13c7f97fcfcfe7bf37dfe1588b00ab8805722fe60bb82e1b1733847ed416e}
```

**Scoreboard confirmation is still pending.**

---

## Pitfalls and Lessons Learned

### 1. Deleted Virtual Disk Recovery

A normal filesystem directory walk cannot recover a deleted VHDX file.

The surviving MFT record and its data runs were required to reconstruct the file.

### 2. Selecting the Wrong Approval Commit

The image revision itself was not the approval source.

The correct commit was its second parent:

```python
approval = git(
    'rev-list',
    '--parents',
    '-n1',
    revision
).split()[2]
```

### 3. Hashing the Wrong Cache Representation

The build logs referenced cache objects by the SHA-256 of their stored bytes.

Hashing decompressed JSON instead would produce different values.

### 4. Treating Delivery as Authority

An envelope could be decrypted successfully but still lack:

- The required control signature.
- The required review signature.
- A key authorized for its epoch.
- A valid chain to a root decision.

All of these conditions had to be checked.

### 5. Ignoring Parent Relationships

A rollout request was accepted only when its parent matched the edge's active request.

Similarly, a filing decision was accepted only when its parent chain was valid.

In both cases, reconstructing state required respecting historical relationships rather than simply selecting the latest event.

---

## Final Thoughts

Second Parent combines several forensic techniques:

- NTFS MFT recovery.
- Sparse data-run reconstruction.
- VHDX block allocation recovery.
- ext4 filesystem analysis.
- Rollout event replay.
- OCI image-layer reconstruction.
- Git commit ancestry analysis.
- Build cache and log correlation.
- Authenticated decryption and signature verification.
- HMAC-based evidence matching.
- Decision-chain validation.

The most important lesson is that **historical state and authorization matter just as much as the data itself**.

Recovering the files was only the beginning. The real challenge was determining which image was active, which Git commit represented approval, which reconciliation entries were authoritative, and which filing decisions had a valid authorization chain.

**Candidate flag:**

```text
ARCTF{51c13c7f97fcfcfe7bf37dfe1588b00ab8805722fe60bb82e1b1733847ed416e}
```
