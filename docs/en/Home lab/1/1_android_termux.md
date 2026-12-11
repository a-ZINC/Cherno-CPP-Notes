# Part 1 — Chapter 1.1: Android, Termux and What Runs Underneath

*Roadmap sub-chapter 1.1.1*

## 1. Why This Matters & Mental Model

Your phone already runs a Linux kernel. Android just puts a very different **userspace** (the programs and libraries above the kernel) on top of it.

Termux is **not a virtual machine or an emulator**. It's an ordinary Android app that runs native ARM64 programs on your phone's kernel, inside the same sandbox rules as other apps.

```mermaid
flowchart TB
    HW["Hardware: Snapdragon 730G, RAM, flash"]
    K["Linux kernel<br/>processes, memory, files, sockets, SELinux"]
    N["Android native layer<br/>init, Bionic libc, /system"]
    Z["Zygote: starts app processes"]
    APP["Termux app<br/>its own Linux user ID"]
    SH["bash"]
    CMD["ps, cat, strace"]
    HW --- K
    K --- N
    N --> Z
    Z --> APP
    APP --> SH
    SH --> CMD
    CMD -.->|system calls| K
```

The idea to carry through the whole series is that **a "distro" is userspace. The kernel is a separate thing.**

## 2. Linux & Systems Under the Hood

**Kernel and system calls**

Programs can't touch hardware or files directly. They ask the kernel through **system calls**, such as `openat` (open a file), `read`, `write` and `execve` (replace this process with a new program).

**Users are the sandbox**

On a server, you might create one user for `nginx` and another for `postgres`. Android does the same with apps: each app gets its own user ID (UID), so Termux can't read your banking app's files. **SELinux** adds a second layer of rules on top of normal permissions.

**Bionic, not glibc**

Debian programs normally use the C library **glibc**. Android uses **Bionic**, with its own program loader. That's why a binary built for ARM64 Debian won't necessarily run directly in Termux.

**A different filesystem layout**

Normal Linux has `/usr`, `/etc` and `/tmp` for your tools. Termux can't write to the system's directories, so it keeps its own tree under `$PREFIX`:

| Normal Linux | Termux |
|---|---|
| `/usr/bin` | `$PREFIX/bin` |
| `/etc` | `$PREFIX/etc` |
| `/tmp` | `$PREFIX/tmp` |
| `/home/you` | `$HOME` |

**`/proc`**

`/proc` is a virtual filesystem. Its "files" aren't stored on disk; the kernel generates them when you read them. `/proc/<PID>/` describes one running process.

## 3. Step-by-Step Build

Nothing here needs root or flashes anything.

### Step 0: Care and safety

- **Battery:** keep the phone on a hard, ventilated surface. Stop using it as a lab if the back or screen starts lifting, which can mean a swollen battery.
- **Heat:** don't charge it under a pillow or in direct sun.
- **Power button:** check that it clicks reliably. Tell me if it doesn't, because that matters before any work in Part 2.

### Step 1: Install Termux

Install it from F-Droid or the project's GitHub releases. Those are the official sources listed by the project, not Google Play.

If you already have the Play version, **back up its files before removing it**, because uninstalling deletes them. The builds are signed with different keys, so one can't update over the other.

### Step 2: Update and install tools

```bash
pkg update
pkg upgrade
pkg install procps strace file binutils
```

| Part | Meaning |
|---|---|
| `pkg` | Termux's friendly wrapper around `apt` |
| `update` | Refreshes the list of available packages |
| `upgrade` | Installs newer versions of what you have |
| `install` | Adds the named packages |
| `procps` | `ps`, `top` and related tools |
| `strace` | Shows a program's system calls |
| `file` | Identifies file types |
| `binutils` | Includes `readelf`, for inspecting programs |

If an upgrade asks about replacing a config file, press Enter to accept the default.

### Step 3: Identify your machine

```bash
uname -srm
getprop ro.product.device
getprop ro.build.version.release
getprop ro.product.cpu.abi
id
```

- `uname`: asks about the kernel. `-s` is its name, `-r` its release and `-m` the machine architecture.
- `getprop`: reads an Android system property. These four lines of identity matter later, so don't assume them.
- `id`: shows your UID, groups and SELinux context.

### Step 4: Explore userspace

```bash
echo "$PREFIX"
echo "$HOME"
ls -ld /etc /usr /tmp
readelf -l "$PREFIX/bin/bash" | grep interpreter
```

- `echo`: prints a variable's value.
- `ls -l`: long listing. `-d` shows the directory itself, not its contents. An error for one of these paths is a useful observation.
- `readelf -l`: lists a program's loading instructions.
- `|`: sends one command's output into the next.
- `grep interpreter`: keeps the line naming the program loader.

### Step 5: Look at your own process

```bash
ps -o pid,ppid,user,stat,args
echo $$
ls -l /proc/$$/exe /proc/$$/fd
grep -E 'Name|State|^Pid|PPid|Uid|VmRSS' /proc/$$/status
```

- `ps -o`: chooses columns: process ID, parent ID, user, state and command line.
- `$$`: the current shell's PID.
- `exe`: a link to the program being run.
- `fd`: open file descriptors. `0` is input, `1` is output and `2` is errors.
- `grep -E`: enables extended patterns, so `|` means "or". `^` means "start of line".
- `VmRSS`: the memory currently held in RAM.

### Step 6: Watch system calls

```bash
cd "$HOME"
echo hello > hi.txt
strace -e trace=openat,read,write cat hi.txt
```

- `cd`: goes to your home directory.
- `>`: writes output to a file, **overwriting** it.
- `-e trace=...`: shows only those system calls.
- `cat hi.txt`: the program being watched.

You'll see some library loading first. Find the lines mentioning `hi.txt` and `hello`.

### Step 7: Start your lab notebook

```bash
mkdir -p ~/homelab/notes
{
  date -Is
  uname -srm
  getprop ro.product.device
  getprop ro.build.version.release
  free -h
  df -h "$HOME"
} > ~/homelab/notes/baseline.txt
cat ~/homelab/notes/baseline.txt
```

- `mkdir -p`: creates missing parent directories too.
- `{ ... }`: groups commands so one `>` captures all their output.
- `date -Is`: ISO timestamp, to the second.
- `free -h` and `df -h`: memory and disk space in readable units.

## 4. Verify It Works

| Check | Expected |
|---|---|
| `uname -srm` | `Linux`, a release likely starting `4.14` on stock-based firmware, then `aarch64` |
| `getprop ro.product.device` | `phoenix` or `phoenixin` |
| `id` | A UID like `u0_a123`, not `root` |
| `echo "$PREFIX"` | `/data/data/com.termux/files/usr` |
| `readelf` line | Mentions `/system/bin/linker64` |
| `/proc/$$/fd` | `0`, `1`, `2` pointing to a `/dev/pts/` terminal |
| `strace` | `openat(... "hi.txt" ...)`, then `read` and `write` of `hello` |

You'll probably see far fewer processes in `ps` than the phone is really running. Android hides other users' processes from your app.

## 5. Incident Challenge (Break & Debug)

**Ticket:** "My script works when I run it, but fails when another program launches it. The file definitely exists!"

Create it:

```bash
cd "$HOME"
printf '#!/bin/bash\necho "service started"\n' > hello.sh
chmod +x hello.sh
```

- `printf`: writes text, turning `\n` into a new line.
- `#!`: the "shebang", which names the program that should run the script.
- `chmod +x`: makes the file executable.

Run it both ways:

```bash
./hello.sh
env -u LD_PRELOAD sh -c './hello.sh'
```

- `env -u LD_PRELOAD`: starts a command with that environment variable removed.
- `sh -c`: runs the quoted text in a new shell.

The first should work and the second should fail. Now investigate:

```bash
env -u LD_PRELOAD strace -f -e trace=execve sh -c './hello.sh'
echo "$LD_PRELOAD"
ls -l hello.sh
head -n 1 hello.sh
```

`-f` follows child processes, and `head -n 1` prints the first line.

**Answer these before asking me for the solution:**

1. Which system call failed, and with what error code?
2. If `hello.sh` exists, **what** is actually missing?
3. What was `LD_PRELOAD` doing for you?
4. How would you fix the script so it works both ways?

## 6. Infra Career & Phone-vs-Laptop Note

| Topic | On the phone now | On the laptop later |
|---|---|---|
| Isolation | Android app UID and SELinux | VMs, namespaces, cgroups |
| Services | Started by hand | `systemd` units |
| Logs | Terminal output and files | `journalctl`, central monitoring |
| Visibility | Mostly your own processes | Whole system with `sudo` |

**Interview takeaway:** "A script can report 'No such file or directory' even when it exists. I trace `execve` and check the interpreter and execution environment." You can claim this once you've solved the incident.

**Resume angle:** wait until you have a few incidents written up. "Installed Termux" isn't a proof point; a clear root-cause log is.

**Push or move on?** Push through. This quirk teaches how Linux actually launches programs.

## 7. Lab State & Next Checkpoint

| Item | Current state |
|---|---|
| Environment | Termux, unprivileged |
| IP address | Not configured or recorded yet |
| Listening services we've added | None |
| Lab directory | `~/homelab/notes/` |
| Test files | `~/hi.txt`, `~/hello.sh` |
| Next | 1.1.2: Debian with `proot-distro` |

**Send me:**

1. The output of `cat ~/homelab/notes/baseline.txt`
2. The output of `id`
3. The failing `execve` line
4. Your answers to the four incident questions (guesses are fine)

I'll review them, then we'll start **1.1.2**.

Sources:
- [Termux: official install sources](https://github.com/termux/termux-app/discussions/4000)
