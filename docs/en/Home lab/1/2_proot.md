# Part 1: Chapter 1.2: Debian in Your Pocket with `proot-distro`

*Roadmap sub-chapter 1.1.2. You didn't send the 1.1.1 outputs, so I'm treating "Next" as a go-ahead. Send them when you can, because your incident answers are what turn this into resume material.*

Markers: 📱 runs on the phone (through SSH), 💻 runs on the laptop. 🟢 beginner, 🟡 builder, 🔴 wizard.

## 1. Why This Matters & Mental Model

🟢 Termux gives you Linux-like tools, but with Android's quirks. A normal Debian gives you the real layout (`/etc`, `/usr`, `apt`) that tutorials and servers assume. `proot-distro` lets Debian run inside Termux **without root**.

🟡 **Important:** this is not a virtual machine. There's no second kernel. Debian's programs run on **the same Android kernel** you saw in 1.1.1, and `proot` tricks them into believing they're in a normal system.

```mermaid
flowchart TB
    K["Android Linux kernel (one kernel only)"]
    T["Termux processes"]
    P["proot (the interpreter)"]
    D["Debian programs<br/>bash, apt, ps"]
    FS["Debian files on disk<br/>under Termux's private data"]
    K --- T
    T --> P
    P -->|"ptrace: intercepts system calls"| D
    P -->|"rewrites paths: / becomes Debian's folder"| FS
    D -.->|"system calls"| P
    P -.->|"modified calls"| K
```

🟢 **Analogy:** a hotel concierge who rewrites every request. When Debian asks for `/etc/passwd`, the concierge quietly fetches a different file from a different shelf, and Debian never knows.

**What you'll gain:** a real Debian environment, which you'll use for Caddy, AdGuard Home and Forgejo in later chapters.

**What you won't gain:** real root, `systemd`, mounts, containers or namespaces. We'll see exactly why, and Part 2 is where those become real.

## 2. Linux & Systems Under the Hood

### chroot, and why proot exists

🟢 A **chroot** changes what a program thinks is the top of the filesystem (`/`). Put a Debian folder at the top, and the program sees only Debian.

🟡 The `chroot` system call requires root, and your Termux user isn't root. `proot` gets the same effect **in user space** instead.

🔴 `proot` uses **`ptrace`**, the same system call debuggers use. It attaches to your program and pauses it at every system call. When the program calls `openat("/etc/passwd")`, `proot` rewrites the path argument to `<rootfs>/etc/passwd`, lets the call continue and may fix up the result. That's why it works without privileges, and also why it's slower.

### "Root" that isn't root

🟢 Inside Debian you'll see yourself as `root`, but this is a costume. You can't do anything real root can.

🔴 `proot -0` intercepts calls like `getuid()` and returns `0`, and it fakes `chown` so file ownership appears to work. The kernel still sees your ordinary Termux user, so actions needing real privilege (mounting, raw networking and so on) fail.

### What gets shared with the host

🟡 `proot-distro` binds some of the host's directories into the guest. Typically that includes `/dev`, `/proc`, `/sys` and a few others. You're looking at the **same** `/proc` as Termux, which is why Debian's `ps` doesn't show an isolated process list. Isolation (namespaces) arrives in Part 2.

### Tracing the tracer

🔴 A process can only have **one** tracer at a time. Debian programs are already being traced by `proot`, so `strace` inside Debian generally can't attach to them. Remember this for the incident section.

### Images, not tarballs

🟡 Version 5 changed how it works. It no longer ships a fixed list of distros. Instead it installs from **container images** (the same format Docker uses), and `debian` is an alias for the official Debian image. As of my check, the latest release was 5.11.0 from 1 December, but verify yours. Many online tutorials describe the older behavior.

🟡 Because those are *minimal* images, expect Debian to come with very few tools. No `ps`, no `ip`, no `nano`. That's normal, and we'll add them.

## 3. Step-by-Step Build

### Step 0: Safety and space

- Keep the phone on a hard surface, charging normally. Installs and `apt` upgrades make the CPU work hard and the phone warm.
- Debian needs several hundred MB, and more once you add tools. Check space first.

### Step 1: 💻 Connect

```bash
ssh poco
```

If you see `Connection refused`, open Termux on the phone and run `sshd`.

### Step 2: 📱 Check disk space and install `proot-distro`

```bash
df -h "$HOME"
pkg update && pkg upgrade
pkg install proot-distro
pkg show proot-distro | grep -i '^version'
proot-distro help
```

| Command | Meaning |
|---|---|
| `df -h "$HOME"` | Free space on the disk holding your home. Aim for at least 2 GB free. |
| `pkg show ... \| grep -i '^version'` | Shows the installed package version. `-i` ignores case. |
| `proot-distro help` | Lists commands, which differ between versions |

If a command in this chapter errors with "unknown command", read `proot-distro help` and tell me what yours lists.

### Step 3: 📱 Install Debian

```bash
proot-distro install --help
proot-distro install debian
```

- The first line is reading, not doing. Always check how your version's `install` expects arguments.
- The second downloads the image and unpacks it, which can take a few minutes. A large download over weak Wi-Fi may stall, so keep the phone close to the router.

If it ends with an error like **"Unauthorized ... does not exist or is a private image"**, that was reported by someone in June 2026 even though the network worked fine. Retry once, check your connection, and send me the full message. Don't try random fixes.

Then confirm it exists:

```bash
proot-distro list
```

### Step 4: 📱 Log in

```bash
proot-distro login debian
```

Your prompt should change. You're now **inside** Debian. Check the costume:

```bash
cat /etc/os-release
whoami
id
uname -srm
echo "$$"
```

| What to notice | Why |
|---|---|
| `os-release` says Debian | The userspace is Debian's |
| `whoami` says `root` | The costume from proot |
| `uname` still shows the Android kernel | One kernel, as predicted |

### Step 5: Debian: install the tools

Still inside Debian:

```bash
apt update
apt install -y procps iproute2 iputils-ping curl ca-certificates nano less file psmisc dnsutils
```

| Part | Meaning |
|---|---|
| `apt update` | Refreshes package lists. It installs nothing. |
| `apt install -y` | Installs packages. `-y` answers "yes" automatically. |
| `procps` | `ps`, `top`, `free` |
| `iproute2` | The modern `ip` and `ss` commands |
| `iputils-ping` | `ping`. It may not work without real privileges. |
| `curl`, `ca-certificates` | HTTP client and the trust list for HTTPS |
| `nano`, `less` | Editor and pager |
| `file`, `psmisc` | File identification and `pstree` |
| `dnsutils` | `dig`, for DNS debugging later |

Some `apt` messages about "unable to set locale" or "systemd" are common in this setup. If something fails with an actual `E:` error line, send me that line.

### Step 6: Debian: look around

```bash
ps -ef
pstree -p
ls -l /proc/$$/exe
cat /proc/self/cmdline | tr '\0' ' '; echo
mount | head
ip addr
ss -tlnp
```

| Command | What to look for |
|---|---|
| `ps -ef` | Probably few processes, and no `init` or `systemd` as PID 1 |
| `pstree -p` | Your shell appears near the top of its own small tree |
| `ls -l /proc/$$/exe` | Points to a path that proot has rewritten |
| `mount \| head` | Odd or limited output. There's no real mount namespace. |
| `ip addr` | May show limited interface information |
| `ss -tlnp` | Listening sockets. You should see none we've added yet. |

🟢 If some of these are empty or error out, that's the lesson. You're seeing the limits of a rootless setup.

Exit back to Termux:

```bash
exit
```

### Step 7: 📱 Look at it from the outside

Back in Termux:

```bash
proot-distro login debian -- sleep 300 &
sleep 1
pstree -s -p $(pgrep -n proot)
proot-distro ps
```

| Part | Meaning |
|---|---|
| `login debian -- sleep 300` | Runs one command inside Debian and exits. Everything after `--` is the command. |
| `&` | Runs it in the background so you keep your prompt |
| `pgrep -n proot` | Finds the newest `proot` process ID |
| `pstree -s -p` | Draws that process's ancestry and children |
| `proot-distro ps` | Lists tracked sessions, if your version has this command |

Compare this with what Debian showed you from the inside. The outside view shows `proot` as the real parent of the "Debian" program, and that's the concierge.

Clean up:

```bash
pkill -f 'sleep 300'
```

- `-f`: matches the whole command line, not just the program name.

### Step 8: 📱 Where does Debian live?

```bash
ls -d "$PREFIX"/var/lib/proot-distro/installed-rootfs/* 2>/dev/null
du -sh "$PREFIX"/var/lib/proot-distro/installed-rootfs/debian
```

- `du -sh`: disk usage, summarized and human-readable.

If the path doesn't exist in your version, run `proot-distro help` and look for where it keeps installs. Don't guess. The important idea is that **Debian is just a folder** you can inspect and back up.

### Step 9: 📱 Make a backup

```bash
mkdir -p ~/backups
proot-distro backup --output ~/backups/debian-fresh.tar.gz debian
ls -lh ~/backups
```

- `--output`: names the file to write.
- `ls -lh`: long listing with human-readable sizes.

A backup you've never restored is only a hope. We'll test restoring in a later chapter, but make this one now, because it saves you from a bad experiment.

### Step 10: 💻 Add a one-step login

Add this to your laptop's `~/.ssh/config` entry, or just use this shortcut:

```bash
ssh -t poco 'proot-distro login debian'
```

- `-t`: asks for an interactive terminal. Without it, you may get a broken prompt.

### Step 11: Update your notes

On the phone, in Termux:

```bash
cat >> ~/homelab/notes/baseline.txt <<'EOF'
Debian via proot-distro installed. Backup: ~/backups/debian-fresh.tar.gz
EOF
```

## 4. Verify It Works

| Check | Expected |
|---|---|
| `proot-distro list` | Debian shown as installed |
| Inside Debian: `cat /etc/os-release` | Debian |
| Inside Debian: `whoami` | `root` (fake) |
| Inside Debian: `uname -srm` | The same Android kernel as in Termux |
| `apt install` | Finished without `E:` errors |
| Outside: `pstree -s -p $(pgrep -n proot)` | `proot` is the parent of the Debian process |
| `ls -lh ~/backups` | A `.tar.gz` file with a sensible size |

## 5. Incident Challenge (Break & Debug)

Make sure your backup from Step 9 exists first, because this chapter deliberately breaks things.

**Incident A: "Name resolution fails"**

*Ticket: "`apt update` says it can't resolve any hosts, but Wi-Fi works fine in Termux."*

Break it inside Debian:

```bash
cp /etc/resolv.conf /root/resolv.conf.bak
echo "nameserver 203.0.113.1" > /etc/resolv.conf
apt update
```

(`203.0.113.1` is a reserved example address that won't answer.) Now investigate:

```bash
cat /etc/resolv.conf
getent hosts deb.debian.org
dig +time=2 +tries=1 deb.debian.org
dig +time=2 +tries=1 @1.1.1.1 deb.debian.org
```

- `getent hosts`: resolves names the way ordinary programs do.
- `dig @server`: asks a specific DNS server directly.
- `+time=2 +tries=1`: wait 2 seconds and try once, so you aren't waiting a minute.

Restore it with `cp /root/resolv.conf.bak /etc/resolv.conf`.

*Questions:* how could you prove the network works while DNS doesn't? And did the error message name the real cause, or just a symptom?

**Incident B: "strace can't see my program"**

*Ticket: "I can't trace a program running inside the Debian environment."*

Inside Debian:

```bash
apt install -y strace
strace -e trace=openat cat /etc/hostname
```

Read the error. Then **outside** in Termux, try tracing `proot-distro` itself, or the `cat` on its own, and compare.

*Questions:* why did it fail inside, and what does this say about how proot works? Which layer would you need to trace to see what Debian programs are really doing?

**Incident C: "Why can't I just do that?"**

Inside Debian, try these one at a time and record the exact error each time:

```bash
mount -t tmpfs none /mnt
ping -c1 1.1.1.1
systemctl status
unshare --pid --fork sh -c 'echo $$'
```

*Questions:* for each failure, which kernel feature was missing, and was the limit from Android, from your lack of real root, or from proot? Don't answer from memory, use the error text.

Send me what you find and I'll compare it with the answers.

## 6. Infra Career & Phone-vs-Laptop Note

| Topic | proot Debian on phone | Real infrastructure |
|---|---|---|
| Isolation | Path rewriting only, one shared kernel | Containers (namespaces and cgroups) or full VMs |
| Root | Fake, a costume | Real root, or carefully limited privileges |
| Init system | None. Run services by hand. | `systemd` as PID 1 |
| Speed | Slower, from `ptrace` on every call | Native |
| Backup | A tarball of one folder | Snapshots, image registries |

**When to move on to the laptop:** if a task needs real `mount`, namespaces or `systemd`, don't force it here. Part 2 (rooted phone) or Part 5 (laptop VMs) is the right place.

**Interview takeaway:** "I can explain the difference between `chroot`, `proot`, a container and a VM, in terms of what the kernel is actually doing, and I know why `strace` can't nest under `ptrace`." You can honestly say this only after Incident B.

**Resume angle:** *"Ran a Debian userspace on a non-rooted ARM64 phone with `proot`, documented its isolation limits and failure modes."*

**Push or move on?** Push through. It teaches the basis for containers.

## 7. Lab State & Next Checkpoint

| Item | Value |
|---|---|
| Environment | Termux plus Debian (proot) |
| Reached via | `ssh poco`, then `proot-distro login debian` |
| Phone IP | `PHONE_IP` (DHCP) |
| SSH | Port 8022, key-only |
| Listening services | `sshd` only |
| Backup | `~/backups/debian-fresh.tar.gz` |
| Next | 1.2.1: Filesystem tree, inodes and links |

**Send me:**

1. Your `proot-distro` version and the output of `proot-distro list`
2. Output of `cat /etc/os-release` and `uname -srm` from inside Debian
3. The `pstree -s -p $(pgrep -n proot)` output from the outside
4. The exact errors from Incident B and from each command in Incident C
5. Answers to the Incident A questions (guesses are fine)
6. Still outstanding from earlier: the 1.1.1 outputs, your phone's RAM and storage, `getprop ro.build.version.release`, and whether it's stock, unlocked or rooted

Then we'll start **1.2.1**.

Sources:
- [proot-distro v5.0.2 release notes](https://newreleases.io/project/github/termux/proot-distro/release/v5.0.2)
- [proot-distro releases (5.11.0)](https://github.com/termux/proot-distro/releases)
- [proot-distro issue #692](https://github.com/termux/proot-distro/issues/692)
