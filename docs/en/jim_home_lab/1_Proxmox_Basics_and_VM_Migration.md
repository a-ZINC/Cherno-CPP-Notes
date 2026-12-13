# 🏠 Homelab Note 01: Proxmox Basics and VM Migration

**Series:** Jim's Garage homelabbing · **Sources:** Jim's video + my own research
**My lab:** Ubuntu → KVM / `virt-manager` → Proxmox VE (VM) → guest VMs

---

## 📑 Contents

1. [Lab map](#1-lab-map)
2. [Jim's setup vs my setup](#2-jims-setup-vs-my-setup)
3. [Why Proxmox](#3-why-proxmox)
4. [Installing Proxmox](#4-installing-proxmox)
5. [Dashboard and cluster](#5-dashboard-and-cluster)
6. [Lab: migrate my Alpine VM](#6-lab-migrate-my-alpine-vm)
7. [Create a brand new VM](#7-create-a-brand-new-vm)
8. [Troubleshooting](#8-troubleshooting)
9. [Corrections to the video](#9-corrections-to-the-video)
10. [Cheat sheet](#10-cheat-sheet)
11. [Test myself](#11-test-myself)

---

## 1. Lab map

```mermaid
flowchart TD
    A[Physical PC: Ubuntu] --> B[KVM + virt-manager]
    B --> C[Proxmox VE VM]
    B --> D[Alpine VM: source]
    C --> E[alpine-from-kvm: migrated copy]
    D -. copy disk with scp .-> C
```

---

## 2. Jim's setup vs my setup

| Item | Jim (video) | Me |
|---|---|---|
| Host OS | Windows | Ubuntu |
| Hypervisor running Proxmox | Hyper-V | KVM / `virt-manager` |
| VM being migrated | Docker VM | Alpine Linux |
| Disk format | `.vhdx` | `.qcow2` |
| Disk transfer tool | WinSCP | `scp` |
| Import method | `qm` command | `qm disk import` |

---

## 3. Why Proxmox

- **Community:** lots of help on Reddit and forums
- **Open source:** built on Debian, uses the KVM hypervisor
- **Hardware access:** passthrough is easier than on Hyper-V (in Jim's experience)
- **Containers:** supports LXC (`Create CT`) as well as VMs (`Create VM`)
- **Related products:** Proxmox Backup Server and Proxmox Mail Gateway

---

## 4. Installing Proxmox

### 4.1 Before installing (my KVM setup)

- [ ] Nested virtualization is on. On Ubuntu, run:

```bash
cat /sys/module/kvm_intel/parameters/nested   # Intel
cat /sys/module/kvm_amd/parameters/nested     # AMD
```

`Y` or `1` means enabled.

- [ ] Proxmox VM CPU is set to **host-passthrough** ("Copy host CPU configuration" in `virt-manager`)

### 4.2 Installer steps

- [ ] Boot the Proxmox ISO
- [ ] Accept the license
- [ ] Choose the target disk and filesystem
- [ ] Set country, time zone, password and email
- [ ] Check network settings
- [ ] Reboot and open `https://<proxmox-ip>:8006`
- [ ] Log in as `root`, realm `PAM`

### 4.3 Network fields

| Field | Meaning |
|---|---|
| Management interface | Network card used to reach the web UI |
| IP address | Proxmox's address. Keep it fixed (outside the DHCP range or reserved) |
| Gateway | Router's IP. In my NAT lab, usually `192.168.122.1` |
| DNS | Name server, often the same as the gateway |

<details>
<summary><b>💾 Disks: ZFS and RAID1 (click to open)</b></summary>

- **RAID1 (mirror):** two disks holding identical copies
- If one disk fails, the machine keeps running
- **RAID is not a backup.** It does not protect against deletion or corruption
- ZFS also offers compression and snapshots
- One disk works fine, but a disk failure means reinstalling and restoring
- A mirror needs two disks
- **My nested lab:** `ext4` (default) is enough. Consider ZFS mirror on real hardware with two SSDs
- Jim uses two Crucial MX500 SSDs (they have DRAM cache)

</details>

---

## 5. Dashboard and cluster

- **Node:** one physical Proxmox server
- **Cluster:** more than one node managed together
- **High availability (HA):** VMs restart on another node if one fails. It needs extra setup (quorum, shared or replicated storage)
- Keep **20–30% RAM free** as headroom

<details>
<summary><b>Jim's hardware</b></summary>

| Node | Specs | Role |
|---|---|---|
| Asus Xeon workstation | 4 cores / 8 threads, 32 GB, NVMe | Second node, failover |
| Dell server | 40 cores, 128 GB | Main workload |

His firewall VM (Sophos XG) can fail over too, so the internet stays up.

</details>

---

## 6. Lab: migrate my Alpine VM

**Goal:** move a disk from KVM to Proxmox and boot it.

### Step 1: Shut down Alpine

```bash
poweroff
```

- [ ] `virt-manager` shows **Shutoff**

> ⚠️ Never copy the disk of a running or suspended VM.

### Step 2: Find and export the disk (Ubuntu)

```bash
virsh --connect qemu:///system list --all
virsh --connect qemu:///system domblklist alpine-test

mkdir -p ~/kvm-export
sudo qemu-img convert -p -O qcow2 \
  /var/lib/libvirt/images/alpine-test.qcow2 \
  ~/kvm-export/alpine-disk.qcow2
sudo chown "$USER":"$USER" ~/kvm-export/alpine-disk.qcow2
ls -lh ~/kvm-export/alpine-disk.qcow2
```

Use the VM name and disk path that `virsh` shows.

- [ ] File exists and is not empty

> 💡 `qemu-img convert` merges any snapshot chain into one file. This matches Jim's "delete checkpoints first" step in Hyper-V.

- [ ] Note the firmware of the source VM (BIOS or UEFI): ________
- [ ] Note the disk bus (`vda` = VirtIO): ________

### Step 3: Copy to Proxmox

```bash
ssh root@<proxmox-ip> "df -h /root"      # check free space first
scp ~/kvm-export/alpine-disk.qcow2 root@<proxmox-ip>:/root/
ssh root@<proxmox-ip> "ls -lh /root/alpine-disk.qcow2"
```

- [ ] Transfer reached 100%

### Step 4: Create an empty VM (web UI → Create VM)

| Tab | Setting |
|---|---|
| General | Name `alpine-from-kvm`, note the **VM ID** |
| OS | **Do not use any media** |
| System | BIOS: **SeaBIOS** if source was BIOS, **OVMF** if UEFI |
| Disks | Remove the default disk |
| CPU | 1–2 cores |
| Memory | 1024 MiB |
| Network | Defaults (`vmbr0`) |

- [ ] VM appears in the left tree

### Step 5: Import the disk (Proxmox shell)

```bash
pvesm status
qm disk import 101 /root/alpine-disk.qcow2 local-lvm
```

Replace `101` and `local-lvm` with your values. `qm importdisk` is the older name for the same command.

- [ ] Disk shows as **Unused Disk 0**

### Step 6: Attach and boot

1. **Hardware** → double-click **Unused Disk 0** → **VirtIO Block** → **Add**
2. **Options** → **Boot Order** → enable `virtio0` and move it to the top
3. **Start** → **Console**

> 💡 Jim picks SCSI. I use VirtIO Block because it matches my source disk (`vda`).

- [ ] Alpine reaches the login prompt
- [ ] Same username and password work
- [ ] `ip a` shows an IP address
- [ ] Cleanup: `rm /root/alpine-disk.qcow2` on Proxmox

---

## 7. Create a brand new VM

### 7.1 Upload an ISO

Go to **node → local storage → ISO Images**, then either:

- **Upload:** pick an ISO from my PC
- **Download from URL:** paste the link → **Query URL** → **Download**

### 7.2 Wizard options

| Option | What to choose | Why |
|---|---|---|
| Guest OS type | Linux or Windows | Tunes VM settings for that OS |
| Machine | Default (`i440fx`) for now | `q35` is preferred for PCIe passthrough |
| BIOS | SeaBIOS (default) or OVMF | BIOS vs UEFI. Separate from machine type |
| Disk | Size and storage | Slow VMs can live on NAS storage |
| CPU type | `host` or default | `host` exposes all CPU features; default is more portable |
| Memory | What the OS needs | Leave headroom on the node |
| Network | `vmbr0` | VM joins the same network as Proxmox |

### 7.3 Start it

- [ ] **Options → Boot Order:** installer ISO and disk both enabled
- [ ] **Start** → **Console** → install the OS
- [ ] After install, remove the ISO from the CD drive

---

## 8. Troubleshooting

<details>
<summary><b>"KVM virtualisation not available" or VM will not start</b></summary>

1. Check nested virtualization on Ubuntu (section 4.1)
2. Shut down the Proxmox VM and set its CPU to host-passthrough
3. In Proxmox, check `egrep -c '(vmx|svm)' /proc/cpuinfo` is above 0
4. Last resort: **VM → Options → KVM hardware virtualization → No** (very slow)

</details>

<details>
<summary><b>scp says "connection refused" or times out</b></summary>

- Confirm the IP with `ip a` on Proxmox
- Test with `ping <proxmox-ip>`
- On Proxmox: `systemctl status ssh`

</details>

<details>
<summary><b>Alpine does not boot after import</b></summary>

- Match BIOS/UEFI to the source VM
- Use the same disk bus as the source (VirtIO Block)
- Check the boot order

</details>

<details>
<summary><b>No IP address in the guest</b></summary>

- Check the VM's network device uses bridge `vmbr0`
- In Alpine: `ip link`, then `rc-service networking restart`

</details>

---

## 9. Corrections to the video

| Video / transcript says | Better understanding |
|---|---|
| Consumer CPUs don't support nested virtualization | Many do, including 9th gen Intel. The outer hypervisor must **expose** it |
| Hyper-V disk is `.vdx` | It is `.vhdx` |
| "C bios" vs Q35 | `i440fx` and `q35` are machine types. SeaBIOS and OVMF are firmware |
| A second disk can be added later for a mirror | Possible with ZFS, but a boot disk needs manual partition and bootloader steps |

---

## 10. Cheat sheet

| Task | Command |
|---|---|
| List KVM VMs | `virsh --connect qemu:///system list --all` |
| Show VM disks | `virsh --connect qemu:///system domblklist <vm>` |
| Inspect a disk | `qemu-img info <file>` |
| List Proxmox VMs | `qm list` |
| Show VM config | `qm config <vmid>` |
| Storage status | `pvesm status` |
| Import disk | `qm disk import <vmid> <file> <storage>` |
| Start / stop | `qm start <vmid>` / `qm shutdown <vmid>` |

---

## 11. Test myself

<details>
<summary>Why shut down a VM before copying its disk?</summary>

A running VM may have half-written data, so the copy can be corrupt.
</details>

<details>
<summary>Is RAID1 a backup?</summary>

No. It protects against a disk failure only.
</details>

<details>
<summary>What does the disk show as right after import?</summary>

Unused Disk 0. It must be attached and added to the boot order.
</details>

<details>
<summary>What is the difference between Create VM and Create CT?</summary>

A VM runs its own kernel. A CT (LXC container) shares the host's kernel and is lighter.
</details>

---

## 📝 My observations

- Date I did the lab:
- What broke:
- How I fixed it:

---

## ⏭️ Next: Note 02, Firewalls

Topics Jim previews: what a firewall does, VLANs to separate services from home devices, traffic filtering, and a proxy in front of services.

---

### References

- [Proxmox wiki: Nested Virtualization](https://pve.proxmox.com/wiki/Nested_Virtualization)
- [Proxmox `qm` manual](https://pve.proxmox.com/pve-docs/qm.1.html)
