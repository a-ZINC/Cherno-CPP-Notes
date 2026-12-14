# 📦 Storage Systems: Lecture 1
**NPTEL · Prof. Gopinath, IISc** · Introduction and motivation

**How to use:** read a section → answer "Check yourself" *before* opening it → run the 🛠️ practical.
Practicals need Linux (on Windows, use WSL) and take 2–5 minutes each. Run them in an empty folder:
```bash
mkdir storage-lab && cd storage-lab
```

## ✅ Progress
- [ ] 1. Why storage matters
- [ ] 2. Design challenges
- [ ] 3. Why storage is different
- [ ] 4. Core functions
- [ ] 5. ext2 and GFS
- [ ] 6. Storage stack
- [ ] 7. Performance
- [ ] 8. Protocols and virtualization

---

## 1. Why storage matters `1:06`
**Before:** storage was wired to the CPU by an electrical bus, only a few metres long.
**After:** fast networks replaced the wire, so storage can live far away.

So **Processing, Networking and Storage** are now three separate fields.

- **Devices:** tape → drum (obsolete) → disk → flash/SSD → storage class memory
- **Systems:** network file systems, cloud storage (used through APIs), GFS, large email stores

<details><summary>❓ What allowed storage to separate from processing?</summary>

Fast networks.
</details>

---

## 2. Design challenges `4:29`
| Challenge | In simple words |
|---|---|
| Concurrency | Don't make the fast CPU wait for slow storage |
| Device diversity | Many device types, always changing |
| Scale | Can it grow from small to Facebook size? |
| Distribution | Where should each piece of data live? |
| Errors | Devices, protocols and software all fail |
| Security | Networked storage involves many parties |
| Real time and QoS | Deliver on time, with promised quality |
| Manageability | $1 of raw storage can cost $7–10 in total |

<details><summary>❓ Why is total cost much higher than the device price?</summary>

Managing the storage costs far more than buying it.
</details>

---

## 3. Why storage is different `8:03`
**Network security is across space. Storage security is across space AND time.**

| | Network | Storage |
|---|---|---|
| Data must be protected for | usually seconds | decades |
| Encryption keys must survive | briefly | for years |
| Ciphertext in one place | little | a lot |

**Long-term storage problems**
- Devices and formats disappear (try reading a drum today).
- Data is useless unless you know its structure. That description must be stored too, and it also needs a description: **recursion**.

<details><summary>❓ You encrypt a file today and read it in 10 years. What two things must survive besides the data?</summary>

The encryption key, and the knowledge of how to read the format.
</details>

---

## 4. Core functions: Name, Store, Access `11:40`
1. **Name:** by a path or index, or by a hash of the contents (**content-based storage**).
2. **Store:** may also compress, encrypt, encode or **de-duplicate** (don't store the same data twice).
3. **Access:** sequential is usually much faster than random. Writes can be in-place or out-of-place.

**Metadata** is data about data: size, creation time, history (**provenance**).

Data is often copied in memory and on disk, which raises **atomicity** and **consistency** problems (later lectures).

### 🛠️ Practical A: names from content, and metadata
```bash
echo "hello storage" > a.txt
cp a.txt b.txt
echo "hello Storage" > c.txt
sha256sum a.txt b.txt c.txt
stat a.txt
```
**Predict first:** which hashes will match?

<details><summary>👀 What you should see</summary>

`a` and `b` have the same hash, so a de-duplicating system can keep one copy. `c` differs by one letter and gets a completely different hash. `stat` shows metadata: size, times, inode number.
</details>

---

## 5. Two file system examples `19:04`
### ext2 (Linux, 1992–93; ideas from the BSD file system)
An **inode** holds pointers to the file's data blocks.
```mermaid
graph LR
  I[inode] --> D[12 direct pointers] --> B1[data]
  I --> S[single indirect] --> P[pointer block] --> B2[data]
  I --> T[double indirect] --> Q[pointer block] --> R[pointer blocks] --> B3[data]
```
(There is a triple indirect pointer too.)

With 4 KB blocks and 4-byte pointers:

| Level | Data it adds |
|---|---|
| Direct | 12 × 4 KB = 48 KB |
| Single indirect | 1024 × 4 KB = 4 MB |
| Double indirect | 1024 × 1024 × 4 KB = 4 GB |

> ⚠️ **Differs from the lecture:** the audio/transcript says 8 direct blocks, 512 pointers and 2 MB. Real ext2 has **12** direct pointers, and a 4 KB block holds **1024** 4-byte pointers (4 MB).

**Good:** small files are quick. **Problem:** far parts of big files need extra lookups, which hurts video and audio.

### GFS (Google File System)
```mermaid
graph LR
  A[Application] -->|1. where is the file?| M[Master: metadata]
  M -->|2. chunk locations| A
  A -->|3. read data directly| C[Chunk servers]
```
- Files are split into **64 MB chunks**.
- Each chunk has copies (3 by default), so a failed disk is not fatal.
- Built for huge files that are mostly appended to and then read.

### 🛠️ Practical B: see indirect blocks yourself
No root needed; it uses a practice disk inside a file.
```bash
truncate -s 20M disk.img
mke2fs -q -F -t ext2 -b 4096 disk.img
head -c 8K /dev/urandom > small.bin
head -c 100K /dev/urandom > big.bin
debugfs -w -R "write small.bin small" disk.img
debugfs -w -R "write big.bin big" disk.img
debugfs -R "stat small" disk.img
debugfs -R "stat big" disk.img
```
Look at `BLOCKS:` at the bottom. (Press `q` if a pager opens.)

<details><summary>👀 What you should see</summary>

`small` uses 2 blocks, all direct. `big` needs 25 data blocks, so after block 11 you see `(IND)`: one extra block that only holds pointers. Total = 26.
</details>

---

## 6. The storage stack `25:59`
Storage is built in layers:
**Application (buffers, e.g. libc) → File → Block → Device**

Each has sub-layers. Example, the SCSI software stack:

| Layer | Handles |
|---|---|
| Upper | Device type (tape can rewind, disk cannot) |
| Mid | Protocol rules |
| Lower | Physical connection (wire or network) |

At large scale the **network is part of the storage stack**, and much of the stack has moved out of the kernel (as in GFS).

<details><summary>❓ Which SCSI layer changes if you move from a cable to a network?</summary>

The lower layer.
</details>

---

## 7. Performance `29:01`
Memory takes **nanoseconds**, disk takes **milliseconds**: about 100,000 to 1,000,000 times slower.

**Cost, capacity, speed: you can't easily have all three.** Storage favours cost and capacity, then recovers speed with tricks:

| Trick | Meaning |
|---|---|
| Caching / tiering | Keep hot data on fast storage |
| Read-ahead | Fetch the next data before it is asked for |
| Merging | Combine small requests |
| Scheduling | Reorder requests to suit the device |
| Asynchronous I/O | Start it, do other work, check later |
| Parallelism | Use many disks or threads |

⚠️ Because requests can be reordered, **higher software must enforce any order it needs**.
Old software also assumes spinning disks with tracks, which isn't true for SSDs.

### 🛠️ Practical C: the price of waiting
```bash
dd if=/dev/zero of=fast.bin bs=4k count=1000
dd if=/dev/zero of=safe.bin bs=4k count=1000 oflag=dsync
```
The first may finish in memory (cache). The second waits for storage on **every** write.

<details><summary>👀 What you should see</summary>

The second is much slower. In one test run: 2.2 GB/s vs 28 MB/s. Your numbers will differ.
</details>

---

## 8. Protocols and virtualization `38:33`
- Waiting or polling is too costly, so the device **interrupts** when done.
- The **HBA (Host Bus Adaptor)** handles most interrupts for the CPU, and splits and reassembles data.
- **Split-phase transaction:** send the request, release the bus; the disk takes the bus back when it is ready.
- **Virtualization:** anything that speaks SCSI looks like a SCSI device. A server with 100 × 1 TB disks can appear as **one 100 TB disk**. This is a big reason SCSI has lasted.

<details><summary>❓ Why split the transaction?</summary>

A disk seek takes milliseconds. The bus can serve others meanwhile.
</details>

---

## 🧠 Final recall (answer without scrolling up)
<details><summary>1. Three core functions?</summary>Naming, storing, accessing.</details>
<details><summary>2. Network vs storage security?</summary>Space only (mostly) vs space and time.</details>
<details><summary>3. Why does ext2 use indirect blocks?</summary>Small files stay cheap while large files are still possible.</details>
<details><summary>4. In GFS, does file data pass through the Master?</summary>No. The Master gives locations; data comes from chunk servers.</details>
<details><summary>5. Why is caching so important?</summary>Storage is often the slowest component.</details>

## 📝 One-line summary
Storage is slow, long-lived, huge and failure-prone, and most storage design is about working around those facts.

## ✍️ My notes
- Doubts:
- One thing I learned from the practicals:
