# Part 1: Chapter 1.2.2: Users, Permissions and Mounts

Markers: 📱 runs on the phone (through SSH), 💻 runs on the laptop. 🟢 beginner, 🟡 builder, 🔴 wizard.

You still haven't sent outputs from the earlier chapters, so I'm continuing on trust. Those outputs are what turn this into resume material, and I'll need them before Part 2.

## 1. Why This Matters & Mental Model

🟢 **Every file access is a question the kernel answers:** *"Is this process allowed to do this to that file?"* Most "Permission denied" mysteries come from not knowing which of four gates said no.

```mermaid
flowchart TD
    P["Process asks: open /path/file for writing"]
    G1{"Gate 1: Path walk<br/>x on every parent directory?"}
    G2{"Gate 2: Mount options<br/>ro? noexec? nosuid?"}
    G3{"Gate 3: Owner/group/other bits<br/>(rwx) allow it?"}
    G4{"Gate 4: SELinux policy<br/>allows this domain?"}
    OK["Success: file descriptor returned"]
    NO["Error: EACCES, EPERM, EROFS or ENOENT"]
    P --> G1
    G1 -->|yes| G2
    G1 -->|no| NO
    G2 -->|yes| G3
    G2 -->|no| NO
    G3 -->|yes| G4
    G3 -->|no| NO
    G4 -->|yes| OK
    G4 -->|no| NO
```

🟢 **Analogy:** entering a locked room in a building. You need to reach the right corridor (path), the building must be open (mount), your badge must match the door (permission bits), and security must also approve you (SELinux).

🟡 Today you'll learn to find which gate stopped you, using error codes, `namei -l`, `stat`, and `/proc/self/mountinfo`.

## 2. Linux & Systems Under the Hood

### Identity: UIDs and GIDs

🟢 The kernel only knows **numbers**: a user ID (UID) and group IDs (GIDs). Names like `root` are a convenience for humans.

🟡 On Android, each app gets its own UID, starting at 10000. A name like `u0_a123` means "user profile 0, app number 123", which is UID 10123. Verify with `id -u` instead of trusting that formula.

🔴 Every process carries a real, effective and saved UID, plus a list of supplementary groups. **Group membership is fixed when the process starts.** Adding yourself to a group doesn't affect already-running sessions, which is a classic interview question.

### The permission bits

🟢 Each file has three sets of read, write and execute: for the **owner**, the **group** and **everyone else**. `rwxr-x---` is `750` in octal, where r=4, w=2 and x=1.

🟡 The kernel checks in order and **stops at the first match**: if you're the owner, only the owner bits apply, even if "other" is more generous. Otherwise it checks the group, then other.

🟡 **For directories the bits mean something different:**

| Bit | On a file | On a directory |
|---|---|---|
| `r` | read contents | list the names inside |
| `w` | change contents | create, delete or rename entries |
| `x` | execute as a program | enter it, and reach things inside by name |

🟡 So `x` on a directory is the key to the whole path walk. Missing it on **any** parent blocks everything below.

### umask, and special bits

🟡 **umask** removes permissions from newly created files. With a umask of `022`, a new file defaults to `644` and a new directory to `755`.

🟡 Three special bits: **setuid** (run as the file's owner), **setgid** (run as the group, or on a directory, inherit its group) and **sticky** (on a directory, only the file's owner can delete it, as with `/tmp`).

🔴 setuid is why `sudo` and `passwd` can work. Here it won't help you become root, because the kernel ignores it on `nosuid` mounts and you can't make a file owned by root.

### Capabilities and SELinux

🔴 Root's power is split into **capabilities** like `CAP_NET_BIND_SERVICE`, `CAP_CHOWN` and `CAP_SYS_ADMIN`. Your Termux process has none that matter, which is why you can't bind port 22 or mount anything. The kernel shows them in `/proc/<PID>/status` as `CapEff`.

🔴 **SELinux** labels every process and file. Even with perfect permission bits, a policy can still say no, and you can't change it without real root.

### Mounts and their options

🟡 A mount attaches a filesystem to a directory and can carry options:

| Option | Effect |
|---|---|
| `ro` | read-only, so writes fail with `EROFS` |
| `nosuid` | setuid and setgid are ignored |
| `nodev` | device files are inert |
| `noexec` | files can't be executed, even with the `x` bit |

🟡 A **bind mount** shows one directory in a second place. **Shared storage** (`/sdcard`) typically sits on an emulation layer that fakes permissions, forbids symlinks, and mounts `noexec`. Verify on your own phone rather than trust me.

🔴 The truth about mounts is in `/proc/self/mountinfo`: mount ID, parent ID, device number, the root inside that filesystem, mount point, per-mount options, then a `-` separator, then filesystem type, source and super-block options.

### Error codes mean different things

| Error | Meaning |
|---|---|
| `ENOENT` | The name doesn't exist (or a parent is missing) |
| `EACCES` | Permission bits or path walk said no |
| `EPERM` | The operation itself is forbidden, such as `chown` without privilege |
| `EROFS` | The mount is read-only |
| `ENOEXEC` | Can't execute (bad format) |
| `ELOOP` | Too many symlink levels |

### What proot changes

🔴 `proot` fakes your identity, so Debian thinks you're root. But **the real kernel still sees your one Termux UID**. Real permission checks use that real identity. So what do you think happens when a fake non-root user tries to read a "root-only" file inside Debian? You'll test your prediction in the incident.

## 3. Step-by-Step Build

### Step 0: Safety first

- **Never run `chmod -R` or `chown -R` on `$HOME`, `~/.ssh` or any storage folder.** The 1.0 chapter showed what a wrong `~/.ssh` permission does to your login.
- Everything today stays in `~/lab/perm`. Keep a second SSH session open in another window as a safety net.
- Keep the phone on a hard surface, charging normally.

### Step 1: 💻 Connect

```bash
ssh poco
```

If you see `Connection refused`, open Termux on the phone and run `sshd`.

### Step 2: 📱 Who am I, really?

```bash
id
id -u
id -G
id -Z 2>&1
grep -E '^(Uid|Gid|Groups|CapEff|CapBnd)' /proc/self/status
ls -ldZ "$HOME" 2>&1
stat -c '%n owner=%U(%u) group=%G(%g) mode=%A (%a)' "$HOME" "$PREFIX"
```

| Part | Meaning |
|---|---|
| `id -u` / `-G` | Your numeric UID / all numeric group IDs |
| `id -Z` | SELinux label of this process. Errors are possible and fine. |
| `/proc/self/status` | The kernel's own record. `Uid` has four numbers: real, effective, saved and filesystem. |
| `CapEff` | Effective capabilities as a hex mask. All zeros means no special powers. |
| `ls -ldZ` | `-Z` adds the SELinux label |
| `stat -c` | Custom output: `%U`/`%u` owner name/number, `%A` symbolic mode, `%a` octal |

Check that your UID matches the `u0_aNNN` formula. Record your numbers.

### Step 3: 📱 Read and set permission bits

```bash
mkdir -p ~/lab/perm && cd ~/lab/perm
echo secret > f
stat -c '%A %a %n' f
chmod 600 f && stat -c '%A %a' f
chmod 640 f && stat -c '%A %a' f
chmod u=rwx,go= f && stat -c '%A %a' f
chmod g+r,o+x f && stat -c '%A %a' f
```

| Part | Meaning |
|---|---|
| `chmod 600` | Octal: owner read+write, nobody else anything |
| `u=rwx,go=` | Symbolic: set the user's bits exactly, and clear group and other |
| `g+r,o+x` | Add read to group and execute to other |

Fill in this table yourself as you go, using the outputs:

| Octal | Symbolic | Meaning in words |
|---|---|---|
| 600 | ? | ? |
| 640 | ? | ? |
| 700 | ? | ? |
| 755 | ? | ? |

### Step 4: 📱 Directory permissions

```bash
cd ~/lab/perm
mkdir -p d && echo inside > d/file
stat -c '%A %n' d d/file
chmod a-x d
ls d
cat d/file
chmod a+x,a-r d
ls d
cat d/file
chmod 755 d
```

| Part | Meaning |
|---|---|
| `a-x` | Remove execute for **a**ll |
| `a+x,a-r` | Add execute but remove read |

Write down the **exact error** for each of the four commands, and which of `ls` or `cat` worked each time. This is the most useful 30 seconds of the chapter.

### Step 5: 📱 umask

```bash
umask
umask -S
touch newfile; mkdir newdir
stat -c '%a %n' newfile newdir
(umask 077; touch private; mkdir privdir; stat -c '%a %n' private privdir)
```

| Part | Meaning |
|---|---|
| `umask -S` | Shows the mask symbolically |
| `( ... )` | A **subshell**, so the changed umask doesn't affect your main shell |

Why is `newfile` not `666`? Work it out: `666` minus your mask's bits.

### Step 6: 📱 Special bits

```bash
cd ~/lab/perm
touch prog && chmod u+s prog && ls -l prog
chmod g+s d && ls -ld d
mkdir shared && chmod 1777 shared && ls -ld shared
chmod u-s prog
```

| Part | Meaning |
|---|---|
| `u+s` | Sets setuid. Shown as `s` in the owner execute position. |
| `1777` | A leading `1` is the sticky bit, and `777` is full access for everyone |

🟢 Look at `ls -ld /tmp` in Debian later. It's `drwxrwxrwt`, where that final `t` is the sticky bit. A shared folder where everyone can write but only owners can delete is exactly what `/tmp` is.

### Step 7: 📱 Walk a path like the kernel

```bash
cd ~/lab/perm
mkdir -p a/b/c && echo deep > a/b/c/file
namei -l ~/lab/perm/a/b/c/file
```

- `namei -l` shows each component with its owner and permissions. You'll use this constantly in incidents.

### Step 8: 📱 Map the mounts

```bash
wc -l < /proc/self/mountinfo
findmnt -T "$HOME" 2>&1
findmnt -T "$PREFIX" 2>&1
grep -E ' (ro|rw)[, ]' /proc/self/mountinfo | head -n 5
awk '{print $9}' /proc/self/mountinfo | sort | uniq -c | sort -rn | head
mount | grep -E 'noexec|nosuid|sdcard|fuse' | head
```

| Part | Meaning |
|---|---|
| `wc -l <` | Counts lines |
| `findmnt -T path` | Finds the mount that holds this path |
| The `awk` line | Column 9 is often the filesystem type, but the position shifts when optional fields are present. Check the output looks like types, and tell me if it doesn't. |

If `findmnt` errors, tell me. `cat /proc/self/mountinfo | head -n 20` is the fallback. Write down: the filesystem type for `$HOME`, for `$PREFIX`, and whether either is `noexec`, `nosuid` or `nodev`.

### Step 9: 📱 Shared storage

🟡 This step needs your phone's screen. Run:

```bash
termux-setup-storage
```

Approve the storage permission prompt **on the phone**. Then:

```bash
ls -l ~/storage/ 2>&1
mkdir ~/storage/shared/labtest 2>&1
cd ~/storage/shared/labtest
echo '#!/bin/sh' > t.sh; echo 'echo ran' >> t.sh
chmod 755 t.sh; stat -c '%a %n' t.sh
./t.sh
sh t.sh
ln -s t.sh link 2>&1
chmod 600 t.sh; stat -c '%a %n' t.sh
cd ~ && rm -r ~/storage/shared/labtest
```

Read the commands before running them. The last line deletes **only** `labtest`, so check that path hasn't been mistyped.

Record each result: did `chmod 755` actually change the mode, did `./t.sh` run, did `sh t.sh` run, and did the symlink work? Compare with the same sequence inside `~/lab/perm`.

### Step 10: 📱 Permissions inside proot Debian

**Write your prediction first.** Then test:

```bash
proot-distro login debian
id
useradd -m -s /bin/bash lab
echo topsecret > /root/secret.txt
chmod 600 /root/secret.txt
ls -ld /root
ls -l /root/secret.txt
exit
```

Now log in **as** `lab` and try to read it:

```bash
proot-distro login debian --user lab
id
cat /root/secret.txt
ls /root
exit
```

| Part | Meaning |
|---|---|
| `useradd -m -s /bin/bash lab` | Creates user `lab` with a home folder and bash |
| `--user lab` | Logs in as that user. Options vary by version. Check `proot-distro login --help`. |

If `--user lab` fails, check the help for your version's syntax and tell me what it says. Also compare what `cat` does with what you predicted.

### Step 11: 📱 Mounts from inside proot

```bash
proot-distro login debian
cat /proc/self/mountinfo | head -n 15
findmnt 2>&1 | head
exit
```

Which paths here are the host's own, such as `/proc`, `/dev` and `/sys`? That matches the bind list from 1.1.2.

### Step 12: 💻 Save your work

```bash
cd ~/homelab-repo
mkdir -p notes
ssh poco 'cat ~/homelab/notes/baseline.txt' > notes/baseline.txt
git add -A && git commit -m "1.2.2 permissions and mounts notes"
```

On the phone, add a line to `~/homelab/notes/baseline.txt` with your UID, the filesystem types under `$HOME` and `/sdcard`, and whether shared storage honoured `chmod`.

## 4. Verify It Works

| Check | Expected |
|---|---|
| `id -u` | A number like `10xxx`, matching `u0_aNNN` |
| `CapEff` in `/proc/self/status` | Zero or very small |
| `chmod 640 f; stat -c %a f` | `640` |
| `chmod a-x d; cat d/file` | `Permission denied` |
| `chmod a+x,a-r d; ls d` | `Permission denied`, but `cat d/file` **works** |
| `umask` | Commonly `0077` or `0022` |
| `ls -l prog` after `u+s` | An `s` in the owner execute slot |
| `namei -l` | One line per path component |
| `findmnt -T $HOME` | Shows a filesystem and its options |
| Shared storage test | Likely: `chmod` has no effect, symlink fails, `./t.sh` fails |
| Debian `--user lab` test | Your recorded result, vs. your prediction |

## 5. Incident Challenge (Break & Debug)

Keep notes of the exact error text each time.

### Incident A: "Permission denied, but the file is world-readable"

*Ticket: "The file is `644`, but nobody can read it."*

```bash
cd ~/lab/perm
mkdir -p t1/t2 && echo hi > t1/t2/page.html
chmod 644 t1/t2/page.html
chmod a-x t1
cat t1/t2/page.html
ls -l t1/t2/page.html 2>&1
namei -l ~/lab/perm/t1/t2/page.html
chmod 755 t1
```

*Questions:*

1. Which component blocked access, and how did `namei -l` show it?
2. Why does `ls -l t1/t2/page.html` fail even though the file's own mode is fine?
3. Who often hits this in the real world? (Hint: a web server serving files from a home directory.)

### Incident B: "Which error is it?"

*Ticket: "The app log just says 'failed to open file'. What does each failure tell me?"*

Trigger each one and record the error text:

```bash
cd ~/lab/perm
cat nosuchfile
echo x > f; chmod 000 f; cat f; chmod 600 f
chown 0 f
touch /system/labtest
cat /proc/1/environ
```

| Error text | Which code is it? | Which gate stopped you? |
|---|---|---|
| (fill in) | ENOENT / EACCES / EPERM / EROFS | path, mount, bits or SELinux |

*Questions:* which of the five was a **mount** problem, which was **missing privilege**, and which could be SELinux or process isolation rather than the permission bits? Use the errors, not guesses. **Don't try to write to `/system` for real.** The point is that it should be refused.

### Incident C: "My script won't run from shared storage"

*Ticket: "It works in my home folder but not when I copy it to the phone's shared storage."*

Use your Step 9 results.

1. Which behaviours differed from your home folder?
2. Which gate was responsible: the mount options or something else?
3. Why would that make shared storage a bad place for a service's data, SSH keys or a database?
4. What did `sh t.sh` prove about the difference between `noexec` and a missing `x` bit?

### Incident D: "Fake users, real files"

*Ticket: "I made a user and locked a file to root, but the other user read it."*

Use your Step 10 result.

1. Was your prediction right?
2. Why did the permission bits not stop `lab`? Think about **whose identity the kernel really checks**.
3. How would that differ in a real container, or a VM?
4. For a real security boundary on this phone, what do the **Android app sandbox** and **SELinux** give you that `proot` users don't?

### Thought incident (no commands)

*Ticket: "I added the deploy user to the `www` group, but the app still gets 'Permission denied' on the shared directory."* The directory is `rwxrwx---`, group `www`. What's the most likely cause, and what are three ways to fix it? (Hint: when is a process's supplementary group list fixed?)

Send me what you find and I'll compare it with the answers.

## 6. Infra Career & Phone-vs-Laptop Note

| Topic | Phone (rootless) | Real infrastructure |
|---|---|---|
| Users | One real UID per app, fake users in proot | Many real users and groups |
| Privilege | Almost none (`CapEff` tiny) | `sudo`, capabilities, `setuid` tools |
| Mounts | Can't create or change them | `mount`, `fstab`, `systemd` mount units, per-service sandboxes |
| Boundaries | App sandbox and SELinux | Containers, VMs, LSM profiles |
| Debugging | `namei -l`, `stat`, error codes | The same, plus `auditd`, `getfacl` |

**When to move on to the laptop:** for real multi-user permission experiments, ACLs, `sudo` rules and real `mount` options, use a VM later in Part 5. On the phone, observe and read.

**Interview takeaways:**

- "I read the error code first: `ENOENT`, `EACCES`, `EPERM` and `EROFS` each point at a different layer."
- "Directory `x` is needed on every parent, so I use `namei -l` to find which component blocks access."
- "Supplementary groups are fixed at login, so group changes need a new session or service restart."
- "`proot` fakes UIDs but doesn't enforce them, so it's not a security boundary."

You can claim these honestly once you've worked the incidents yourself.

**Resume angle:** *"Diagnosed permission failures by distinguishing path-walk, mount-option, mode-bit and sandbox causes; documented that `proot` fake users aren't enforced by the kernel."* That second finding is a real, specific result, if your test confirms it.

**Push or move on?** Push through. The same four gates appear in every later chapter.

## 7. Lab State & Next Checkpoint

| Item | Value |
|---|---|
| Environments | Termux, plus Debian via `proot-distro` |
| Access | `ssh poco` (port 8022, key-only) |
| Listening services | `sshd` only |
| Lab folders | `~/lab/fs`, `~/lab/perm` (safe to keep until I've reviewed) |
| Debian users | `root` (fake), `lab` |
| Backup | `~/backups/debian-fresh.tar.gz` (taken before `lab` was created) |
| Laptop repo | `~/homelab-repo` |
| Next | 1.3.1: Sockets, ports and listening services |

**Send me:**

1. The output of Steps 2, 3 and 4 (identity, the permission table and the directory errors)
2. Your mount findings from Step 8 and your shared-storage results from Step 9
3. Your prediction and actual result from Step 10
4. Your answers and error text for Incidents A to D, and the thought incident (guesses are fine)
5. **Still outstanding:** the 1.1.1, 1.1.2 and 1.2.1 incident results, plus your phone's RAM and storage, `getprop ro.build.version.release`, and whether it's stock, unlocked or rooted

Then we'll start **1.3.1**.
