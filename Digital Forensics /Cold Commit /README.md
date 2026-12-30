# Cold Commit — ARCTF Write-up

**Category:** Forensics  
**Platform:** ARCTF

## Challenge Summary

The challenge provides an archive named `coldvault.7z`, containing an ext4 filesystem image:

```text
coldvault.img
Volume label: COLDVAULT
```

Inside the image is a Git repository whose history was supposedly cleaned before release.

The objective is to recover a flag split into four encoded shards. Three shards remain inside Git objects, while the final shard is stored in a deleted file on the filesystem.

The four recovered shards must be decoded and concatenated in order.

## Flag

```text
ARCTF{6c98c61db62024a6f0e86122ab06e9e1}
```

## Investigation Overview

| Shard | Source | Encoding |
|---|---|---|
| 1 | Unreachable pre-release snapshot | Base32 |
| 2 | Orphaned packed Git object | Hex |
| 3 | Purged credential from rewritten history | XOR `0x5A`, then Base64 |
| 4 | Deleted ext4 scratch file | Reverse, then Base64 |

The investigation required two main techniques:

1. Recovering reachable and unreachable Git objects.
2. Recovering deleted filesystem content using `debugfs`.

---

## 1. Extracting the Filesystem Image

First, extract the provided archive:

```bash
7z x coldvault.7z
```

Identify the resulting image:

```bash
file coldvault.img
```

The image contains an ext4 filesystem. It can be inspected using `debugfs` without mounting it or requiring root privileges.

Create a directory and recover the filesystem contents:

```bash
mkdir dump

debugfs -R 'rdump /coldvault dump' coldvault.img
```

Navigate to the recovered Git repository:

```bash
cd dump/coldvault
```

At this point, the repository is available for forensic analysis.

## 2. Git Repository Reconnaissance

The README claims that the Git history was cleaned and that no credentials remain in the current tree.

However, rewriting Git history does not necessarily remove the underlying objects.

Git can retain unreachable commits and blobs, including objects stored inside packfiles.

The recovery documentation at:

```text
docs/RECOVERY.md
```

describes the four shards and their encoding methods.

### Enumerating Git Objects

A normal `git log` only shows commits reachable from the current references.

To inspect all stored objects, including unreachable ones, use:

```bash
git cat-file --batch-all-objects --batch-check
```

Then inspect unreachable objects:

```bash
git fsck --full --unreachable
```

This reveals objects that are no longer referenced by normal branches or tags but still exist in the repository.

The investigation identified three Git-based shards and one deleted filesystem file.

---

## 3. Shard 1 — Detached Pre-release Snapshot

The first shard is stored in an unreachable commit.

The `git fsck` output identifies the commit:

```text
5509aaba
```

Its commit message is:

```text
pre-release snapshot — DO NOT SHIP (rotation drill)
```

This commit was never attached to a branch.

The associated loose blob is:

```text
8adf90ef
```

Inspect and decode it:

```bash
git cat-file -p 8adf90ef | base32 -d
```

Recovered output:

```text
ARCTF{6c98
```

<badge color="success">Shard 1 recovered</badge>

The first shard is:

```text
ARCTF{6c98
```

---

## 4. Shard 2 — Orphaned Packed Git Object

The second shard is stored in an orphaned blob inside a Git packfile.

The repository contains two packfiles. The smaller packfile:

```text
pack-fe5bd717...
```

contains a single blob:

```text
8057e38c
```

The blob contains hexadecimal data.

Inspect it:

```bash
git cat-file -p 8057e38c
```

Decode the hexadecimal content:

```bash
git cat-file -p 8057e38c | xxd -r -p
```

Recovered output:

```text
c61db62024
```

<badge color="success">Shard 2 recovered</badge>

The second shard is:

```text
c61db62024
```

This demonstrates why examining packed objects matters: unreachable data can survive even when the corresponding history is no longer visible through ordinary Git references.

---

## 5. Shard 3 — Purged Credential

The third shard comes from an unreachable commit:

```text
95273e48
```

Its commit message is:

```text
wip: wire remote backend
```

This commit belongs to the rewritten history.

The relevant credential blob is:

```text
be695101
```

Inspect its contents:

```bash
git cat-file -p be695101
```

The relevant line is:

```text
restore_shard_3=O2w8aj9ibGtoaA==
```

The value is encoded using Base64, followed by an XOR operation with key `0x5A`.

### Decoding

First, Base64-decode the value. Then XOR every byte with `0x5A`.

```bash
python3 -c "import base64; print(bytes(c^0x5A for c in base64.b64decode('O2w8aj9ibGtoaA==')).decode())"
```

Recovered output:

```text
a6f0e86122
```

<badge color="success">Shard 3 recovered</badge>

The third shard is:

```text
a6f0e86122
```

This is also a useful security lesson: scrubbing a credential from the visible Git history does not invalidate the leaked credential or guarantee that its contents are unrecoverable.

---

## 6. Shard 4 — Recovering the Deleted File

The final shard is not stored in Git.

It resides in a deleted scratch file on the ext4 volume.

The `debugfs` command `lsdel` lists deleted inodes that may still have recoverable data.

Run:

```bash
debugfs -R 'lsdel' ../../coldvault.img
```

The output identifies one deleted inode:

```text
85
```

Its data block remains intact.

Recover its contents:

```bash
debugfs -R 'cat <85>' ../../coldvault.img
```

Recovered content:

```text
CV4MAGIC::fTFlOWU2MGJh::CV4END
```

The markers identify the encoded section:

```text
fTFlOWU2MGJh
```

The decoding order is:

1. Base64-decode the string.
2. Reverse the decoded result.

Run:

```bash
echo 'fTFlOWU2MGJh' | base64 -d | rev
```

Recovered output:

```text
ab06e9e1}
```

<badge color="success">Shard 4 recovered</badge>

The final shard is:

```text
ab06e9e1}
```

---

## 7. Reconstructing the Flag

All four shards have now been recovered.

Concatenate them in the order specified by the recovery documentation:

| Shard | Recovered content |
|---|---|
| 1 | `ARCTF{6c98` |
| 2 | `c61db62024` |
| 3 | `a6f0e86122` |
| 4 | `ab06e9e1}` |

The reconstructed flag is:

```text
ARCTF{6c98c61db62024a6f0e86122ab06e9e1}
```

## Final Flag

```text
ARCTF{6c98c61db62024a6f0e86122ab06e9e1}
```

---

## Key Takeaways

### 1. Git History Rewriting Does Not Guarantee Data Removal

Removing a commit from visible history does not immediately delete its underlying objects.

Unreachable objects may remain in loose storage or packfiles until they are eventually expired and pruned.

### 2. Always Inspect Unreachable Git Objects

Useful commands include:

```bash
git cat-file --batch-all-objects --batch-check
git fsck --full --unreachable
```

These can reveal commits and blobs that normal `git log` does not show.

### 3. Credential Scrubbing Is Not Credential Rotation

If a credential was committed, rewriting history alone is insufficient.

The exposed credential should also be revoked or rotated.

### 4. Deleted Files May Remain Recoverable

Deleting a file does not guarantee that its underlying filesystem data has been overwritten.

Tools such as `debugfs` can help recover deleted inode contents when the relevant metadata and data blocks remain available.

## Conclusion

Cold Commit demonstrates how data can survive both Git history cleanup and filesystem deletion.

By enumerating unreachable Git objects, inspecting packed blobs, decoding recovered credentials, and examining deleted ext4 inodes, all four flag shards were reconstructed.

The challenge reinforces an important forensic principle:

**Removing a reference to data is not the same as securely destroying the data itself.**
