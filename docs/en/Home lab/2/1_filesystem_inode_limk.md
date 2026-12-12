# Part 1: Chapter 1.2.1: Filesystem Tree, Inodes and Links

*Numbering fix: I labeled the Debian chapter "1.2" by mistake. It was roadmap item 1.1.2. From here I'll follow the roadmap numbers, so this is 1.2.1.*

Markers: 📱 runs on the phone (through SSH), 💻 runs on the laptop. 🟢 beginner, 🟡 builder, 🔴 wizard.

## 1. Why This Matters & Mental Model

🟢 **Linux files aren't what they look like.** A file *name* and the file's *contents* are stored separately, and a number called an **inode** connects them. This one idea explains many "weird" problems: why `rm` can fail to free space, why a link breaks, and why moving a file is sometimes instant and sometimes slow.

🟢 **Analogy:** a library. The inode is the catalogue card (size, owner, where the pages are), the data blocks are the pages, and a directory is just a list of "name → card number".

```mermaid
flowchart LR
    D["Directory<br/>a table: name to inode number"]
    N1["name: a.txt"]
    N2["name: b.txt<br/>hard link"]
    N3["name: s.txt<br/>symlink, stores the text 'a.txt'"]
    I["Inode 4711<br/>size, owner, permissions, times, link count = 2"]
    B["Data blocks<br/>'hello inode'"]
    D --> N1
    D --> N2
    D --> N3
    N1 -->|"inode 4711"| I
    N2 -->|"inode 4711"| I
    I --> B
    N3 -.->|"looked up by name again"| N1
```

🟡 Three consequences you'll test today:

- A **hard link** is a second name for the same inode, so deleting one name doesn't delete the data.
- A **symlink** is a tiny file containing a path. It can break if that path stops existing.
- Data is freed only when the **link count is 0 and no process still has the file open**.

## 2. Linux & Systems Under the Hood

### The directory tree and the FHS

🟢 Everything hangs off one root, `/`. There are no drive letters. Debian follows the **Filesystem Hierarchy Standard**:

| Path | Purpose |
|---|---|
| `/etc` | System configuration |
| `/usr` | Installed programs and libraries |
| `/var` | Changing data: logs, databases, caches |
| `/home`, `/root` | User files |
| `/tmp` | Scratch space, cleared at times |
| `/proc`, `/sys` | Virtual views into the kernel (not stored on disk) |
| `/dev` | Device files |

🟡 You'll compare this with Termux, which uses `$PREFIX` instead because it can't write to `/usr`. That difference is why we built Debian.

### Mounts and filesystem types

🟢 Different storage can be attached ("mounted") at different points in one tree. Your phone's tree is a patchwork of several filesystem types.

🟡 Expect to see types such as `f2fs` or `ext4` for real storage, `tmpfs` for RAM-backed folders, `proc` and `sysfs` for kernel views, and `fuse` or `sdcardfs` for shared storage like `/sdcard`. Shared storage typically doesn't support symlinks, Unix permissions or executables, which is why you keep your lab in Termux's private home instead. Verify with the commands below rather than trusting me.

### What an inode holds

🟡 An inode stores the file's **metadata and the location of its data**, not its name. Typically:

- type (regular file, directory, symlink, device...) and permission bits
- owner and group
- size and block count
- timestamps: access, modify and change
- **link count**: how many names point here

🟡 `Modify` changes when the *contents* change. `Change` (ctime) changes when the *inode* changes, such as on `chmod`, rename or link. They are different, and tools that confuse them cause real bugs.

### Directories are files too

🟡 A directory is a special file that maps names to inode numbers. `.` is the directory itself and `..` is its parent, and both are real entries.

🔴 On many filesystems a directory's link count is `2 + number of subdirectories`, because it's named in its parent, by its own `.`, and by each child's `..`. Not every filesystem does this, so you'll check yours.

### Hard links, symlinks and `unlink`

🟢 `rm` doesn't "delete a file". It removes **one name**.

🟡 The system calls are `linkat` (add a name), `unlinkat` (remove a name), `symlinkat` (create a symlink) and `renameat2` (change a name atomically). On ARM64 only these `*at` forms exist, and the old `link` and `unlink` don't.

🔴 A rename within one filesystem is a single atomic directory update, so it's instant regardless of file size. Across two filesystems it fails with `EXDEV`, and `mv` falls back to copy, then delete, which is slow and not atomic.

🔴 Hard links can't cross filesystems (an inode number only means something inside its own filesystem) and can't point at directories. Symlinks can do both.

### Open files outlive their names

🟡 When a program opens a file, the kernel holds a reference to the **inode**, not the name. If you `rm` the name, the program keeps working and the space isn't freed until it closes the file or exits.

🔴 You can see this in `/proc/<PID>/fd/`, where the link target shows `(deleted)`. As long as the process lives, you can even copy the data back out of there.

### Why proot makes this interesting

🔴 `proot-distro` runs with a mode that emulates hard links using symlinks, because plain hard links may not be allowed in some Android setups. So hard links might behave differently in Debian than in Termux. You'll test this instead of assuming.

## 3. Step-by-Step Build

### Step 0: Safety and space

- Everything today stays inside `~/lab/fs` in Termux's private storage.
- **Never fill the phone's storage.** Check free space first, and keep it above 1 GB. The one big file we create is 200 MB.
- If any command asks you to delete something, read the path twice before pressing Enter.

### Step 1: 💻 Connect

```bash
ssh poco
```

If you see `Connection refused`, open Termux on the phone and run `sshd`.

### Step 2: 📱 Install tools

```bash
pkg install tree lsof util-linux
df -h "$HOME"
```

| Part | Meaning |
|---|---|
| `tree` | Draws directory trees |
| `lsof` | Lists which processes have which files open |
| `util-linux` | Adds `namei` and `findmnt` and others |
| `df -h` | Free space per filesystem, human-readable |

If a tool is unavailable, tell me which one and I'll give you an alternative. Don't skip ahead.

### Step 3: 📱 What is your storage made of?

```bash
awk '{print $3}' /proc/mounts | sort | uniq -c | sort -rn
stat -f -c 'type=%T blocksize=%S blocks=%b free=%f inodes=%c free_inodes=%d' "$HOME"
df -h "$HOME" "$PREFIX"
```

| Part | Meaning |
|---|---|
| `awk '{print $3}'` | Prints the third column of `/proc/mounts`, which is the filesystem type |
| `sort \| uniq -c \| sort -rn` | Counts each type and lists the most common first |
| `stat -f` | Asks about the **filesystem**, not a file |
| `%T` `%S` `%b` `%f` `%c` `%d` | Type name, block size, total blocks, free blocks, total inodes, free inodes |

🟡 Write down the filesystem type under `$HOME` and the inode counts. On some filesystems (including f2fs) the inode numbers may look odd or dynamic, and that's a result, not an error.

### Step 4: 📱 Tour the tree (Debian)

```bash
proot-distro login debian
apt install -y tree
ls -l /
ls -ld /bin /sbin /lib
tree -L 1 /
readlink -f /bin
exit
```

| Part | Meaning |
|---|---|
| `ls -l /` | Long listing of the root |
| `ls -ld` | `-d` lists the entry itself rather than a directory's contents |
| `tree -L 1` | Draws one level deep |
| `readlink -f` | Follows every symlink and prints the final real path |

🟢 In modern Debian, `/bin` and `/lib` are usually symlinks into `/usr`. You'll see `->` in the output.

Back in Termux, compare:

```bash
ls -l "$PREFIX"
tree -L 1 "$PREFIX"
```

### Step 5: 📱 Meet an inode

```bash
mkdir -p ~/lab/fs
cd ~/lab/fs
echo "hello inode" > a.txt
ls -li a.txt
stat a.txt
```

| Part | Meaning |
|---|---|
| `mkdir -p` | Creates the folder, and parents if needed |
| `cd` | Moves into it |
| `ls -li` | `-i` adds the inode number as the first column |
| `stat` | Prints the inode's contents |

Match each `stat` field to the list in section 2: `Inode`, `Links`, `Access: (mode)`, `Uid`, and the four timestamps (`Access`, `Modify`, `Change`, `Birth`). If `Birth` shows `-`, your filesystem doesn't record it.

### Step 6: 📱 Hard links

```bash
ln a.txt b.txt
ls -li
stat -c '%n inode=%i links=%h' a.txt b.txt
echo "more" >> b.txt
cat a.txt
rm a.txt
cat b.txt
stat -c '%n inode=%i links=%h' b.txt
```

| Part | Meaning |
|---|---|
| `ln a.txt b.txt` | Adds a second **name** for the same inode |
| `stat -c '...'` | Custom output. `%n` name, `%i` inode, `%h` hard-link count |
| `>>` | Appends |
| `rm a.txt` | Removes one **name** |

Before running the `rm`, predict what `cat b.txt` will do. Write the prediction down.

### Step 7: 📱 Symlinks

```bash
ln -s b.txt s.txt
ls -li
readlink s.txt
readlink -f s.txt
cat s.txt
rm b.txt
cat s.txt
ls -l
namei -l ~/lab/fs/s.txt
echo "back" > b.txt
cat s.txt
```

| Part | Meaning |
|---|---|
| `ln -s` | Creates a symbolic link, a small file whose content is a path |
| `readlink` | Prints what the link stores |
| `namei -l` | Walks a path one component at a time, showing each step |

Notice that the symlink has **its own inode number** and a different size. After `rm b.txt`, the link is *dangling*. Then recreating `b.txt` makes it work again, because a symlink is looked up **by name**, every time.

### Step 8: 📱 Directories

```bash
mkdir -p d/x d/y
ls -lai d
stat -c '%n links=%h' d d/x
find ~/lab/fs -maxdepth 2 -type d
```

| Part | Meaning |
|---|---|
| `ls -lai` | `-a` includes `.` and `..`, `-i` shows inodes |
| `-maxdepth 2` | Don't go deeper than two levels |
| `-type d` | Only directories |

Is `d`'s link count `2 + 2 = 4`? Record what you actually get. Then check that `.` inside `d` has the same inode as `d` itself, and `..` matches `~/lab/fs`.

### Step 9: 📱 Watch the system calls

```bash
cd ~/lab/fs
rm -f b.txt s.txt
echo data > t1
strace -f -e trace=file sh -c 'ln t1 t2; ln -s t1 t3; mv t2 t4; rm t3 t4' 2>&1 | grep -E 'link|rename|unlink'
```

| Part | Meaning |
|---|---|
| `rm -f` | Don't complain if files are missing |
| `-e trace=file` | Show system calls that take a filename |
| `sh -c '...'` | Runs the quoted sequence in one shell |
| `2>&1` | Sends error output (where `strace` writes) into the pipe |
| `grep -E` | Keeps only the lines mentioning link, rename or unlink |

Find the syscall behind each command: `ln`, `ln -s`, `mv` and `rm`. If `strace` fails with a permission error, tell me and we'll skip it, like in 1.1.1.

### Step 10: 📱 Repeat the hard link test inside Debian

```bash
proot-distro login debian
mkdir -p /root/lab && cd /root/lab
echo hello > a.txt
ln a.txt b.txt
ls -li
stat -c '%n inode=%i links=%h' a.txt b.txt
exit
```

Compare this carefully with Step 6. Do `a.txt` and `b.txt` share an inode? What does the link count say? Record exactly what you see.

### Step 11: 💻 Make your portfolio repo

On the laptop:

```bash
mkdir -p ~/homelab-repo/notes
cd ~/homelab-repo
git init
scp poco:~/homelab/notes/baseline.txt notes/
ssh poco 'stat -c "%n inode=%i links=%h" ~/lab/fs/*'
```

- `git init`: starts version control in this folder.
- `ssh poco '<command>'`: runs **one** command on the phone and returns, with no interactive shell.

From now on, every chapter's notes and incident logs go into this repo.

### Step 12: 📱 Write your notes

```bash
cat >> ~/homelab/notes/baseline.txt <<'EOF'
1.2.1 filesystem notes: home fs type = <fill in>, hard-link behaviour in Termux = <fill in>, in Debian = <fill in>
EOF
```

## 4. Verify It Works

| Check | Expected |
|---|---|
| `ls -li a.txt b.txt` after `ln` | Same inode number on both lines |
| `stat -c '%h' a.txt` after `ln` | `2` |
| `cat b.txt` after `rm a.txt` | Content still there, link count back to `1` |
| `readlink s.txt` | `b.txt` (the stored text) |
| `cat s.txt` after `rm b.txt` | `No such file or directory` |
| `ls -lai d` | `.` and `..` shown, each with its own inode |
| `strace` output | `linkat`, `symlinkat`, `renameat2` (or `renameat`), `unlinkat` |
| Debian hard-link test | May **differ** from Termux. Record what you see. |

## 5. Incident Challenge (Break & Debug)

Do these one at a time, and keep a copy of what you type and see.

### Incident A: "The disk is full, but there's nothing there"

*Ticket: "Free space keeps shrinking. I deleted the big file but I got nothing back."*

```bash
df -h "$HOME"
dd if=/dev/zero of=~/lab/fs/big.bin bs=1M count=200 status=none
df -h "$HOME"
sleep 600 < ~/lab/fs/big.bin &
echo "holder PID: $!"
rm ~/lab/fs/big.bin
df -h "$HOME"
du -sh ~/lab/fs
ls -l /proc/$!/fd
lsof -p $! 2>/dev/null | grep -i deleted
```

| Part | Meaning |
|---|---|
| `dd if=/dev/zero of=... bs=1M count=200` | Writes 200 blocks of 1 MiB zeros, making a 200 MB file |
| `sleep 600 < file &` | A background process that opens the file and holds it open for 10 minutes |
| `$!` | The PID of the most recent background job |
| `du -sh` | Space used by *files reachable by name* |

Notice how `df` and `du` disagree. Then recover from it:

```bash
cp /proc/$!/fd/0 ~/lab/fs/recovered.bin
ls -l ~/lab/fs/recovered.bin
rm ~/lab/fs/recovered.bin
kill $!
df -h "$HOME"
```

Space reporting on Android storage can lag by a few seconds, so wait briefly before checking again.

*Questions:*

1. Where did the space go, and why can't `du` see it?
2. What exact text told you the file was deleted but still open?
3. How is this the same bug as a log file that was rotated but a daemon still writes to it?
4. What are two ways to get the space back without rebooting?

### Incident B: "The link exists, but it says No such file"

*Ticket: "I moved a folder and now my links are broken, but only some of them."*

```bash
mkdir -p ~/lab/fs/data ~/lab/fs/links
echo ok > ~/lab/fs/data/f.txt
cd ~/lab/fs/links
ln -s ../data/f.txt rel
ln -s ~/lab/fs/data/f.txt abs
cat rel abs
readlink rel abs
cd ~/lab/fs
mkdir deep
mv links deep/
cat deep/links/rel
cat deep/links/abs
```

*Questions:*

1. Which one broke, and what does the stored path tell you?
2. Now rename `data` to `data_old`. Which breaks this time?
3. When is a relative symlink the better choice, and when an absolute one?
4. Why does `ls -l` show the link as fine even when it's broken, and what command would you use to find all broken links under a directory? (Look at `find -xtype l`.)

### Incident C: "Hard links behave differently here"

*Ticket: "The same commands give different results in two environments."*

Using your Step 6 and Step 10 output:

1. Did `a.txt` and `b.txt` share an inode in both places?
2. What does that suggest about how `proot-distro` implements `ln`?
3. Which environment would you trust if you were building a backup tool that depends on hard links, and why?

### Thought incident (no commands, don't create the problem)

*Ticket: "A server says `No space left on device`, but `df -h` shows 40% free."* What is your first command, and what does it check? You can run `df -i "$HOME"` read-only to see your own numbers. **Don't try to exhaust inodes on the phone's real storage.**

Send me what you see and I'll compare it with the answers.

## 6. Infra Career & Phone-vs-Laptop Note

| Topic | Phone (rootless) | Real infrastructure |
|---|---|---|
| Filesystems | Mostly f2fs/ext4 plus FUSE for shared storage | ext4, XFS, ZFS, with LVM underneath |
| Mounts | Can't mount anything yourself | `mount`, `/etc/fstab`, `systemd` mount units |
| Hard links | Emulated in proot, real in Termux | Used by backup tools like `rsnapshot` |
| Inode inspection | `stat`, `df -i` only | `debugfs`, `tune2fs`, `xfs_info` |

**When to move on to the laptop:** inode exhaustion, filesystem repair, `fsck` and mount options all need real block devices. We'll do those in 5.4 (LVM and ZFS). On the phone, observe and read only.

**Interview takeaways:**

- "`df` and `du` disagree when a deleted file is still held open. I find the holder with `lsof` or `/proc/<pid>/fd`."
- "A hard link is another name for the same inode, a symlink is a path stored in a file, and rename across filesystems is copy plus delete."
- "`No space left on device` with free blocks means inode exhaustion, so I run `df -i`."

You can claim these honestly once you've solved the incidents yourself.

**Resume angle:** *"Diagnosed a space leak caused by a deleted-but-open file using `/proc` and `lsof`; documented hard-link behaviour differences between native and `proot` environments."* Both are real findings you'll have in your repo.

**Push or move on?** Push through. Inodes, links and open files are core Linux.

## 7. Lab State & Next Checkpoint

| Item | Value |
|---|---|
| Environments | Termux, plus Debian via `proot-distro` |
| Access | `ssh poco` (port 8022, key-only) |
| Listening services | `sshd` only |
| Lab folder | `~/lab/fs` (keep it until I've reviewed your outputs) |
| Backup | `~/backups/debian-fresh.tar.gz` |
| Laptop repo | `~/homelab-repo` |
| Next | 1.2.2: Users, permissions and mounts |

**Send me:**

1. The output of Steps 3, 5, 6, 7 and 8 (filesystem type, inode counts, `stat` and the link results)
2. The syscall lines from Step 9, and your Debian hard-link output from Step 10
3. Your findings and answers for Incidents A, B and C (guesses are fine)
4. Your answer to the thought incident
5. Still outstanding from earlier chapters: the 1.1.1 and 1.1.2 incident results, plus your phone's RAM, storage, `getprop ro.build.version.release`, and whether it's stock, unlocked or rooted

Then we'll start **1.2.2**.
