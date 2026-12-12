# Fixing the Gap, and Chapter 1.0: Lab Access

You're right. I assumed you'd type every command on the phone, which is slow and tedious, and real infrastructure work is done remotely anyway. So there are two changes from here on.

**1. New first step, 1.0: Lab Access.** You'll control the phone from your laptop before anything else. Chapter 1.1 will be reissued afterwards so you run it from the laptop. Your baseline notes carry over, so no work is wasted.

**2. Every chapter now has three depth levels, so you can read as deep as you like:**

| Marker | Level | What you get |
|---|---|---|
| 🟢 | **Beginner** | Plain English and analogies, assuming no background |
| 🟡 | **Builder** | What each flag and config line does, and why |
| 🔴 | **Wizard** | The kernel and protocol mechanics underneath |

Every command is also labelled **📱 phone** or **💻 laptop**, with expected output and what common errors mean.

---

# Part 1 — Chapter 1.0: Lab Access — Control Your Phone From Your Laptop

## 1. Why This Matters & Mental Model

🟢 **Plain English:** SSH (Secure Shell) is a way to type commands on your laptop that run on the phone. Your laptop's screen and keyboard become the phone's terminal, and everything between them is encrypted.

Two programs are involved:

- **`sshd`** (the server) runs on the phone and listens for connections.
- **`ssh`** (the client) runs on your laptop and connects to it.

```mermaid
flowchart LR
    subgraph L["💻 Laptop"]
        C["ssh client<br/>private key"]
    end
    R["Wi-Fi router"]
    subgraph P["📱 POCO X2 (Termux)"]
        S["sshd on port 8022<br/>public key"]
        B["bash"]
    end
    C -->|"TCP, encrypted"| R --> S --> B
```

**Why this is a good first step for a career:**

- Every server you'll ever touch is administered over SSH.
- This chapter teaches key authentication, trust on first use, and diagnosing "refused" vs. "timed out" vs. "permission denied". These show up in real incidents constantly.

### Mini glossary

| Term | Meaning |
|---|---|
| **IP address** | A device's address on a network, like `192.168.1.23` |
| **Port** | A numbered door on a device. One IP can run many services |
| **Socket** | An IP and port pair a program talks through |
| **Public / private key** | A matched pair. The public half goes on servers, and the private half never leaves your laptop |
| **Host key** | The server's own identity, so you know you're talking to the right phone |

## 2. Linux & Systems Under the Hood

**Ports below 1024 are privileged**

🟢 Port 22 is the standard SSH port, but ordinary users on Linux can't open ports below 1024. Termux isn't root, so its `sshd` uses **8022** instead.

🔴 In the kernel, binding a port below 1024 requires the `CAP_NET_BIND_SERVICE` capability. Android apps don't have it. A listening socket is a file descriptor made by `socket()`, `bind()` and `listen()`, and `accept()` returns one new descriptor per client.

**Keys instead of passwords**

🟢 A password can be guessed or stolen. A key pair is a long mathematical secret. The phone stores your *public* key and asks your laptop to prove it holds the matching *private* key, without ever sending it.

🟡 We'll use **ed25519**, a modern, small and fast key type. `ssh` reads your private key from `~/.ssh/`, and `sshd` checks `~/.ssh/authorized_keys` on the phone.

🔴 The server sends a challenge, and the client signs it with the private key. The server verifies the signature with the stored public key. The key itself never crosses the network.

**Trust on first use**

🟢 The first time you connect, `ssh` shows the server's fingerprint and asks if you trust it. If you say yes without checking, an attacker on the network could impersonate your phone. We'll compare the fingerprint properly.

🔴 After you accept, the fingerprint is stored in `known_hosts`. If it changes later, `ssh` warns loudly.

**Strict permissions**

🟡 `sshd` refuses to use `authorized_keys` if the file or its directory is writable by others. The default `StrictModes yes` setting stops other users from slipping in their own keys. This will be our third incident.

**Error messages tell you where the problem is**

| Message | Meaning |
|---|---|
| `Connection refused` | The phone replied "nothing is listening here" (TCP `RST`) |
| `Connection timed out` | No reply at all: wrong IP, different network, firewall or the phone is asleep |
| `Permission denied (publickey)` | Network is fine, but authentication failed |

## 3. Step-by-Step Build

### Step 0: Preflight

- Put the phone and laptop on the **same Wi-Fi**.
- Some routers have **"AP isolation"** or put devices on a "guest" network. That blocks laptop-to-phone traffic, and no setting on your side fixes it.
- Keep the phone plugged into a good charger on a hard surface, because SSH sessions keep it awake.

### Step 1: 📱 Install and start `sshd`

```bash
pkg install openssh
whoami
passwd
ssh-keygen -A
sshd
termux-wake-lock
```

| Command | What it does |
|---|---|
| `pkg install openssh` | Installs both `ssh` and `sshd` |
| `whoami` | Prints your Termux username, like `u0_a123`. **Write it down.** |
| `passwd` | Sets a temporary password for the first login. We'll disable passwords later. |
| `ssh-keygen -A` | Creates any missing host keys. It does nothing if they already exist. |
| `sshd` | Starts the server in the background on port 8022 |
| `termux-wake-lock` | Asks Android not to sleep the CPU while Termux runs |

Check it's running:

```bash
pgrep -a sshd
```

- `pgrep`: searches running processes by name. `-a` shows the full command line.

### Step 2: 📱 Find the phone's IP address

Try these in order and stop at the first that works:

1. **Settings:** Wi-Fi → tap your network (the "i" or gear icon) → look for the IP address.
2. **Terminal:**
   ```bash
   pkg install net-tools
   ifconfig wlan0
   ```
   Look for `inet 192.168.x.x`. `wlan0` is the Wi-Fi interface.
3. **Router admin page:** look at the connected devices list.

If your router allows it, make a **DHCP reservation** for the phone later so its IP stops changing. If it doesn't, we'll just re-check the IP when needed.

### Step 3: 💻 First connection, with the fingerprint check

Open a terminal: **PowerShell** on Windows (Windows 10 and 11 include `ssh`), or Terminal on Linux and macOS.

```bash
ssh -p 8022 USERNAME@PHONE_IP
```

Replace `USERNAME` with your `whoami` result and `PHONE_IP` with the address from Step 2.

- `-p 8022`: the port to connect to. It's lowercase for `ssh` but uppercase `-P` for `scp`.

It will show a fingerprint like `SHA256:abc...` and ask you to continue. **Before you type yes**, run this on the phone (📱):

```bash
ssh-keygen -lf $PREFIX/etc/ssh/ssh_host_ed25519_key.pub
```

- `-l`: print the fingerprint. `-f`: read it from this file.

If the two fingerprints match, type `yes`, then your password. A Termux prompt means success.

### Step 4: 💻 Create a key and install it on the phone

🟡 On the laptop (all systems):

```bash
ssh-keygen -t ed25519 -C "laptop-homelab"
```

- `-t ed25519`: the key type.
- `-C`: a label, so you can recognize the key later.

Press Enter for the default location. **Use a passphrase.** It protects the key if your laptop is stolen.

Print the **public** key (never the private one) so you can copy it:

- **Windows:** `type $env:USERPROFILE\.ssh\id_ed25519.pub`
- **Linux or macOS:** `cat ~/.ssh/id_ed25519.pub`

It's a single line starting with `ssh-ed25519`. Copy the entire line.

In your existing SSH session (📱), install it:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo 'PASTE_THE_PUBLIC_KEY_LINE_HERE' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
cat ~/.ssh/authorized_keys
```

| Command | What it does |
|---|---|
| `chmod 700 ~/.ssh` | Only you can enter this directory |
| `>>` | **Appends** to the file. A single `>` would overwrite it. |
| `chmod 600` | Only you can read and write the key file |

The pasted line must be one line, in single quotes. The final `cat` should show your key and nothing broken.

*(Linux and macOS shortcut: `ssh-copy-id -p 8022 USERNAME@PHONE_IP` does the same job.)*

### Step 5: 💻 Test key login and add a shortcut

Open a **new** terminal window and try:

```bash
ssh -p 8022 USERNAME@PHONE_IP
```

It should ask for your key passphrase, not the account password. Next, create a shortcut. Edit this file, creating it if needed (`~/.ssh/config` on Linux and macOS, `C:\Users\YOU\.ssh\config` on Windows):

```
Host poco
    HostName PHONE_IP
    Port 8022
    User USERNAME
    IdentityFile ~/.ssh/id_ed25519
```

Now `ssh poco` is all you need. Every line is a default that `ssh` applies when you use the name `poco`.

### Step 6: 📱 Turn off password login

**Keep your existing session open.** Never close your only way in until you've proved the new way works.

```bash
grep -n -i 'passwordauthentication' $PREFIX/etc/ssh/sshd_config
```

- `grep -n -i`: search, show line numbers, ignore case.

If a line says `PasswordAuthentication yes`, edit that line (`nano $PREFIX/etc/ssh/sshd_config`, installing `nano` with `pkg install nano` if needed) to `no`. If there's no uncommented line, add `PasswordAuthentication no` at the end. Then check what `sshd` actually uses and restart it:

```bash
$PREFIX/bin/sshd -T | grep -i passwordauthentication
pkill sshd
sshd
```

- `sshd -T`: prints the effective configuration without starting the server. Trust this over the file.
- `pkill sshd`: stops `sshd`. Your existing session usually survives because it's a separate process.

Now, from a second laptop window, `ssh poco` must still work, and a deliberate password attempt (`ssh -o PubkeyAuthentication=no poco`) must be refused.

### Step 7: 💻 Moving files and a Wizard preview

**🟡 Copy files**

```bash
scp -P 8022 localfile.txt USERNAME@PHONE_IP:~/
scp -P 8022 USERNAME@PHONE_IP:~/homelab/notes/baseline.txt .
```

`scp` copies over SSH. The `.` means "here". Capital `-P` sets the port, which is the opposite of `ssh`.

**🔴 Tunnels (a preview for later chapters)**

```bash
ssh -L 8080:localhost:3000 poco
```

This makes your laptop's port 8080 reach port 3000 *on the phone*, which is useful for services you don't want exposed to the whole network. We'll use it with Caddy and Forgejo.

### Step 8: Keep it alive

- `sshd` stops when Termux is killed and **doesn't start itself** after a phone reboot. For now, open Termux and run `sshd`. Automating this comes in 1.4.3.
- On MIUI, battery savers are aggressive. Check Settings → Apps → Manage apps → Termux and set **Battery saver → No restrictions**, and enable **Autostart**.
- Run `getprop ro.build.version.release` and tell me the result. On Android 12 and later, there's another background process killer we'll have to handle.

### Step 9: 💻 Record it in your lab notebook

```bash
cat >> ~/homelab/notes/baseline.txt <<'EOF'
SSH: port 8022, user USERNAME, ip PHONE_IP, key-only
EOF
```

The `<<'EOF'` form is a "here-document", which feeds the lines between the markers into `cat`.

## 4. Verify It Works

| Check | Expected |
|---|---|
| 📱 `pgrep -a sshd` | A line showing `sshd` running |
| 📱 `sshd -T \| grep -i passwordauthentication` | `passwordauthentication no` |
| 💻 `ssh poco` | Prompts for your key passphrase, then a Termux shell |
| 💻 `ssh -o PubkeyAuthentication=no poco` | `Permission denied` |
| 💻 `scp` of a file | Transfers with no errors |
| 💻 Port check | Reports open (see below) |

Port check for the laptop:

- **Windows:** `Test-NetConnection PHONE_IP -Port 8022`
- **Linux or macOS:** `nc -vz PHONE_IP 8022`

This tests whether the port is reachable *without* any SSH involved, which is useful for separating network problems from login problems.

## 5. Incident Challenge (Break & Debug)

Do these **one at a time**, with a second working session already open so you never lock yourself out.

**Incident A: "Connection refused"**

1. 📱 Run `pkill sshd`.
2. 💻 Try `ssh poco`.
3. 📱 Start it again with `sshd`.

*Question:* what did the failed attempt tell you about the phone? Was it reachable?

**Incident B: "Connection timed out"**

1. 📱 Turn Wi-Fi off, then on mobile data only.
2. 💻 Try `ssh poco` and watch how long the error takes.
3. 📱 Turn Wi-Fi back on.

*Question:* why does this error take much longer to appear than Incident A, and what does it suggest about *where* the packets went?

**Incident C: "Permission denied (publickey)"**

1. 📱 `chmod 777 ~/.ssh/authorized_keys` (too open on purpose).
2. 💻 In a **new** window, try `ssh -vvv poco` and read the output.
3. 📱 Now find the server's side of the story by running a one-shot debug server:
   ```bash
   $PREFIX/bin/sshd -d -e -p 2222
   ```
   Then connect from the laptop with `ssh -vvv -p 2222 USERNAME@PHONE_IP`.
   - `-d`: debug mode. It handles one connection and exits.
   - `-e`: send logs to the screen.
   - `-p 2222`: a different port so it doesn't clash with the real `sshd`.
4. 📱 Restore it with `chmod 600 ~/.ssh/authorized_keys`.

*Questions:* what does the server's log say about why it refused the key, and which side of the connection explained the failure better, the client or the server?

When you've tried them, tell me what you saw and I'll compare your reasoning with the answer.

## 6. Infra Career & Phone-vs-Laptop Note

| Topic | On the phone | In real infrastructure |
|---|---|---|
| Port | 8022, because non-root | 22 with `systemd` managing `sshd` |
| Start on boot | Manual, for now | A `systemd` unit starts it automatically |
| Brute-force defense | Little exposure; key-only is the defense | Key-only plus `fail2ban` or firewall rules |
| Access | LAN only | Bastion host or VPN, never the open internet |

**Interview takeaway:** "I can tell `refused`, `timeout` and `publickey` failures apart and say what each implies about the network, the service and the credentials. I diagnose with `ssh -vvv` on the client and `sshd -d` on the server."

**Resume angle:** *"Configured key-only SSH access with host-key verification; documented a diagnosis of three distinct connection failures."* That is only credible once you've done Incident A, B and C, so write them up.

**Push or move on?** Push through. SSH is the foundation of everything else.

## 7. Lab State & Next Checkpoint

| Item | Value |
|---|---|
| Phone IP | `PHONE_IP` (DHCP, may change) |
| SSH port | 8022 |
| Username | `whoami` result |
| Auth | Key only, password disabled |
| Laptop key | `~/.ssh/id_ed25519` (public half on the phone) |
| Laptop alias | `ssh poco` |
| Notes file | `~/homelab/notes/baseline.txt` |
| Next | 1.1.1 (reissued): Android, Termux and processes, run from the laptop |

**Send me:**

1. Your laptop OS, and the phone's RAM, storage and `getprop ro.build.version.release`
2. Whether `ssh poco` works, and anything that surprised you or failed
3. Your answers to the questions in Incidents A, B and C
4. The output of `$PREFIX/bin/sshd -T | grep -i passwordauthentication`

Then we'll continue with **1.1.1** in the new three-level format.
