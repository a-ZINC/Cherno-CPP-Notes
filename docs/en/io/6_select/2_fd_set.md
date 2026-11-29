## Chapter 6.2 — `fd_set` Internals: Bitmasks, `FD_SETSIZE`, the 1024 Limit, and Why `nfds` Exists

### 🧠 One-Sentence Mental Model
> An `fd_set` is nothing but a **row of 1024 on/off switches** (128 bytes) where switch number N means "file descriptor N"; `select()` copies the switches into the kernel, looks only at switches `0 … nfds-1`, and copies back the ones that are ready — so every limit and every cost of `select()` comes from that one fixed-size row of bits.

### 🧒 Explain Like I'm Five
Picture a long strip of light switches on a wall, numbered 0, 1, 2, … 1023. To tell the kernel "watch phone #7", you flip switch 7 up. The kernel only reads the wall from switch 0 up to the number you tell it (`nfds`). If you say "read up to switch 7" you told it to stop one short, and switch 7 is never looked at. And the wall has exactly 1024 switches — there is no switch 1024. If you try to flip it, you are not flipping a switch at all; you are poking at whatever is hanging on the wall next to it.

### 🌍 Real-World Analogy
A hotel key-card board behind the reception desk: one hook per room number, 1024 hooks, no more. A hook with a key on it means "guest wants attention". The receptionist is told "check hooks up to room N". Room 1030 does not exist on the board — if you hammer a nail in at "position 1030" you hit the wall beside the board, maybe the fire alarm.

### ❓ The Problem
Chapter 6.1 used `fd_set`, `FD_SET`, `FD_ISSET` and `nfds` as magic words. To use `select()` correctly — and to understand why the world moved on to `poll` and `epoll` — you must know **what those objects really are**, what the kernel does with them, and where the 1024 comes from.

### 🔥 Why This Problem Matters
Four real bugs live here: (1) the off-by-one `nfds` that silently never sees a descriptor; (2) a server that works in testing and crashes or corrupts memory once it passes ~1020 connections; (3) a loop that gets slower the more descriptors it owns even though few are active; (4) forgetting that the set is overwritten. Each one has a one-line explanation once you see the bit array.

### 🕰 Historical Context
4.2BSD (1983) picked "an integer's worth of bits" for the set because a process then had perhaps 20–64 descriptors. Over time the bit array grew to a fixed 1024 bits (`FD_SETSIZE`) and got frozen into the *type* in the C headers, so every compiled program has the number baked in. That is why raising the limit later was never simple, and why `poll()` (System V, 1980s) and `epoll()` (Linux 2.5.44, 2002) took a different shape: an array of descriptors instead of a bitmap.

### 💡 The Naive Solution
"`select()` is a system call, so surely the kernel handles any descriptor number, and surely it protects me from mistakes — it is the kernel!" Also: "`nfds` is just how many descriptors I'm watching."

### ❌ Why the Naive Solution Fails
- `nfds` is **not a count**. It is *highest descriptor number + 1*. Pass the count and descriptors above it are ignored (measured below: data ready, `select` still waits out the whole timeout).
- The kernel is **not** where the 1024 limit lives, and the kernel does not protect you from the macros. `FD_SET(1029, &s)` is a C-side array write that runs *before* any system call. It either aborts (hardened glibc) or silently overwrites the memory next to your set (measured below).

### ✅ The Better Solution
Know the three separate things that people blur together:

| Thing | Size | Where it lives |
|---|---|---|
| `fd_set` / `FD_SETSIZE` | 1024 bits (128 bytes) | C headers: a **compile-time** property of the type |
| the kernel's `select` | whatever `nfds` bits you hand it | kernel: no 1024 limit (measured: fd 1500 works) |
| `RLIMIT_NOFILE` | 20000 here (`ulimit -n`) | kernel: how many descriptors the process may open |

A `select()`-based server must stay inside the **first** row, no matter how generous the other two are.

### 🧠 Core Concept
> **An `fd_set` is a bit array indexed by file-descriptor number. `select()` receives three such arrays plus `nfds`, copies `nfds` bits of each in from your memory, asks every descriptor whose bit is on "are you ready?", clears the bits of the ones that are not, and copies the three arrays back. Cost grows with `nfds` and with the number of bits that are on; the hard cap of 1024 is the size of the C type, not a kernel rule.**

### 📐 Deep Technical Explanation

#### 1. What is physically inside an `fd_set`
On this machine (x86-64 Linux, glibc):
```
sizeof(fd_set)  = 128 bytes = 1024 bits
one word        = 8 bytes   = 64 bits      → 16 words
```
Conceptually:
```
word[0]  : bits  0.. 63   → fds   0.. 63
word[1]  : bits 64..127   → fds  64..127
  ...
word[15] : bits 960..1023 → fds 960..1023
```
Fd N lives at **word = N / 64, bit = N % 64**. Measured: after `FD_SET(3)`, `FD_SET(63)` the first word is `0x8000000000000008` (bit 3 and bit 63); `FD_SET(64)` makes word 1 equal `0x1`; `FD_SET(1023)` sets the top bit of word 15. The lab also rebuilds sets **by hand with shifts and masks** for 1000 random sets and compares them byte-for-byte with the real macros: **0 mismatches**. The macros are exactly that and nothing more.

#### 2. The four macros, in plain words
| Macro | What it really does |
|---|---|
| `FD_ZERO(&s)` | set all 128 bytes to zero |
| `FD_SET(n, &s)` | `word[n/64] |= 1 << (n%64)` |
| `FD_CLR(n, &s)` | `word[n/64] &= ~(1 << (n%64))` |
| `FD_ISSET(n, &s)` | test `word[n/64] & (1 << (n%64))` |

They are macros (or inline code) running **in your process**. They never enter the kernel. That is why they cannot know whether the descriptor is real, and why they can only guard against a too-large `n` by themselves checking (which hardened glibc builds do; plain builds do not).

#### 3. What `select()` does with the bits (and why `nfds` exists)
For each of the three sets the kernel:
1. **Copies in** `nfds` bits (not 1024) from your memory into kernel memory.
2. Walks the bits from 0 to `nfds-1`. For every bit that is on it looks up that descriptor and asks its file operations "are you ready?" (the poll callback; this is the wait-queue registration of Chapter 4.2 repeated per descriptor).
3. If nothing is ready it sleeps on **all** those wait queues, wakes when one fires, and repeats the scan.
4. **Copies out** the result bits (again `nfds` bits).

So `nfds` tells the kernel how far along the strip to read. Two consequences:
- **Too small** → descriptors at or above `nfds` are not even looked at (the off-by-one measured below).
- **Larger than needed** → extra words are copied and scanned (a small cost, measured below), not wrong results.

You can see the number in strace. We watched fds 3, 70 and 900:
```
pselect6(901, [3 70 900], NULL, NULL, {tv_sec=0, tv_nsec=1000000}, NULL) = 0 (Timeout)
```
`901` is exactly "highest fd + 1".

#### 4. The 1024 limit in three layers
1. **The type.** `fd_set` is 128 bytes. A descriptor number ≥ 1024 has no bit to live in.
2. **The macro.** `FD_SET(1029, &s)` computes word 16, which is **past the end** of the 16-word array. Two outcomes, both measured:
   - hardened build (`_FORTIFY_SOURCE`, the default on this machine): `*** bit out of range 0 - FD_SETSIZE on fd_set ***: terminated` → the process dies with `SIGABRT`.
   - plain build: no error. The neighbouring variable changed from `0x0` to `0x20` — descriptor 1029 flipped bit 5 of whatever sits after the set. That is silent memory corruption, the kind that becomes a security bug.
3. **Not the kernel.** We built our own 2048-bit array, set the bit for descriptor 1500, and `select(1501, …)` returned `1` correctly. The kernel reads as many bits as `nfds` says. (This is a **non-portable hack** shown only to locate the limit; do not ship it. The honest fix is `poll`/`epoll`, Parts 7–8.)

Trying to enlarge the limit by writing `#define FD_SETSIZE 4096` before the include does **not** help with glibc here: the lab-side check printed `FD_SETSIZE=1024 sizeof(fd_set)=128` anyway, because the header defines it from a fixed `__FD_SETSIZE 1024` (found in `bits/typesizes.h` and the kernel's `linux/posix_types.h`).

#### 5. How quickly a real server hits the wall
Chapter 3.2: a new descriptor always gets the **lowest free number**. A server that starts with 0, 1, 2 open and then just accepts connections gets fds 3, 4, 5 … The lab opens `/dev/null` repeatedly: after **1021** opens the next descriptor is **1024**. So a `select()` server breaks at roughly 1020 simultaneous connections (plus listeners, log files, pipes), even though `ulimit -n` allows 20,000. Closing and reopening does not save you: the lowest free number can still be ≥ 1024 whenever 1021 are in use.

#### 6. Cost model (measured)
Per `select()` call with a zero timeout and nothing ready (each iteration also rebuilds the set, as a real loop must):

| watched fds | ns / call | ns per fd | of which: user-side rebuild |
|---:|---:|---:|---:|
| 1 | 249 | 249 | 12 |
| 10 | 341 | 34 | 24 |
| 100 | 1,427 | 14 | 232 |
| 500 | 4,290 | 8.6 | 792 |
| 1000 | 9,662 | 9.7 | 1,859 |

Reading it: the cost is **linear in the number of watched descriptors** — roughly 8–10 ns per descriptor per call here, and it is paid on *every* loop iteration whether or not anything happened. Watching 1000 mostly-idle connections costs ~10 µs of CPU per wake-up; at 10,000 wake-ups per second that is already 10% of a core spent just re-asking. A smaller part is yours (the rebuild; 19% at 1000 fds). Run-to-run noise on this shared VM is large (the 1000-fd row ranged 7.9–10.6 µs across three runs), so trust the **shape**, not the third digit.

Watching **one** descriptor with `nfds=4` took ~230 ns; the same single descriptor with `nfds=1001` took ~290–410 ns across runs. A big `nfds` has a small but real cost even if few bits are on.

#### 7. What to do about it (preview)
- Keep `nfds` as small as you can: track the real maximum, do not hard-code 1024.
- Refuse to accept a connection whose fd ≥ `FD_SETSIZE` (close it and log). This turns memory corruption into a clean, visible limit. Our ngxlite and Tether `select()` engines must do exactly this.
- For more connections: `poll()` (Chapter 7) removes the 1024 bit limit but keeps the O(n) scan; `epoll()` (Chapter 8) removes the scan.

### 🔬 Lab: inside the `fd_set` (compiled and run here)
Six experiments in one file: layout and byte-for-byte comparison with hand-made bitmaps, the `nfds` off-by-one, cost versus set size, `FD_SET` past 1023 (hardened and plain builds, run in a child process so a crash is survivable), a 2048-bit hand-made set with fd 1500, and the first descriptor ≥ 1024. A seventh mode (`one`) runs one `select()` for strace.

Build and run:
```
g++ -std=c++20 -O2 select_fdset.cpp -o fdset_fortify
g++ -std=c++20 -O0 -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0 select_fdset.cpp -o fdset_plain
./fdset_fortify          # all experiments
./fdset_plain            # experiment 4 without glibc's safety check
strace -e trace=pselect6 ./fdset_fortify one
```
(Needs `ulimit -n` ≥ 1600; here it is 20,000. Build outside any `noexec` folder.)

```cpp
// select_fdset.cpp — Chapter 6.2 lab: what an fd_set really is, and where its limits come from.
// Build:  g++ -std=c++20 -O2 select_fdset.cpp -o fdset_fortify                       (default glibc hardening)
//         g++ -std=c++20 -O0 -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0 select_fdset.cpp -o fdset_plain   (no hardening)
// Run:    ./fdset_fortify            (all experiments)      ./fdset_fortify one   (a single select, for strace)
#include <sys/select.h>
#include <sys/resource.h>
#include <sys/wait.h>
#include <unistd.h>
#include <fcntl.h>
#include <algorithm>
#include <chrono>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <cstdlib>
#include <vector>

using clk = std::chrono::steady_clock;
static double ms_since(clk::time_point t) { return std::chrono::duration<double, std::milli>(clk::now() - t).count(); }
static double ns_since(clk::time_point t) { return std::chrono::duration<double, std::nano>(clk::now() - t).count(); }
static void keep(void* p) { asm volatile("" : : "r"(p) : "memory"); }   // stop the optimizer deleting our loops

static void die(const char* what) { std::perror(what); std::exit(1); }

// ---- Experiment 1: an fd_set is just a bit array; fd N is bit N ---------------------------------
static void exp1_layout() {
    std::puts("== 1. Layout: an fd_set is a plain array of bits ==");
    std::printf("sizeof(fd_set)=%zu bytes   FD_SETSIZE=%d bits   sizeof(word)=%zu bytes (=%zu bits per word)\n",
                sizeof(fd_set), FD_SETSIZE, sizeof(long), sizeof(long) * 8);
    fd_set s; FD_ZERO(&s);
    for (int fd : {3, 63, 64, 130, 1023}) FD_SET(fd, &s);
    uint64_t w[16]; std::memcpy(w, &s, sizeof w);
    for (int i = 0; i < 16; i++)
        if (w[i]) std::printf("  word[%2d] = 0x%016llx   (covers fds %d..%d)\n", i, (unsigned long long)w[i], i * 64, i * 64 + 63);
    std::puts("  rule: word = fd / 64, bit = fd % 64   -> fd 3 = bit 3 of word 0 (0x8); fd 64 = bit 0 of word 1; fd 1023 = top bit of word 15");

    // Prove it: build the same set by hand with plain shifts and compare bytes with the real FD_SET.
    int mismatches = 0;
    srand(7);
    for (int round = 0; round < 1000; round++) {
        fd_set real; FD_ZERO(&real);
        uint64_t mine[16] = {};
        for (int k = 0; k < 40; k++) {
            int fd = rand() % FD_SETSIZE;
            FD_SET(fd, &real);
            mine[fd / 64] |= 1ULL << (fd % 64);
        }
        if (std::memcmp(&real, mine, sizeof mine) != 0) mismatches++;
    }
    std::printf("  hand-made bitmap vs real FD_SET over 1000 random sets: %d byte-for-byte mismatches\n\n", mismatches);
}

// ---- Experiment 2: nfds is "highest fd + 1"; get it wrong and the fd is silently ignored ----------
static void exp2_nfds() {
    std::puts("== 2. nfds: the kernel only looks at bits 0 .. nfds-1 ==");
    int p[2]; if (pipe(p)) die("pipe");
    if (write(p[1], "x", 1) != 1) die("write");
    std::printf("pipe read end is fd %d and it HAS data waiting.\n", p[0]);
    for (int nfds : {p[0], p[0] + 1}) {
        fd_set rs; FD_ZERO(&rs); FD_SET(p[0], &rs);
        timeval tv{0, 100000};
        auto t = clk::now();
        int r = select(nfds, &rs, nullptr, nullptr, &tv);
        std::printf("  nfds=%-3d -> select returned %d after %6.1f ms   FD_ISSET=%d\n", nfds, r, ms_since(t), FD_ISSET(p[0], &rs) ? 1 : 0);
    }
    std::puts("  (nfds = fd is the classic off-by-one: the data is there, but select waits out the whole timeout)\n");
    close(p[0]); close(p[1]);
}

// ---- Experiment 3: what a select() call costs as the set grows --------------------------------------
static double run_select_loop(const std::vector<int>& fds, int nfds, int iters, bool do_select) {
    auto t = clk::now();
    for (int i = 0; i < iters; i++) {
        fd_set rs; FD_ZERO(&rs);
        for (int fd : fds) FD_SET(fd, &rs);
        if (do_select) { timeval tv{0, 0}; select(nfds, &rs, nullptr, nullptr, &tv); }
        keep(&rs);
    }
    return ns_since(t) / iters;
}
static void exp3_cost() {
    std::puts("== 3. Cost per select() call (zero timeout, nothing ready; includes rebuilding the set each time) ==");
    int p[2]; if (pipe(p)) die("pipe");           // empty pipe: never readable
    std::vector<int> fds{p[0]};
    std::printf("%8s %12s %14s %14s\n", "fds", "ns/call", "ns/fd (total)", "ns rebuild");
    int counts[] = {1, 10, 100, 500, 1000};
    int idx = 0;
    for (int n : counts) {
        while ((int)fds.size() < n) { int d = dup(p[0]); if (d < 0) die("dup"); fds.push_back(d); }
        int nfds = *std::max_element(fds.begin(), fds.end()) + 1;
        int iters = n <= 10 ? 100000 : n <= 100 ? 20000 : 4000;
        double total = run_select_loop(fds, nfds, iters, true);
        double build = run_select_loop(fds, nfds, iters, false);
        std::printf("%8d %12.0f %14.1f %14.0f\n", n, total, total / n, build);
        idx++;
    }
    // Same single watched fd, but a big nfds because a high-numbered fd exists somewhere else.
    int high = dup2(p[0], 1000); if (high < 0) die("dup2");
    std::vector<int> one{p[0]};
    double lo = run_select_loop(one, p[0] + 1, 100000, true);
    double hi = run_select_loop(one, 1001, 100000, true);
    std::printf("watch ONE fd (fd %d):   nfds=%-4d -> %.0f ns/call    nfds=1001 -> %.0f ns/call\n", p[0], p[0] + 1, lo, hi);
    std::puts("");
    for (int fd : fds) if (fd != p[0]) close(fd);
    close(high); close(p[0]); close(p[1]);
}

// ---- Experiment 4: FD_SET with fd >= 1024 -------------------------------------------------------------
static void exp4_overflow() {
    std::puts("== 4. FD_SET(fd >= 1024) on a normal fd_set (run in a child process so a crash is survivable) ==");
#ifdef _FORTIFY_SOURCE
    std::printf("this build: _FORTIFY_SOURCE=%d\n", (int)_FORTIFY_SOURCE);
#else
    std::puts("this build: _FORTIFY_SOURCE not defined");
#endif
    fflush(stdout);
    pid_t c = fork();
    if (c == 0) {
        struct { fd_set s; volatile uint64_t neighbour; } m;     // 'neighbour' sits right after the 128-byte set
        FD_ZERO(&m.s); m.neighbour = 0;
        volatile int fd = 1024 + 5;                              // not a constant, so the compiler can't reject it
        FD_SET(fd, &m.s);                                        // the C macro does NO bounds check by itself
        keep(&m);
        std::printf("  child survived FD_SET(%d). neighbouring variable is now 0x%llx (was 0x0)\n", (int)fd, (unsigned long long)m.neighbour);
        std::fflush(stdout); _exit(0);
    }
    int st = 0; waitpid(c, &st, 0);
    if (WIFSIGNALED(st)) std::printf("  child was killed by signal %d (%s)\n\n", WTERMSIG(st), WTERMSIG(st) == SIGABRT ? "SIGABRT: glibc caught it" : "other");
    else std::printf("  child exited normally with status %d\n\n", WEXITSTATUS(st));
}

// ---- Experiment 5: the kernel has no 1024 limit; the limit is in the macros -------------------------------
static void exp5_big_bitmap() {
    std::puts("== 5. fd numbers above 1024: legal for the kernel, impossible for FD_SET ==");
    rlimit rl{}; getrlimit(RLIMIT_NOFILE, &rl);
    std::printf("RLIMIT_NOFILE soft limit = %llu open descriptors per process\n", (unsigned long long)rl.rlim_cur);
    int p[2]; if (pipe(p)) die("pipe");
    if (write(p[1], "x", 1) != 1) die("write");
    int hi = dup2(p[0], 1500);
    if (hi < 0) { std::perror("dup2(1500)"); return; }
    std::vector<uint64_t> big(2048 / 64, 0);                      // our own 2048-bit set (32 words)
    big[hi / 64] |= 1ULL << (hi % 64);
    timeval tv{0, 100000};
    int r = select(hi + 1, reinterpret_cast<fd_set*>(big.data()), nullptr, nullptr, &tv);
    std::printf("  fd %d is readable; select(%d, <our own 2048-bit set>) returned %d, bit still set: %d\n",
                hi, hi + 1, r, (int)((big[hi / 64] >> (hi % 64)) & 1));
    std::puts("  -> the kernel happily handled fd 1500. Only the fd_set type + FD_SET macro are capped at 1024.");
    std::puts("     (This is a non-portable hack shown for understanding. The real fix is poll/epoll, Chapters 7-8.)\n");
    close(hi); close(p[0]); close(p[1]);
}

// ---- Experiment 6: how fast a server walks into the 1024 wall -----------------------------------------------
static void exp6_lowest_free() {
    std::puts("== 6. When does a server get its first fd >= 1024? (lowest-free-number rule, Chapter 3.2) ==");
    std::vector<int> opened;
    int first_high = -1;
    while (first_high < 0) {
        int fd = open("/dev/null", O_RDONLY);
        if (fd < 0) { std::perror("open"); break; }
        opened.push_back(fd);
        if (fd >= FD_SETSIZE) first_high = fd;
    }
    std::printf("  already open at start: stdin/out/err (+ any inherited). After %zu more opens the next fd number was %d.\n",
                opened.size() - 1, first_high);
    std::puts("  -> a select() server dies (or corrupts memory) at roughly 1020 simultaneous connections, long before RLIMIT_NOFILE.\n");
    for (int fd : opened) close(fd);
}

// ---- 'one': a single select for strace -----------------------------------------------------------------------
static void one_select() {
    int p[2]; if (pipe(p)) die("pipe");
    int a = dup2(p[0], 70), b = dup2(p[0], 900);
    fd_set rs; FD_ZERO(&rs); FD_SET(p[0], &rs); FD_SET(a, &rs); FD_SET(b, &rs);
    timeval tv{0, 1000};
    select(b + 1, &rs, nullptr, nullptr, &tv);
}

int main(int argc, char** argv) {
    if (argc > 1 && !std::strcmp(argv[1], "one")) { one_select(); return 0; }
    exp1_layout();
    exp2_nfds();
    exp3_cost();
    exp4_overflow();
    exp5_big_bitmap();
    exp6_lowest_free();
}
```

### 📊 Measured output (this sandbox: Linux 6.18, glibc, g++ 13)
```
== 1. Layout: an fd_set is a plain array of bits ==
sizeof(fd_set)=128 bytes   FD_SETSIZE=1024 bits   sizeof(word)=8 bytes (=64 bits per word)
  word[ 0] = 0x8000000000000008   (covers fds 0..63)
  word[ 1] = 0x0000000000000001   (covers fds 64..127)
  word[ 2] = 0x0000000000000004   (covers fds 128..191)
  word[15] = 0x8000000000000000   (covers fds 960..1023)
  rule: word = fd / 64, bit = fd % 64   -> fd 3 = bit 3 of word 0 (0x8); fd 64 = bit 0 of word 1; fd 1023 = top bit of word 15
  hand-made bitmap vs real FD_SET over 1000 random sets: 0 byte-for-byte mismatches

== 2. nfds: the kernel only looks at bits 0 .. nfds-1 ==
pipe read end is fd 3 and it HAS data waiting.
  nfds=3   -> select returned 0 after  100.3 ms   FD_ISSET=0
  nfds=4   -> select returned 1 after    0.0 ms   FD_ISSET=1
  (nfds = fd is the classic off-by-one: the data is there, but select waits out the whole timeout)

== 3. Cost per select() call (zero timeout, nothing ready; includes rebuilding the set each time) ==
     fds      ns/call  ns/fd (total)     ns rebuild
       1          249          248.5             12
      10          341           34.1             24
     100         1427           14.3            232
     500         4290            8.6            792
    1000         9662            9.7           1859
watch ONE fd (fd 3):   nfds=4    -> 234 ns/call    nfds=1001 -> 414 ns/call

== 4. FD_SET(fd >= 1024) on a normal fd_set (run in a child process so a crash is survivable) ==
this build: _FORTIFY_SOURCE=3
*** bit out of range 0 - FD_SETSIZE on fd_set ***: terminated
  child was killed by signal 6 (SIGABRT: glibc caught it)

== 5. fd numbers above 1024: legal for the kernel, impossible for FD_SET ==
RLIMIT_NOFILE soft limit = 20000 open descriptors per process
  fd 1500 is readable; select(1501, <our own 2048-bit set>) returned 1, bit still set: 1
  -> the kernel happily handled fd 1500. Only the fd_set type + FD_SET macro are capped at 1024.
     (This is a non-portable hack shown for understanding. The real fix is poll/epoll, Chapters 7-8.)

== 6. When does a server get its first fd >= 1024? (lowest-free-number rule, Chapter 3.2) ==
  already open at start: stdin/out/err (+ any inherited). After 1021 more opens the next fd number was 1024.
  -> a select() server dies (or corrupts memory) at roughly 1020 simultaneous connections, long before RLIMIT_NOFILE.
```
Experiment 4 again, with the safety check compiled out:
```
== 4. FD_SET(fd >= 1024) on a normal fd_set (run in a child process so a crash is survivable) ==
this build: _FORTIFY_SOURCE=0
  child survived FD_SET(1029). neighbouring variable is now 0x20 (was 0x0)
  child exited normally with status 0
```
strace of one `select()` watching fds 3, 70 and 900:
```
pselect6(901, [3 70 900], NULL, NULL, {tv_sec=0, tv_nsec=1000000}, NULL) = 0 (Timeout)
```

**What the output proves**
1. `fd_set` is 128 bytes of plain bits; fd N is bit N; hand-built bitmaps are identical (0 mismatches in 1000 sets).
2. `nfds = 3` with fd 3 readable → returns 0 after the full 100 ms timeout; `nfds = 4` → returns 1 instantly.
3. Cost is linear in watched descriptors (about 8–10 ns each per call at 500–1000 fds).
4. `FD_SET(1029)` aborts a hardened build and silently corrupts the neighbouring variable (`0x20`) in a plain build.
5. The kernel served fd 1500 correctly with a bigger bitmap: the cap is in the C type.
6. The first fd ≥ 1024 appears after 1021 opens.

### ❌ Common Misconceptions
- *"`nfds` is the number of descriptors."* No: highest descriptor + 1. If you watch only fd 900, `nfds` is 901.
- *"The kernel limits select to 1024."* No: the C type does. The kernel reads `nfds` bits.
- *"Raising `ulimit -n` fixes a select server."* No: it lets you open fd 1024+, which you then cannot put in an `fd_set`.
- *"`FD_SET` returns an error for a bad descriptor."* No: it returns nothing and does not check the descriptor is open. At best a hardened build aborts on an out-of-range number.
- *"A bigger `nfds` is harmless."* Correct results, but extra copying and scanning on every call.
- *"`#define FD_SETSIZE 4096` enlarges the set."* Not with glibc (measured: still 1024 / 128 bytes).

### 🧙 Wizard Insight
`select()` is O(n) in **two** places you do not see in the code: you rebuild the whole set from scratch each iteration (because the kernel overwrites it), and the kernel then walks every bit again to ask every descriptor "ready?". The interface forces both to be repeated forever for the *same* set of descriptors. The entire design of `epoll` is one idea: *tell the kernel the set once, and let it tell you only what changed.* Keep this table in your head for Chapters 7–8: the work per wake-up is **O(watched)** for select and poll, **O(ready)** for epoll.

### 🧠 Quiz
**Q1.** How many bytes is `fd_set` here, and which word and bit hold descriptor 130?
<details><summary>Answer</summary>128 bytes (1024 bits, 16 words of 64 bits). Word 130/64 = 2, bit 130%64 = 2 (measured: word[2] = 0x4).</details>

**Q2.** You watch fds 5, 6 and 900. What `nfds` do you pass, and what does the kernel do with bits 7–899?
<details><summary>Answer</summary>901. It copies and scans them; they are off, so nothing is asked of those descriptors (only a small copy/scan cost).</details>

**Q3.** Your server has 1,100 clients and `ulimit -n` is 20,000. Why does `select()` break, and what are the two possible symptoms?
<details><summary>Answer</summary>Descriptors ≥ 1024 have no bit in an `fd_set`. A hardened glibc aborts the process on `FD_SET`; a plain build silently corrupts adjacent memory.</details>

**Q4.** Is the 1024 limit in the kernel?
<details><summary>Answer</summary>No. A hand-made 2048-bit bitmap with `select(1501, …)` worked on fd 1500. The limit is the size of the C `fd_set` type.</details>

**Q5.** Why does `select()` get slower as you add idle connections?
<details><summary>Answer</summary>Every call re-copies the sets and asks every watched descriptor whether it is ready: cost is linear in watched descriptors (~8–10 ns each here), paid on every loop iteration. `epoll` (Chapter 8) avoids this.</details>

**Q6.** What should a `select()` server do when `accept()` returns fd 1024?
<details><summary>Answer</summary>Close it immediately and log/refuse, instead of calling `FD_SET` on it.</details>

### 📌 Short Notes (Quick Reference)
- `fd_set` = 1024 bits = 128 bytes here (16 × 64-bit words). Fd N = word N/64, bit N%64.
- Macros run in user space on your memory; they never ask the kernel and never check the fd is open.
- `nfds` = highest watched fd + 1. Too small → silent miss. Larger than needed → small extra cost.
- `FD_SETSIZE` is a compile-time property of the type; redefining it did nothing on glibc.
- `FD_SET(fd ≥ 1024)`: abort in hardened builds, memory corruption otherwise. The kernel itself could serve bigger sets (fd 1500 worked with a 2048-bit hand-made bitmap).
- With the lowest-free-number rule you reach fd 1024 after ~1021 opens — long before `RLIMIT_NOFILE`.
- Cost ≈ 8–10 ns per watched fd per call (500–1000 fds), re-paid every loop iteration.
- Always: reject fd ≥ `FD_SETSIZE` before `FD_SET`; compute `nfds` from the real maximum.

### 🔗 What This Connects To Next
**Previous:** Part 6, Chapter 6.1 — `select()`: Waiting on Many Descriptors with One Call
**Current:** Part 6, Chapter 6.2 — `fd_set` Internals: Bitmasks, `FD_SETSIZE`, the 1024 Limit, and Why `nfds` Exists
**Next:** Part 6, Chapter 6.3 — Timeouts and `EINTR`: how `timeval` is used and rewritten, what signals do to a sleeping `select()`, and how to build a correct timer-driven loop
