# Part 1 — Chapter 1.1: Android, Termux and What Runs Underneath

*Reissued from the laptop, in the three-level format. Markers: 📱 = runs on the phone (through SSH), 💻 = runs on the laptop, 🟢 beginner, 🟡 builder, 🔴 wizard.*

You didn't send the 1.0 checkpoint outputs, so I'm assuming `ssh poco` works. If it doesn't, finish 1.0 first, because this chapter depends on it. I'll still want your answers to those questions when you get the chance.

## 1. Why This Matters & Mental Model

🟢 **Your phone already runs Linux.** Android is a Linux kernel with a very different set of programs on top. Termux is an ordinary Android app that gives you a Linux-style command line on that kernel. It is **not** a virtual machine and not an emulator.

Think of the kernel as a building's front desk. Every program, whether Chrome, Termux or `ls`, has to ask the desk for anything it wants: open a file, use memory, send data over Wi-Fi. Those requests are called **system calls**.

```mermaid
flowchart TB
    HW["Hardware: Snapdragon 730G, RAM, flash, Wi-Fi"]
    K["Linux kernel<br/>processes, memory, files, sockets, SELinux"]
    ANDROID["Android userspace<br/>init, Bionic libc, /system"]
    TERMUX["Termux app<br/>own user ID, own files"]
    SSHD["sshd (port 8022)"]
    BASH["bash"]
    CMD["ps, cat, strace"]
    LAP["💻 Your laptop: ssh poco"]
    HW --- K
    K --- ANDROID
    ANDROID --> TERMUX
    TERMUX --> SSHD
    LAP -->|"encrypted TCP"| SSHD
    SSHD --> BASH
    BASH --> CMD
    CMD -.->|"system calls"| K
```

🟡 The idea to keep through the whole series is that **a "distro" is userspace, and the kernel is a separate thing.** Termux's tools and, soon, Debian are userspace. Only the kernel decides what's allowed.

🟢 **Why start here?** Every later chapter (containers, DNS, firewalls) is just a more elaborate use of processes, files and sockets. Understanding these three things makes the rest much less magical.

## 2. Linux & Systems Under the Hood

### Processes

🟢 A **process** is a running program. Each has a number called a **PID** and a parent, so processes form a family tree. When you type `ls`, your shell creates a child process to run it.

🟡 Creating one takes two steps. `fork` (really `clone` on modern Linux) duplicates the shell, then `execve` replaces the copy with the new program. Every program you've ever run started this way.

🔴 The kernel tracks each process in a `task_struct`. Threads are just processes that share memory, and a PID is a number the kernel hands out and recycles.

### System calls

🟢 Programs can't touch hardware or files directly. They ask the kernel.

🟡 Common ones: `openat` (open a file), `read`, `write`, `execve` (start a program) and `exit_group` (finish). `strace` lets you watch these requests as they happen.

🔴 On ARM64 a program triggers a system call with the `svc` instruction. The kernel looks the request up in a table, runs the handler and returns a result, or a negative error number such as `ENOENT` ("no such file").

### Users are the sandbox

🟢 On a server you'd create a separate user for each service, so a bug in one can't read another's files. Android does exactly this, but for **apps**. Each app gets its own user ID, so Termux can't read your banking app's data.

🟡 Your Termux user is named like `u0_a123`. `u0` means the first Android user profile, and `a123` is the app's number.

🔴 **SELinux** adds a second set of rules on top. Even if file permissions allow something, SELinux can still forbid it, which is why some commands fail with `Permission denied` even when the permission bits look fine.

### Bionic vs. glibc, and a different filesystem

🟢 Normal Linux programs use a shared library called **glibc**. Android uses its own, called **Bionic**. Termux's programs are built for Bionic, so a program compiled for desktop Debian won't automatically run in Termux. We'll fix that with `proot` in the next chapter.

🟡 Termux can't write to the system directories either, so it keeps everything under its own tree:

| Normal Linux | Termux |
|---|---|
| `/usr/bin` | `$PREFIX/bin` |
| `/etc` | `$PREFIX/etc` |
| `/tmp` | `$PREFIX/tmp` |
| `/home/you` | `$HOME` |

🔴 Every ELF binary names a program loader ("interpreter") that sets up its libraries. On Android that's `/system/bin/linker64`, not `/lib/ld-linux-aarch64.so.1`.

### `/proc`

🟢 `/proc` looks like a folder of files, but there's nothing stored there. The kernel makes the contents up each time you read them. It's a live window into the running system.

🟡 `/proc/<PID>/` describes one process: its command line, open files, memory use and more. `/proc/self` always means "the process reading this".

🔴 Reading `/proc/<PID>/status` calls a kernel function that formats the numbers on the fly. This is why `ps`, `top` and `free` are just programs that read these files and format them.

## 3. Step-by-Step Build

### Step 0: Safety and care

- **Heat and battery:** put the phone on a hard surface, charging normally. If the back or screen bulges, stop using the phone for the lab.
- **Power button:** check it clicks and responds reliably. Part 2 depends on it.
- **Keep the phone awake:** if the SSH connection keeps dropping, run `termux-wake-lock` on the phone.

### Step 1: 💻 Connect

```bash
ssh poco
```

If you get `Connection refused`, the `sshd` process on the phone isn't running. Open the Termux app on the phone, run `sshd`, and retry.

🟢 You're now typing on your laptop while the commands run on the phone. Everything from here happens in this session unless marked otherwise.

### Step 2: 📱 Update and install tools

```bash
pkg update && pkg upgrade
pkg install procps strace file binutils psmisc
```

| Part | Meaning |
|---|---|
| `pkg` | Termux's friendly wrapper around the `apt` package manager |
| `update` | Refreshes the list of available packages (it doesn't install anything) |
| `upgrade` | Installs newer versions of what you already have |
| `&&` | "Run the next command only if the first one succeeded" |
| `procps` | `ps`, `top` and `free` |
| `strace` | Shows a program's system calls |
| `file` | Identifies what kind of file something is |
| `binutils` | Includes `readelf`, which inspects programs |
| `psmisc` | Includes `pstree`, which draws the process family tree |

If an upgrade asks whether to replace a config file, press Enter for the default. If you see `Unable to locate package`, run `termux-change-repo` and pick a mirror near you.

### Step 3: 📱 Identify your machine

```bash
uname -srm
cat /proc/version
getprop ro.product.device
getprop ro.build.version.release
getprop ro.product.cpu.abi
id
nproc
free -h
```

| Command | What it tells you |
|---|---|
| `uname -srm` | Kernel name, release number and machine architecture |
| `cat /proc/version` | The same, with the compiler and build date. This is your kernel's identity card. |
| `getprop` | Reads an Android system property. Don't assume values, read them. |
| `id` | Your user ID, group IDs and SELinux context |
| `nproc` | Number of CPU cores visible to you |
| `free -h` | RAM and swap in human-readable units |

### Step 4: 📱 Explore Termux's world

```bash
echo "$PREFIX"
echo "$HOME"
ls -ld /etc /usr /tmp /bin
readelf -l "$PREFIX/bin/bash" | grep interpreter
```

- `echo "$X"`: prints a variable's value. Quotes protect against spaces.
- `ls -ld`: long listing. `-d` shows the directory itself, not its contents.
- `readelf -l`: lists how a program should be loaded.
- `|`: a pipe, which feeds one command's output into the next.
- `grep interpreter`: keeps only matching lines.

🟢 Some of those `ls` commands will fail with "No such file or directory". That's a **result, not a mistake**, so note which ones fail. It tells you the usual Linux layout doesn't exist in Termux.

### Step 5: 📱 Look at your own process

```bash
echo $$
ps -o pid,ppid,user,stat,args
pstree -s -p $$
ls -l /proc/$$/exe /proc/$$/fd
tr '\0' ' ' < /proc/$$/cmdline; echo
grep -E '^(Name|State|Pid|PPid|Uid|VmRSS)' /proc/$$/status
```

| Part | Meaning |
|---|---|
| `$$` | The PID of the shell you're typing in |
| `ps -o ...` | Picks columns: process ID, parent ID, owner, state and command |
| `pstree -s -p $$` | Draws this process's ancestry. `-s` shows parents, `-p` shows PIDs. |
| `exe` | A link to the program file being run |
| `fd` | Open file descriptors. `0` is input, `1` is output, `2` is errors. |
| `tr '\0' ' '` | Swaps the null bytes between arguments for spaces. `cmdline` uses nulls as separators. |
| `<` | Feeds a file into a command's input |
| `grep -E` | Extended patterns: `^` means start of line, `\|` means "or" |
| `VmRSS` | Memory currently held in RAM, in kB |

🟡 **Notice something:** because you came in through SSH, your shell's parent should be `sshd`, not the Termux app. The family tree depends on **how** you entered. This distinction matters for debugging later.

### Step 6: 📱 Watch system calls

```bash
cd "$HOME"
echo hello > hi.txt
strace -e trace=openat,read,write cat hi.txt
```

- `>`: writes output to a file, **overwriting** it.
- `-e trace=...`: shows only the listed calls.

You'll see library loading first. Find the lines mentioning `hi.txt` and `hello`.

🔴 **If `strace` fails** with `Operation not permitted` or `ptrace` errors, some Android builds block tracing. Tell me your Android version and I'll give you a replacement path, so don't spend long on it.

### Step 7: 📱 Keep a lab notebook

```bash
mkdir -p ~/homelab/notes
{
  date -Is
  uname -srm
  getprop ro.product.device
  getprop ro.build.version.release
  free -h
  df -h "$HOME"
} >> ~/homelab/notes/baseline.txt
tail -n 20 ~/homelab/notes/baseline.txt
```

- `mkdir -p`: also creates missing parent directories.
- `{ ...; }`: groups commands so one redirect captures them all.
- `>>`: **appends**, so it doesn't erase your SSH notes from 1.0.
- `date -Is`: an ISO timestamp, to the second.
- `tail -n 20`: shows the last 20 lines.

### Step 8: 💻 Copy the notes to your laptop

```bash
scp poco:~/homelab/notes/baseline.txt .
```

Keep a copy of everything in a Git repo on your laptop. That repo becomes your portfolio.

## 4. Verify It Works

| Check | Expected |
|---|---|
| `uname -srm` | `Linux`, a release likely starting `4.14` on stock-based firmware, then `aarch64` |
| `getprop ro.product.device` | `phoenix` or `phoenixin` |
| `id` | A UID like `u0_a123`, not `root` |
| `echo "$PREFIX"` | `/data/data/com.termux/files/usr` |
| `readelf` line | Names `/system/bin/linker64` |
| `ls -ld /etc /usr /tmp /bin` | Some of these may fail or show system paths, not Termux's |
| `pstree -s -p $$` | A chain ending in `sshd` then `bash` |
| `/proc/$$/fd` | `0`, `1`, `2` pointing to a `/dev/pts/` terminal |
| `strace` | `openat(... "hi.txt" ...)`, then `read` and `write` of `hello` |

You'll likely see far fewer processes than the phone is really running. Android hides other users' processes from your app, and that's expected.

## 5. Incident Challenge (Break & Debug)

**Ticket:** *"My script works when I run it myself, but fails when another program starts it. The file definitely exists!"*

Create it:

```bash
cd "$HOME"
printf '#!/bin/bash\necho "service started"\n' > hello.sh
chmod +x hello.sh
```

- `printf`: writes text, turning `\n` into a new line.
- `#!`: the **shebang**, naming the program that should run the script.
- `chmod +x`: makes it executable.

Run it two ways:

```bash
./hello.sh
env -u LD_PRELOAD sh -c './hello.sh'
```

- `env -u LD_PRELOAD`: starts a command with that environment variable removed.
- `sh -c '...'`: runs the quoted text in a fresh shell.

If the first works and the second fails, you've reproduced the incident. If both work, tell me and we'll adapt it, because Termux's behavior varies by version. Now investigate:

```bash
env -u LD_PRELOAD strace -f -e trace=execve sh -c './hello.sh'
echo "LD_PRELOAD=$LD_PRELOAD"
ls -l hello.sh
head -n 1 hello.sh
ls -l /bin/bash
```

`-f` follows child processes. Without it you'd miss the failing `execve`.

**Answer these before asking me for the solution:**

1. Which system call failed, and with what error code?
2. The script exists, so **what** is actually missing?
3. What was `LD_PRELOAD` quietly doing for you?
4. How would you make the script work in both situations?

**Debugging method to remember:** read the error literally, then find which exact file or call it refers to. Don't assume.

## 6. Infra Career & Phone-vs-Laptop Note

| Topic | On the phone now | In real infrastructure |
|---|---|---|
| Isolation | Android app user and SELinux | VMs, namespaces, cgroups |
| Services | Started by hand | `systemd` units |
| Logs | Terminal output and files | `journalctl`, centralized logging |
| Visibility | Mostly your own processes | The whole system with `sudo` |
| Access | Through SSH on port 8022 | Through SSH on port 22, behind a VPN or bastion |

**Interview takeaway:** "A script can report 'No such file or directory' even though it exists, when its interpreter is missing. I trace `execve` and check the shebang line and the execution environment." You can only claim this once you've solved the incident yourself.

**Resume angle:** wait until you have several written-up incidents. "Installed Termux" isn't a proof point, but a clear root-cause log is.

**Push or move on?** Push through. This quirk teaches how Linux actually launches programs.

## 7. Lab State & Next Checkpoint

| Item | Value |
|---|---|
| Environment | Termux, unprivileged, reached over SSH |
| Phone IP | `PHONE_IP` (DHCP, may change) |
| SSH | Port 8022, key-only, alias `ssh poco` |
| Listening services | `sshd` only |
| Lab directory | `~/homelab/notes/` |
| Test files | `~/hi.txt`, `~/hello.sh` |
| Next | 1.1.2: Debian with `proot-distro`, and what `proot` fakes |

**Send me:**

1. The output of `cat ~/homelab/notes/baseline.txt`
2. The output of `id`, `pstree -s -p $$` and `readelf -l "$PREFIX/bin/bash" | grep interpreter`
3. The failing `execve` line from the incident
4. Your answers to the four incident questions (guesses are fine)
5. If you haven't sent them yet: the 1.0 checkpoint (your laptop OS, the phone's RAM and storage, and whether it's stock, unlocked or rooted)

I'll review them, then we'll start **1.1.2**.
