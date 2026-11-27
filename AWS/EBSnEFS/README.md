<div align="center">

# 💽 AWS EBS & EFS — Complete Study Notes

### Block Storage, Snapshots, Automated Backups and Shared File Systems

![AWS](https://img.shields.io/badge/AWS-EBS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EFS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Storage](https://img.shields.io/badge/Topic-Storage_&_Backup-blue?style=for-the-badge)

*Hands-on notes with diagrams, commands, comparison tables, a cheat sheet and interview questions.*

</div>

---

## 📚 Table of Contents

| # | Module | What you will learn |
|---|--------|---------------------|
| 1 | [EBS Volumes, Types & Attaching](#-module-1--ebs-volumes-types--attaching) | What EBS is, volume types, attach, partition, format, mount |
| 2 | [Permanent Mounts, Snapshots & Automation](#-module-2--permanent-mounts-snapshots--automation) | `/etc/fstab`, snapshots, restore, Data Lifecycle Manager policies |
| 3 | [Network File Systems & Amazon EFS](#-module-3--network-file-systems--amazon-efs) | NFS basics, create EFS, attach and mount it |
| 4 | [Cheat Sheet](#-quick-revision-cheat-sheet) | One-page revision |
| 5 | [Troubleshooting](#-troubleshooting-guide) | Common errors and fixes |
| 6 | [Interview Questions](#-interview-questions) | Self-test |

> [!TIP]
> Keep an Ubuntu EC2 instance running while you read. Try each command as you go, since these topics are very practical.

---

# 💽 Module 1 — EBS Volumes, Types & Attaching

## 1.1 Storage Basics: Block vs File vs Object

Before EBS, understand the three storage types in AWS:

| | **Block storage** | **File storage** | **Object storage** |
|---|---|---|---|
| AWS service | **EBS**, Instance Store | **EFS**, FSx | **S3** |
| Data organized as | Fixed-size blocks (like a raw disk) | Files in folders | Objects (data + metadata + key) |
| Accessed via | Attached to **one** instance, then formatted with a file system | **NFS/SMB** network mount, shared by many | HTTP API / SDK |
| Best for | OS disks, databases, apps needing fast random I/O | Shared content, home directories, CMS | Backups, media, static websites, data lakes |
| Analogy | 💾 A hard disk plugged into your PC | 🗄️ A shared office network drive | ☁️ Dropbox-style bucket |

---

## 1.2 What is Amazon EBS?

**Amazon EBS (Elastic Block Store)** provides **persistent block-storage volumes** for EC2 instances. Think of an EBS volume as a **virtual hard disk** connected to your instance over the network.

```mermaid
flowchart LR
    subgraph AZ["Availability Zone: ap-south-1a"]
        EC2["🖥️ EC2 Instance"]
        V1[("EBS Root Volume<br/>/dev/sda1")]
        V2[("EBS Data Volume<br/>/dev/sdf")]
        EC2 --- V1
        EC2 --- V2
    end
    V2 -.->|Snapshot| S3[("📦 Snapshot<br/>(stored by AWS in S3)")]
```

### 🔑 Key Characteristics

| Property | Detail |
|----------|--------|
| **Persistent** | Data survives instance stop/start (unlike Instance Store) |
| **Network-attached** | Not physically inside the host; can be detached and re-attached |
| **AZ-bound** | A volume lives in **one Availability Zone** and can only attach to instances **in the same AZ** |
| **One instance at a time** | Normally attached to a single instance (exception: **Multi-Attach** for `io1`/`io2`) |
| **Many volumes per instance** | An instance can have multiple EBS volumes |
| **Replicated within the AZ** | Automatically replicated to protect against component failure |
| **Resizable and changeable** | **Elastic Volumes** let you change size, type and performance while in use |
| **Encryption** | Optional, using **AWS KMS**; covers data at rest, in transit to the instance and snapshots |
| **Snapshots** | Point-in-time backups, stored durably by AWS |
| **Billing** | Pay for **provisioned** GiB per month (plus IOPS/throughput where applicable), **even when the instance is stopped** |

### 🧭 EBS vs Instance Store

| | EBS | Instance Store |
|---|-----|----------------|
| Persistence | ✅ Persistent | ❌ Lost on stop/terminate |
| Location | Network-attached | Physically on the host |
| Detach/re-attach | ✅ Yes | ❌ No |
| Snapshots | ✅ Yes | ❌ No |
| Performance | Very good, configurable | Highest local I/O |
| Use for | OS, databases, important data | Caches, buffers, temporary scratch data |

### 🗑️ Delete on Termination

| Volume | Default |
|--------|---------|
| **Root volume** | **Deleted** when the instance is terminated |
| **Additional volumes** | **Kept** (stay as "available") |

You can change this per volume at launch time or later. Orphaned "available" volumes still cost money, so clean them up.

---

## 1.3 EBS Volume Types

EBS has two families: **SSD-backed** (fast random I/O, transactional workloads) and **HDD-backed** (large sequential throughput workloads).

```mermaid
flowchart TB
    EBS["💽 EBS Volume Types"]
    EBS --> SSD["⚡ SSD-backed<br/>(IOPS-focused)"]
    EBS --> HDD["💿 HDD-backed<br/>(Throughput-focused)"]
    SSD --> GP3["gp3<br/>General Purpose"]
    SSD --> GP2["gp2<br/>General Purpose (older)"]
    SSD --> IO2["io2 / io2 Block Express<br/>Provisioned IOPS"]
    SSD --> IO1["io1<br/>Provisioned IOPS (older)"]
    HDD --> ST1["st1<br/>Throughput Optimized"]
    HDD --> SC1["sc1<br/>Cold HDD"]
```

### 📊 Comparison Table

| Type | Family | Best for | Performance highlights | Can be boot volume? |
|------|--------|----------|------------------------|:-------------------:|
| **gp3** | General Purpose SSD | Most workloads: boot volumes, dev/test, small-medium databases, web apps | **3,000 IOPS and 125 MiB/s included** at any size; IOPS and throughput can be raised **independently of size** | ✅ |
| **gp2** | General Purpose SSD (older) | Legacy general use | **3 IOPS per GiB** (min 100, max 16,000), with burst credits up to 3,000 IOPS on smaller volumes | ✅ |
| **io2 / io2 Block Express** | Provisioned IOPS SSD | Mission-critical, I/O-intensive databases (Oracle, SQL Server, SAP HANA) | Very high IOPS, low latency, **99.999% durability**; supports **Multi-Attach** | ✅ |
| **io1** | Provisioned IOPS SSD (older) | Legacy high-IOPS needs | Provisioned IOPS, lower durability than io2; supports Multi-Attach | ✅ |
| **st1** | Throughput Optimized HDD | Big data, data warehouses, log processing, streaming (large sequential I/O) | Low cost per GB, good throughput, low IOPS | ❌ |
| **sc1** | Cold HDD | Infrequently accessed data, lowest cost | Lowest cost, lower throughput | ❌ |

> [!NOTE]
> Exact size, IOPS and throughput maximums are raised by AWS from time to time. For example, gp3 limits have grown over the years. **Check the current limits in the EBS documentation** before designing for exams or production.

### 🎯 Quick Selection Guide

| Need | Choose |
|------|--------|
| Default for almost everything | **gp3** (cheaper and more flexible than gp2) |
| Database needing consistent, very high IOPS | **io2** |
| Large sequential reads/writes (logs, analytics) at low cost | **st1** |
| Archive-like data that you rarely touch | **sc1** |
| Boot/root volume | **gp3, gp2, io1, io2** (HDD types cannot be boot volumes) |

### 🔧 Performance Terms

| Term | Meaning |
|------|---------|
| **IOPS** | Input/output operations per second: how many reads/writes per second (important for databases) |
| **Throughput** | MiB/s: amount of data transferred per second (important for big files/streaming) |
| **Latency** | Time for one I/O operation to complete |

### ➕ gp3 vs gp2

| | gp2 | gp3 |
|---|-----|-----|
| IOPS tied to size? | Yes (3 IOPS/GiB) | **No**, independent |
| Baseline | Depends on size | **3,000 IOPS / 125 MiB/s** |
| Price | Higher | **~20% cheaper per GiB** |
| Recommendation | Migrate away | ✅ Use for new volumes |

### 🔄 Elastic Volumes (modify without downtime)

You can change a volume's **size, type, IOPS and throughput** while it is attached and in use:

- **Size can only be increased**, never decreased. To shrink, create a smaller volume and copy the data.
- After increasing size you must **extend the partition and file system** inside the OS.
- There is a **cooldown period** (typically ~6 hours) before the same volume can be modified again.

---

## 1.4 Step-by-Step: Create, Attach, Partition, Format and Mount a Volume

```mermaid
flowchart LR
    A["1️⃣ Create volume<br/>(same AZ)"] --> B["2️⃣ Attach to instance"]
    B --> C["3️⃣ Verify with lsblk"]
    C --> D["4️⃣ Create partition<br/>(fdisk)"]
    D --> E["5️⃣ Format<br/>(mkfs)"]
    E --> F["6️⃣ Create mount point<br/>and mount"]
    F --> G["7️⃣ Make permanent<br/>(/etc/fstab)"]
```

### 🪜 Step 1: Create the volume

1. Console → **EC2 → Elastic Block Store → Volumes → Create volume**.
2. **Volume type:** `gp3`
3. **Size:** `10 GiB` (any small size is fine for practice)
4. **Availability Zone:** **must be the same AZ as your instance** (check on the instance's *Details* tab, e.g. `ap-south-1a`).
5. **Encryption:** optional (recommended for real data).
6. Add a **Name tag**, e.g. `data-volume-01` → **Create volume**.

### 🪜 Step 2: Attach the volume

1. Select the volume → **Actions → Attach volume**.
2. Choose your **instance** (only instances in the same AZ appear).
3. **Device name:** `/dev/sdf` (suggested name for data volumes).
4. Click **Attach volume**. State changes from *available* to *in-use*.

> [!NOTE]
> On modern **Nitro-based** instances (t3, m5, m6i, m7i…), EBS volumes appear as **NVMe devices** such as `/dev/nvme1n1`, regardless of the `/dev/sdf` name you chose. Always confirm with `lsblk`.

### 🪜 Step 3: Verify inside the instance

```bash
lsblk
```

Sample output:

```text
NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
nvme0n1      259:0    0    8G  0 disk
├─nvme0n1p1  259:1    0    7G  0 part /
├─nvme0n1p14 259:2    0    4M  0 part
└─nvme0n1p15 259:3    0  106M  0 part /boot/efi
nvme1n1      259:4    0   10G  0 disk              ← new, empty volume
```

Check whether the disk already has a file system:

```bash
sudo file -s /dev/nvme1n1
# "data"  → empty, no file system (safe to format)
# "... filesystem data ..." → already has a file system (DON'T format, or you will erase it)
```

### 🪜 Step 4: Create a partition

A **partition** divides a disk into sections. You can also format the whole disk directly, but partitioning is part of this syllabus and is good practice.

```bash
sudo fdisk /dev/nvme1n1
```

Inside the `fdisk` prompt:

| Key | Action |
|:---:|--------|
| `n` | New partition |
| `p` | Primary |
| `1` | Partition number 1 |
| `Enter` | Accept default first sector |
| `Enter` | Accept default last sector (use whole disk) |
| `w` | **Write** changes and exit |

Verify:

```bash
lsblk
# nvme1n1       10G disk
# └─nvme1n1p1   10G part      ← new partition
```

> [!TIP]
> Useful `fdisk` keys: `p` print table, `d` delete partition, `m` help, `q` quit **without** saving.
> For disks larger than 2 TiB, use **GPT** (`g` in fdisk, or use `parted`/`gdisk`).

### 🪜 Step 5: Format (create a file system)

```bash
sudo mkfs.ext4 /dev/nvme1n1p1        # ext4: default choice on Ubuntu
# or
sudo mkfs.xfs /dev/nvme1n1p1         # XFS: popular on RHEL/Amazon Linux, great for large files
```

| File system | Notes |
|-------------|-------|
| **ext4** | Reliable default for Ubuntu/Debian, can grow with `resize2fs` |
| **xfs** | High performance, default on RHEL/Amazon Linux; can **grow but not shrink** (`xfs_growfs`) |

> [!CAUTION]
> `mkfs` **erases everything** on the target device. Double-check the device name with `lsblk` first, and never run it on a volume restored from a snapshot or any disk holding data.

### 🪜 Step 6: Create a mount point and mount

```bash
sudo mkdir /data
sudo mount /dev/nvme1n1p1 /data

df -h /data          # confirm size and mount
lsblk                # MOUNTPOINTS column now shows /data
```

Test it:

```bash
sudo touch /data/hello.txt
echo "EBS works!" | sudo tee /data/hello.txt
ls -l /data
```

> [!WARNING]
> This mount is **temporary**. After a reboot it disappears. Module 2 shows how to make it permanent.

### 🛠️ Handy Disk Commands

| Task | Command |
|------|---------|
| List block devices | `lsblk` |
| Show file system and UUID | `lsblk -f` or `sudo blkid` |
| Disk usage by file system | `df -h` |
| Folder size | `du -sh /data` |
| Unmount | `sudo umount /data` |
| Detect file system | `sudo file -s /dev/nvme1n1p1` |

### ⏏️ Detach a Volume Safely

1. Stop using it: `cd ~` then `sudo umount /data`.
2. Console → select volume → **Actions → Detach volume**.
3. (Optional) re-attach elsewhere in the **same AZ**, or **Delete volume** if no longer needed.

### 📈 Grow a Volume (after increasing its size in the console)

```bash
lsblk                                            # new size visible on the disk, partition still old
sudo apt install -y cloud-guest-utils            # provides growpart (if missing)
sudo growpart /dev/nvme1n1 1                     # extend partition 1 to fill the disk
sudo resize2fs /dev/nvme1n1p1                    # ext4
# sudo xfs_growfs -d /data                       # use this for XFS (takes the mount point)
df -h /data
```

---

# 📸 Module 2 — Permanent Mounts, Snapshots & Automation

## 2.1 Partitions and Permanent Mounting

### 🧱 Partition Recap

| Concept | Meaning |
|---------|---------|
| **Disk** | The whole device (`/dev/nvme1n1`) |
| **Partition** | A section of the disk (`/dev/nvme1n1p1`) |
| **File system** | Structure that stores files on a partition (ext4, xfs) |
| **Mount point** | Directory where the file system becomes accessible (`/data`) |
| **Partition table** | **MBR** (up to 2 TiB, 4 primary partitions) or **GPT** (larger, many partitions) |

### ❓ Why the mount disappears after reboot

`mount` only changes the **running** system. Linux rebuilds mounts at boot from the file **`/etc/fstab`** (*file system table*). Add an entry there to make a mount **permanent**.

### 🪜 Step-by-Step: Make the Mount Permanent

**1. Find the UUID** (a stable ID; device names like `nvme1n1p1` can change between boots)

```bash
sudo blkid /dev/nvme1n1p1
# /dev/nvme1n1p1: UUID="3f5a1c9e-1b2d-4c7a-8e11-9a0b5c6d7e8f" TYPE="ext4" PARTUUID="..."
```

**2. Back up fstab** (always!)

```bash
sudo cp /etc/fstab /etc/fstab.bak
```

**3. Add the entry**

```bash
sudo nano /etc/fstab
```

Add a line at the bottom:

```text
UUID=3f5a1c9e-1b2d-4c7a-8e11-9a0b5c6d7e8f  /data  ext4  defaults,nofail  0  2
```

**4. Test BEFORE rebooting**

```bash
sudo umount /data          # unmount the temporary mount
sudo mount -a              # mount everything listed in fstab
df -h /data                # should be mounted again
findmnt --verify           # optional: validate fstab syntax
```

If `mount -a` shows no errors and `/data` is mounted, you can safely reboot (`sudo reboot`) and confirm again.

### 📖 The 6 Fields of `/etc/fstab`

```text
UUID=xxxx   /data   ext4   defaults,nofail   0   2
   │          │       │          │           │   │
   │          │       │          │           │   └─ 6. fsck order (0 = skip, 1 = root, 2 = other disks)
   │          │       │          │           └───── 5. dump (backup flag; use 0)
   │          │       │          └───────────────── 4. mount options
   │          │       └──────────────────────────── 3. file system type
   │          └──────────────────────────────────── 2. mount point
   └─────────────────────────────────────────────── 1. device (UUID / device / label)
```

### ⚙️ Common Mount Options

| Option | Meaning |
|--------|---------|
| `defaults` | rw, suid, dev, exec, auto, nouser, async |
| **`nofail`** | **Boot continues even if this disk is missing.** Strongly recommended for EBS data volumes |
| `noatime` | Don't update access time on reads (small performance gain) |
| `ro` | Read-only |
| `noexec` | Disallow running programs from this mount (security) |
| `_netdev` | Wait for the network first (used for network file systems such as NFS/EFS) |

> [!CAUTION]
> A wrong entry in `/etc/fstab` can make the instance **fail to boot** (stuck in emergency mode). That's why you should **use `nofail`**, **take a backup of the file**, and **always run `sudo mount -a` before rebooting**. If it breaks, recover via the **EC2 Serial Console** or by attaching the root volume to a rescue instance.

### 🔐 Permissions on the Mounted Volume

A freshly formatted volume's root directory belongs to `root`. Give your user access:

```bash
sudo chown -R ubuntu:ubuntu /data
sudo chmod 755 /data
```

---

## 2.2 Backups Using EBS Snapshots

### 📸 What is a Snapshot?

An **EBS snapshot** is a **point-in-time backup** of a volume, stored durably by AWS (internally in S3, but **not visible in your own S3 buckets**).

```mermaid
flowchart LR
    V[("EBS Volume<br/>10 GiB")] -->|"Snapshot 1<br/>(full copy of used blocks)"| S1[("Snap 1")]
    V -->|"Snapshot 2<br/>(only changed blocks)"| S2[("Snap 2")]
    V -->|"Snapshot 3<br/>(only changed blocks)"| S3[("Snap 3")]
    S3 -->|"Create volume"| NV[("New Volume<br/>any AZ in the Region")]
    S3 -->|"Copy snapshot"| CR[("Snapshot in another Region")]
```

### 🔑 Key Characteristics

| Property | Detail |
|----------|--------|
| **Incremental** | The first snapshot copies all used blocks; later snapshots save **only changed blocks**, saving time and cost |
| **Independent deletion** | Deleting an older snapshot never breaks newer ones; AWS keeps the blocks that are still needed |
| **Regional** | Snapshots exist at **Region** level, so you can restore into **any AZ** of that Region |
| **Copyable** | Copy to another **Region** or account for DR; can be encrypted during the copy |
| **Shareable** | Share with specific AWS accounts (encrypted snapshots need KMS key sharing) |
| **Billing** | Pay for the stored (changed) data per GB-month |
| **Crash-consistent** | Captures the data that was already written to the volume; in-memory data is not included |
| **Can run while in use** | No need to stop the instance, but see consistency tips below |

### ✅ Getting Consistent Snapshots

| Approach | When |
|----------|------|
| Unmount the volume (`umount`) and snapshot | Best for data volumes |
| Freeze the file system: `sudo fsfreeze -f /data` → snapshot → `sudo fsfreeze -u /data` | Minimal downtime |
| Stop the instance, then snapshot | Root volume consistency |
| Pause or flush application/database writes first | Databases (or use database-native backups) |
| Use multi-volume **crash-consistent snapshots** (select the instance, *Create snapshot*) | Instances with several volumes |

### 🪜 Create a Snapshot (Console)

1. EC2 → **Volumes** → select your volume.
2. **Actions → Create snapshot**.
3. Add a **description** (`data-volume-01 backup before upgrade`) and **tags**.
4. **Create snapshot**.
5. Open **Snapshots** and wait until **Status = Completed** (progress shows %).

CLI version:

```bash
aws ec2 create-snapshot \
  --volume-id vol-0123456789abcdef0 \
  --description "data-volume-01 manual backup" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=data-backup}]'
```

### ♻️ Restore from a Snapshot

```mermaid
flowchart LR
    S[("Snapshot")] -->|"Create volume from snapshot<br/>(choose AZ, type, size)"| V[("New EBS Volume")]
    V -->|"Attach"| E["EC2 Instance"]
    E -->|"mount (NO mkfs!)"| M["📂 /restore"]
```

1. **Snapshots** → select snapshot → **Actions → Create volume from snapshot**.
2. Choose **AZ** (same as the target instance), volume type, and size (equal or larger).
3. **Attach** the new volume to the instance.
4. Mount it. **Do not run `mkfs`**, because the file system already exists:

```bash
lsblk
sudo mkdir /restore
sudo mount /dev/nvme2n1p1 /restore
ls /restore
```

> [!TIP]
> If mounting an **XFS** volume fails with a *duplicate UUID* error (because the original is mounted), use `sudo mount -o nouuid /dev/nvme2n1p1 /restore`.

> [!NOTE]
> **Lazy loading:** a volume restored from a snapshot loads blocks from S3 **on first access**, so the first reads may be slower. For critical restores you can **pre-warm** the volume (read all blocks) or enable **Fast Snapshot Restore (FSR)** (extra cost).

### 🔁 Other Snapshot Operations

| Operation | How / Why |
|-----------|-----------|
| **Copy snapshot** | Actions → Copy snapshot → choose destination Region; use for disaster recovery or to **encrypt** an unencrypted snapshot |
| **Share snapshot** | Actions → Modify permissions → add AWS account IDs |
| **Create AMI from snapshot** | Actions → Create image from snapshot, to build a bootable AMI from a root volume snapshot |
| **Archive tier** | Move rarely needed snapshots to **Snapshot Archive** for much lower storage cost (restore takes hours; minimum storage period applies) |
| **Recycle Bin** | Protects snapshots from accidental deletion with a retention rule |
| **Delete snapshot** | Actions → Delete snapshot (snapshots used by a registered AMI must be handled after deregistering the AMI) |

### 🆚 EBS Snapshot vs AMI

| | Snapshot | AMI |
|---|----------|-----|
| Contains | Data of **one volume** | OS + settings + **volume snapshot(s)** + launch metadata |
| Use for | Backup / restore a disk | **Launch new instances** |
| Created from | A volume | An instance (or a root snapshot) |

---

## 2.3 Automate Snapshots with a Snapshot Policy (Amazon Data Lifecycle Manager)

Manual backups get forgotten. **Amazon Data Lifecycle Manager (DLM)** creates, retains and deletes EBS snapshots (and EBS-backed AMIs) **automatically on a schedule**, at no extra charge beyond the snapshot storage.

```mermaid
flowchart LR
    T["🏷️ Tagged volumes/instances<br/>Backup=daily"] --> P["📜 DLM Policy<br/>Schedule + Retention"]
    P -->|"Every 24h at 02:00 UTC"| S[("New snapshot")]
    P -->|"Keep last 7"| D["🗑️ Delete oldest"]
    P -.->|"Optional"| X["Copy to another Region / share"]
```

### 🧱 How a Policy Works

| Element | Description |
|---------|-------------|
| **Target resource type** | **Volume** or **Instance** (all volumes of the instance) |
| **Target tags** | The policy backs up all resources carrying a tag such as `Backup = daily`. Tag a resource and it's protected automatically |
| **Schedule** | Frequency (every 1, 2, 3, 4, 6, 8, 12 or 24 hours, or daily / weekly / monthly / yearly via cron) and **start time (UTC)** |
| **Retention** | Keep by **count** (e.g. last 7) or by **age** (e.g. 30 days); older snapshots are deleted automatically |
| **Tags & options** | Copy tags from the source, add custom tags to snapshots |
| **Cross-Region / cross-account copy** | Optional, for disaster recovery |
| **Fast Snapshot Restore** | Optional, for faster restores |
| **IAM role** | The role DLM assumes to manage snapshots; the **default role** (`AWSDataLifecycleManagerDefaultRole`) can be created for you |
| **Multiple schedules** | A policy can have several schedules (e.g. daily + weekly + monthly retention) |

### 🪜 Create a Snapshot Policy (Console)

**Step 1: Tag the volumes you want to protect**

1. EC2 → **Volumes** → select volume → **Actions → Manage tags** (or the **Tags** tab).
2. Add a tag: **Key** `Backup`, **Value** `daily`.

**Step 2: Create the lifecycle policy**

1. EC2 → **Elastic Block Store → Lifecycle Manager → Create lifecycle policy**.
2. **Policy type:** *EBS snapshot policy*.
3. **Description:** `Daily backup, keep 7`.
4. **Target resource type:** *Volume*. **Target resource tags:** `Backup = daily`.
5. **IAM role:** *Default role* (or choose a custom one).
6. **Policy status:** *Enabled*.
7. **Schedule 1:**
   - Schedule name: `daily-2am`
   - Frequency: **Daily**, every **24 hours**
   - Starting at: `20:30` UTC (equals `02:00` IST, since IST = UTC+5:30)
   - Retention type: **Count**, keep **7**
   - Tick **Copy tags from source**; add a tag such as `CreatedBy = DLM`
8. (Optional) Enable cross-Region copy or Fast Snapshot Restore.
9. **Create policy**.

**Step 3: Verify**

- Wait until the scheduled time, then open **EC2 → Snapshots**. New snapshots tagged by DLM will appear.
- In **Lifecycle Manager**, open the policy and check its **status** and **last run**.

### 🧪 CLI Example

```bash
aws dlm create-lifecycle-policy \
  --description "Daily EBS backup keep 7" \
  --state ENABLED \
  --execution-role-arn arn:aws:iam::123456789012:role/AWSDataLifecycleManagerDefaultRole \
  --policy-details '{
    "PolicyType": "EBS_SNAPSHOT_MANAGEMENT",
    "ResourceTypes": ["VOLUME"],
    "TargetTags": [{"Key": "Backup", "Value": "daily"}],
    "Schedules": [{
      "Name": "daily-2am",
      "CreateRule": {"Interval": 24, "IntervalUnit": "HOURS", "Times": ["20:30"]},
      "RetainRule": {"Count": 7},
      "CopyTags": true
    }]
  }'
```

### 📌 Policy Types in DLM

| Policy type | Purpose |
|-------------|---------|
| **EBS snapshot policy** | Automates volume/instance snapshots |
| **EBS-backed AMI policy** | Automates AMI creation and cleanup |
| **Cross-account copy event policy** | Automatically copies snapshots shared by another account |

### 💡 Backup Strategy Tips

- **3-2-1 rule:** 3 copies of data, on 2 different media/services, 1 off-site (another Region).
- Use **tags** to include or exclude resources, so new volumes are protected simply by tagging.
- Combine frequencies: e.g. **daily (keep 7) + weekly (keep 4) + monthly (keep 12)**.
- **Test restores** regularly, because a backup you never tested is only a hope.
- For centralized, multi-service backup (EBS, EFS, RDS, DynamoDB, etc.) with compliance reporting, look at **AWS Backup**.
- Monitor DLM runs with **CloudWatch Events/EventBridge** and **CloudTrail**.
- Remember **snapshot storage cost**: set retention so old snapshots do not pile up.

> [!NOTE]
> DLM schedule times are in **UTC**. Convert from your local time zone when picking a start time.

---

# 🌐 Module 3 — Network File Systems & Amazon EFS

## 3.1 Introduction to NFS (Network File System)

**NFS** is a **distributed file system protocol** (originally developed by Sun Microsystems) that lets a computer access files over a network **as if they were on its local disk**.

```mermaid
flowchart LR
    subgraph Server["🗄️ NFS Server"]
        D[("/shared/data<br/>(exported)")]
    end
    C1["🖥️ Client 1<br/>mounts at /mnt/data"] -->|"NFS (TCP 2049)"| D
    C2["🖥️ Client 2<br/>mounts at /mnt/data"] -->|"NFS (TCP 2049)"| D
    C3["🖥️ Client 3<br/>mounts at /mnt/data"] -->|"NFS (TCP 2049)"| D
```

### 🔑 Key Points

| Point | Detail |
|-------|--------|
| **Model** | Client-server: the server **exports** a directory; clients **mount** it |
| **Port** | **TCP 2049** (NFSv4 needs only this port) |
| **Versions** | NFSv3, NFSv4, NFSv4.1 (EFS uses **4.1 and 4.0**) |
| **Shared access** | Many clients can read and write the same files simultaneously |
| **Mainly Linux/Unix** | Windows normally uses **SMB/CIFS** instead |
| **Transparent** | Applications use normal file paths; they don't know it is remote |

### 🆚 EBS vs NFS-style shared storage

| Need | Use |
|------|-----|
| One server, fast dedicated disk | **EBS** |
| Many servers need the **same files at the same time** | **NFS / EFS** |

### 🧪 Understanding NFS: Quick DIY Example on Two Ubuntu Servers

*(This is only to understand how NFS works. On AWS you'll usually use EFS instead of managing your own NFS server.)*

**On the NFS server**

```bash
sudo apt update && sudo apt install -y nfs-kernel-server
sudo mkdir -p /srv/shared && sudo chmod 777 /srv/shared

# Export the directory to the VPC network (use your VPC/subnet CIDR)
echo "/srv/shared 10.0.0.0/16(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
```

Open **TCP 2049** in the server's Security Group (source: the client's SG or the VPC CIDR).

**On the NFS client**

```bash
sudo apt update && sudo apt install -y nfs-common
sudo mkdir -p /mnt/shared
sudo mount -t nfs4 <SERVER_PRIVATE_IP>:/srv/shared /mnt/shared
df -h /mnt/shared
```

### ⚠️ Challenges of self-managed NFS

You must handle sizing, patching, high availability, backups and scaling yourself. **Amazon EFS removes all of that.**

---

## 3.2 Amazon EFS (Elastic File System)

**Amazon EFS** is a **fully managed, serverless, elastic NFS file system** for Linux workloads. It grows and shrinks **automatically** as you add or remove files, and can be mounted by **thousands of instances at once** across multiple AZs.

```mermaid
flowchart TB
    subgraph VPC["🌐 VPC"]
        subgraph AZ1["AZ-a"]
            EC2a["🖥️ EC2 A"]
            MTa["🔌 Mount Target<br/>10.0.1.x"]
        end
        subgraph AZ2["AZ-b"]
            EC2b["🖥️ EC2 B"]
            MTb["🔌 Mount Target<br/>10.0.2.x"]
        end
        subgraph AZ3["AZ-c"]
            EC2c["🖥️ EC2 C"]
            MTc["🔌 Mount Target<br/>10.0.3.x"]
        end
    end
    EFS[("📁 EFS File System<br/>fs-0abc1234<br/>(data stored redundantly across AZs)")]
    EC2a --> MTa --> EFS
    EC2b --> MTb --> EFS
    EC2c --> MTc --> EFS
```

### ✨ Key Features

| Feature | Detail |
|---------|--------|
| **Fully managed** | No servers, no capacity planning, no patching |
| **Elastic** | Scales automatically up to petabytes; **pay only for what you store** |
| **Shared** | Thousands of concurrent connections from many instances/AZs |
| **Highly available and durable** | **Regional** file systems store data across multiple AZs |
| **Protocol** | NFS v4.1 / v4.0 |
| **Linux only** | Not supported on Windows (for Windows file shares use **Amazon FSx for Windows File Server**) |
| **POSIX permissions** | Standard Linux users, groups and permissions |
| **Works with** | EC2, ECS, EKS, Lambda, Fargate, and on-premises servers (via VPN/Direct Connect) |
| **Encryption** | At rest (KMS) and in transit (TLS) |
| **Backups** | Integrates with **AWS Backup** (automatic backups are available/enabled by default when created in the console) |

### 🏗️ Core Components

| Component | Description |
|-----------|-------------|
| **File system** | The EFS resource, identified by an ID like `fs-0abc1234` |
| **Mount target** | A network endpoint (an ENI with a private IP) **in each AZ/subnet** through which instances reach EFS. **One per AZ** |
| **Security group** | Attached to the mount target; must **allow inbound TCP 2049** from your instances |
| **DNS name** | `fs-0abc1234.efs.<region>.amazonaws.com` resolves to the mount target in the caller's AZ |
| **Access points** | Application-specific entry points that enforce a user identity and root directory |
| **File system policy** | Resource policy for access control (e.g. enforce TLS, read-only) |

### 🗃️ Storage Classes

| Class | Description | Use for |
|-------|-------------|---------|
| **EFS Standard** | Multi-AZ, low latency | Frequently accessed data |
| **EFS Standard-IA** (Infrequent Access) | Multi-AZ, lower storage cost, per-access retrieval fee | Rarely accessed data |
| **EFS Archive** | Lowest cost for rarely accessed data | Data accessed a few times a year |
| **EFS One Zone / One Zone-IA** | Data stored in a **single AZ**, cheaper, less resilient | Dev/test, secondary copies |

**Lifecycle management** moves files automatically to IA/Archive after a period of no access (e.g. 30 days) and can move them back on access.

### ⚡ Performance and Throughput Modes

| Setting | Options | Notes |
|---------|---------|-------|
| **Performance mode** | **General Purpose** (default, recommended), **Max I/O** (legacy; very high parallelism with higher latency) | Choose General Purpose for most workloads |
| **Throughput mode** | **Elastic** (default, auto-scales with workload), **Provisioned** (set a fixed throughput), **Bursting** (scales with stored size) | Elastic is the simplest and best fit for unpredictable workloads |

> [!NOTE]
> Available options differ slightly between Regional and One Zone file systems, and AWS updates the defaults over time. Verify in the current EFS documentation.

### 🆚 EBS vs EFS vs S3 vs Instance Store

| Feature | **EBS** | **EFS** | **S3** | **Instance Store** |
|---------|---------|---------|--------|--------------------|
| Type | Block | File (NFS) | Object | Block |
| Attach to | **1 instance** (same AZ) | **Many instances**, multi-AZ | Accessed via API/URL | 1 instance (physical host) |
| Scope | One **AZ** | **Region** (or One Zone) | **Region** | Host |
| Capacity | Fixed (you provision, can resize up) | **Automatic/elastic** | Unlimited | Fixed by instance type |
| Pricing basis | Provisioned GB | Stored GB | Stored GB + requests | Included with instance |
| OS support | Linux and Windows | **Linux only** | Any (HTTP) | Linux and Windows |
| Persistence | ✅ | ✅ | ✅ | ❌ |
| Boot volume? | ✅ | ❌ | ❌ | ✅ (legacy) |
| Typical use | OS, databases | Shared content, CMS, home dirs, ML data | Backups, static sites, data lakes | Temp cache |

---

## 3.3 Create an EFS File System

### 🪜 Step 1: Prepare the Security Groups

You need to allow your instances to talk to EFS on **NFS port 2049**.

1. Create a security group **`efs-sg`** in the **same VPC** as your instances.
2. **Inbound rule:** Type **NFS**, TCP **2049**, **Source** = the **EC2 instances' security group** (best practice) or the VPC CIDR.
3. Your EC2 instances' SG needs **outbound** access to the EFS SG on 2049 (the default "allow all" outbound already covers this).

```mermaid
flowchart LR
    EC2["🖥️ EC2<br/>sg-ec2"] -->|"TCP 2049"| EFS["📁 EFS Mount Target<br/>sg-efs<br/>Inbound: NFS 2049 from sg-ec2"]
```

### 🪜 Step 2: Create the File System (Console)

1. Console → search **EFS** → **Create file system**.
2. Click **Customize** (to control networking) and fill in:

| Section | Setting |
|---------|---------|
| **Name** | `shared-efs` |
| **File system type** | **Regional** (multi-AZ, recommended) or One Zone |
| **Automatic backups** | Enabled (recommended) |
| **Lifecycle management** | e.g. transition to IA after 30 days (optional) |
| **Encryption** | Enable encryption of data at rest (default KMS key is fine) |
| **Throughput mode** | **Elastic** (default) |
| **Performance mode** | **General Purpose** |

3. **Network:**
   - **VPC:** the same VPC as your EC2 instances.
   - **Mount targets:** one per AZ you use. Select the **subnet** and replace the default security group with **`efs-sg`**.
4. (Optional) **File system policy:** e.g. enforce encryption in transit.
5. **Review → Create**.
6. Wait until **File system state = Available** and mount targets show **Available**.
7. Note the **File system ID**, e.g. `fs-0abc1234def567890`.

### 🧪 CLI Example

```bash
aws efs create-file-system \
  --performance-mode generalPurpose \
  --throughput-mode elastic \
  --encrypted \
  --tags Key=Name,Value=shared-efs

aws efs create-mount-target \
  --file-system-id fs-0abc1234def567890 \
  --subnet-id subnet-0123456789abcdef0 \
  --security-groups sg-0123456789abcdef0
```

---

## 3.4 Attach and Mount the EFS File System

The EFS console's **Attach** button shows ready-made mount commands for your file system. Two methods:

| Method | Package | When |
|--------|---------|------|
| **EFS mount helper** (`mount -t efs`) | `amazon-efs-utils` | Easiest on **Amazon Linux**; supports **TLS** and IAM auth |
| **Standard NFS client** (`mount -t nfs4`) | `nfs-common` (Ubuntu) / `nfs-utils` (RHEL) | Works anywhere; simple on **Ubuntu** |

### 🅰️ Method A: Standard NFS Client (works on Ubuntu)

```bash
# 1. Install the NFS client
sudo apt update
sudo apt install -y nfs-common

# 2. Create the mount point
sudo mkdir -p /mnt/efs

# 3. Mount (replace the file system ID and Region)
sudo mount -t nfs4 \
  -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport \
  fs-0abc1234def567890.efs.ap-south-1.amazonaws.com:/ /mnt/efs

# 4. Verify
df -h /mnt/efs
mount | grep efs
```

> [!TIP]
> `df -h` shows EFS size as `8.0E` (exabytes). That is normal, as EFS is elastic and doesn't have a fixed capacity.

### 🅱️ Method B: EFS Mount Helper (Amazon Linux)

```bash
# Amazon Linux 2023 / Amazon Linux 2
sudo dnf install -y amazon-efs-utils      # on Amazon Linux 2 use: sudo yum install -y amazon-efs-utils

sudo mkdir -p /mnt/efs
sudo mount -t efs -o tls fs-0abc1234def567890:/ /mnt/efs     # TLS = encryption in transit
df -h /mnt/efs
```

### 🧪 Test That It Is Shared

```bash
# On Instance A
echo "Hello from instance A" | sudo tee /mnt/efs/test.txt

# On Instance B (after mounting the same file system)
cat /mnt/efs/test.txt
# → Hello from instance A
```

Both servers see the **same files instantly**, so EFS is perfect for web content shared across a fleet.

### 🔐 Fix Write Permissions

A new EFS root is owned by `root`. Give your user access:

```bash
sudo chown ubuntu:ubuntu /mnt/efs        # or: sudo chmod 777 /mnt/efs (only for learning)
touch /mnt/efs/myfile.txt
```

### 📌 Make the EFS Mount Permanent (`/etc/fstab`)

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

**Standard NFS client (Ubuntu):**

```text
fs-0abc1234def567890.efs.ap-south-1.amazonaws.com:/ /mnt/efs nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport,_netdev,nofail 0 0
```

**EFS mount helper (Amazon Linux):**

```text
fs-0abc1234def567890:/ /mnt/efs efs _netdev,tls,nofail 0 0
```

Test without rebooting:

```bash
sudo umount /mnt/efs
sudo mount -a
df -h /mnt/efs
```

| Option | Why |
|--------|-----|
| `_netdev` | Wait for networking before mounting |
| `nofail` | Don't block boot if EFS is unreachable |
| `hard` | Retry I/O forever instead of returning errors (safer for data integrity) |
| `noresvport` | Use a new source port on reconnect, which helps recovery after network issues |
| `tls` (helper only) | Encrypt data in transit |

### 🧩 Using EFS for a Web Server (Example)

```bash
sudo mount -t nfs4 -o nfsvers=4.1,... fs-0abc1234def567890.efs.ap-south-1.amazonaws.com:/ /var/www/html
```

Every web server in an Auto Scaling Group mounting the same EFS serves **identical content**, with no need to copy files between servers.

### 🧹 Unmount and Cleanup

```bash
sudo umount /mnt/efs
```

Then delete in this order: remove the `/etc/fstab` entry → **delete mount targets** → **delete the file system** (EFS console). Remember that unused file systems keep costing money if they store data.

---

# 📝 Quick Revision Cheat Sheet

### 🔑 Core Concepts

| Term | One-liner |
|------|-----------|
| EBS | Persistent block storage (virtual disk) for EC2, **AZ-specific** |
| gp3 | Default SSD: 3,000 IOPS / 125 MiB/s baseline, tune IOPS independent of size |
| io2 | High-performance, high-durability SSD for critical databases, supports Multi-Attach |
| st1 / sc1 | HDD for throughput / cold data, **cannot be boot volumes** |
| Elastic Volumes | Change size/type/IOPS live; size can only **increase** |
| Partition | Section of a disk (`fdisk`) |
| File system | Structure to store files (`mkfs.ext4`, `mkfs.xfs`) |
| `/etc/fstab` | Table of permanent mounts, so use **UUID** and `nofail` |
| Snapshot | Incremental, Region-level backup of a volume |
| DLM | Automates snapshot creation/retention based on **tags** |
| NFS | Protocol to share files over a network (**TCP 2049**) |
| EFS | Managed, elastic NFS for Linux; multi-AZ; shared by many instances |
| Mount target | EFS endpoint in each AZ, protected by a security group |

### ⌨️ Command Cheat Sheet

```bash
# ---------- EBS: find, partition, format, mount ----------
lsblk                                   # list disks
sudo file -s /dev/nvme1n1               # "data" = empty
sudo fdisk /dev/nvme1n1                 # n, p, 1, Enter, Enter, w
sudo mkfs.ext4 /dev/nvme1n1p1           # format (ERASES data)
sudo mkdir /data
sudo mount /dev/nvme1n1p1 /data
df -h

# ---------- Permanent mount ----------
sudo blkid /dev/nvme1n1p1               # get UUID
sudo cp /etc/fstab /etc/fstab.bak
# add: UUID=<uuid>  /data  ext4  defaults,nofail  0  2
sudo umount /data && sudo mount -a      # TEST before reboot

# ---------- Grow volume ----------
sudo growpart /dev/nvme1n1 1
sudo resize2fs /dev/nvme1n1p1           # ext4  (XFS: sudo xfs_growfs -d /data)

# ---------- Snapshot (CLI) ----------
aws ec2 create-snapshot --volume-id vol-xxxx --description "backup"
aws ec2 create-volume --snapshot-id snap-xxxx --availability-zone ap-south-1a

# ---------- EFS (Ubuntu) ----------
sudo apt install -y nfs-common
sudo mkdir -p /mnt/efs
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport \
  fs-xxxx.efs.<region>.amazonaws.com:/ /mnt/efs
```

### 🔢 Remember These Numbers

```text
NFS port: 2049 (TCP)      |  EFS protocol: NFS 4.1 / 4.0
fstab fields: 6           |  fsck order: 0 skip, 1 root, 2 others
gp3 baseline: 3,000 IOPS + 125 MiB/s   |  gp2: 3 IOPS per GiB
```

### ⚖️ Key Comparisons

| | | |
|---|---|---|
| **EBS**: one instance, one AZ | vs | **EFS**: many instances, many AZs |
| **gp3**: IOPS independent of size | vs | **gp2**: IOPS tied to size |
| **Snapshot**: backs up a volume's data | vs | **AMI**: launchable image of an instance |
| **mount** = temporary | vs | **/etc/fstab** = permanent |
| **Manual snapshot** | vs | **DLM policy** = automated, tag-based |
| **Stop instance**: EBS still billed | vs | **Delete volume**: billing stops |
| **EFS**: Linux only (NFS) | vs | **FSx for Windows**: SMB for Windows |

---

# 🩺 Troubleshooting Guide

| ❗ Problem | 🔍 Likely cause | ✅ Fix |
|-----------|----------------|--------|
| New volume not visible in `lsblk` | Not attached, or volume is in a different AZ | Check attachment state; the volume and instance must be in the **same AZ** |
| Volume can't be attached to my instance | AZ mismatch, or volume already attached elsewhere | Create a snapshot and restore it in the right AZ, or detach it first |
| Device named `/dev/sdf` doesn't exist | Nitro instances show NVMe names | Use `lsblk` and look for `/dev/nvme1n1` |
| `mount: wrong fs type, bad option, bad superblock` | No file system yet, or wrong device/partition | Run `file -s`, create a file system with `mkfs` (only if empty) |
| Mounted volume is **empty** after restore | You ran `mkfs` on a restored volume | Always **skip `mkfs`** for snapshot-restored volumes (the data is gone once formatted; restore again from the snapshot) |
| `Permission denied` writing to `/data` | Mount root is owned by root | `sudo chown -R ubuntu:ubuntu /data` |
| Mount disappears after reboot | Only temporary `mount` was used | Add an `/etc/fstab` entry |
| Instance won't boot / stuck after editing fstab | Bad or missing device in fstab without `nofail` | Use **EC2 Serial Console** or a rescue instance to fix `/etc/fstab`; use `nofail` in future |
| `mount -a` fails with "special device does not exist" | Wrong UUID | Re-check with `sudo blkid` |
| Volume size increased but `df -h` unchanged | Partition/file system not extended | `growpart` then `resize2fs` / `xfs_growfs` |
| XFS: "duplicate UUID" mounting restored volume | Same UUID as the original mounted volume | `sudo mount -o nouuid ...` |
| Snapshot stuck at "pending" | Large first snapshot | Wait; it is incremental afterwards |
| Restored volume feels slow at first | Lazy loading from S3 | Pre-warm, or use Fast Snapshot Restore |
| DLM policy didn't create snapshots | Policy disabled, wrong tags, time not reached (UTC!), or IAM role problem | Check policy status, target tags, UTC schedule, role |
| EFS mount hangs / times out | Security group blocks **TCP 2049**, no mount target in that AZ, or wrong VPC | Allow NFS 2049 from the instance SG; create a mount target in the instance's AZ |
| `mount.nfs4: Failed to resolve server` | DNS resolution off in VPC, or wrong ID/Region | Enable **DNS hostnames & DNS resolution** on the VPC; verify the file system ID and Region |
| `mount: unknown filesystem type 'efs'` | `amazon-efs-utils` not installed | Install it, or use `-t nfs4` |
| `Permission denied` on EFS | New root is owned by root; POSIX permissions | `chown`/`chmod` the directory, or use an **access point** |
| EFS auto-mount fails at boot | Network not ready | Add `_netdev` (and `nofail`) in fstab |
| Unexpected storage bill | Orphaned volumes, old snapshots, unused EFS | Delete "available" volumes, review snapshot retention, delete unused EFS |

---

# 🎤 Interview Questions

<details>
<summary><b>1. What is Amazon EBS and how does it differ from Instance Store?</b></summary>

EBS is **persistent, network-attached block storage** that survives stop/start and can be snapshotted and re-attached. Instance Store is **temporary local storage** on the host whose data is lost when the instance stops or terminates.
</details>

<details>
<summary><b>2. Can an EBS volume be attached to an instance in a different Availability Zone?</b></summary>

No. A volume and its instance must be in the **same AZ**. To move data across AZs, create a **snapshot** and **restore a new volume** in the target AZ.
</details>

<details>
<summary><b>3. Name the EBS volume types and when you would use each.</b></summary>

**gp3/gp2** (general purpose SSD: boot volumes, apps), **io2/io1** (provisioned IOPS SSD: critical databases), **st1** (throughput HDD: logs, big data), **sc1** (cold HDD: infrequent access). HDD types cannot be boot volumes.
</details>

<details>
<summary><b>4. Why choose gp3 over gp2?</b></summary>

gp3 gives a **3,000 IOPS / 125 MiB/s baseline at any size**, lets you provision IOPS and throughput **independently of capacity**, and costs about **20% less per GiB**.
</details>

<details>
<summary><b>5. What are the steps to use a newly attached EBS volume on Linux?</b></summary>

Verify with `lsblk` → partition with `fdisk` → format with `mkfs.ext4`/`mkfs.xfs` → create a directory → `mount` → add to `/etc/fstab` for persistence.
</details>

<details>
<summary><b>6. Why use a UUID instead of a device name in /etc/fstab?</b></summary>

Device names (`/dev/nvme1n1p1`) can change across reboots or attachment order. A **UUID is unique and stable**, so the correct disk is always mounted.
</details>

<details>
<summary><b>7. What does the <code>nofail</code> option do?</b></summary>

It lets the system **continue booting even if the device is missing or fails to mount**, instead of dropping into emergency mode. It's strongly recommended for secondary EBS volumes and network mounts.
</details>

<details>
<summary><b>8. How do EBS snapshots work?</b></summary>

They are **incremental, point-in-time** backups stored durably by AWS. The first copies all used blocks; later ones copy only changed blocks. Deleting an older snapshot doesn't break newer ones. Snapshots are Regional and can be copied or shared.
</details>

<details>
<summary><b>9. How do you restore from a snapshot?</b></summary>

**Create volume from snapshot** in the desired AZ → attach it to an instance → **mount it** (without running `mkfs`).
</details>

<details>
<summary><b>10. How can you automate EBS backups?</b></summary>

With **Amazon Data Lifecycle Manager**: create a lifecycle policy targeting resources by **tag**, set a **schedule** and **retention** (count or age), and let DLM create and delete snapshots automatically. For cross-service backup, use **AWS Backup**.
</details>

<details>
<summary><b>11. Can you resize an EBS volume without downtime? Can you shrink it?</b></summary>

You can **increase** size, change type and IOPS **while in use** using Elastic Volumes, then extend the partition and file system. You **cannot shrink** a volume; create a smaller one and copy the data.
</details>

<details>
<summary><b>12. What is NFS and which port does it use?</b></summary>

Network File System lets clients mount a remote directory as if it were local, using **TCP port 2049** for NFSv4.
</details>

<details>
<summary><b>13. What is Amazon EFS and when would you use it instead of EBS?</b></summary>

EFS is a **managed, elastic, shared NFS file system** for Linux, accessible from many instances across multiple AZs at once. Use it when **multiple servers need the same files** (web content, shared data, CI artifacts). Use EBS for a single instance's dedicated block storage.
</details>

<details>
<summary><b>14. What are EFS mount targets and which security group rule is required?</b></summary>

A mount target is an **endpoint (ENI) in each AZ** that instances use to reach EFS. Its security group must allow **inbound NFS (TCP 2049)** from the instances' security group.
</details>

<details>
<summary><b>15. Does EFS support Windows?</b></summary>

No. EFS supports **Linux (NFS)**. For Windows shared storage use **Amazon FSx for Windows File Server (SMB)**.
</details>

<details>
<summary><b>16. Name EFS storage classes and throughput modes.</b></summary>

Storage classes: **Standard, Standard-IA, Archive**, plus **One Zone** variants. Throughput modes: **Elastic, Provisioned, Bursting**. Lifecycle management moves cold files to cheaper classes automatically.
</details>

---

# 🧠 Best Practices Summary

| Area | Do ✅ | Don't ❌ |
|------|------|---------|
| **Volume choice** | Use **gp3** by default; right-size IOPS | Pay for io2 when gp3 is enough |
| **Formatting** | Check with `file -s` / `lsblk -f` first | Run `mkfs` on a disk that holds data |
| **Mounting** | Use **UUID + `nofail`** in fstab; run `mount -a` before reboot | Edit fstab without a backup or test |
| **Encryption** | Enable EBS/EFS encryption (KMS); use TLS for EFS in transit | Store sensitive data unencrypted |
| **Backups** | Automate with **DLM / AWS Backup**; follow 3-2-1; **test restores** | Rely on manual snapshots only |
| **Retention** | Set sensible retention; copy critical snapshots cross-Region | Keep snapshots forever by accident |
| **EFS security** | Restrict `efs-sg` to the instance SG; use access points and file system policies | Open port 2049 to `0.0.0.0/0` |
| **Cost** | Delete unattached volumes, old snapshots, unused EFS; use EFS lifecycle (IA) | Forget "available" volumes |
| **Resilience** | Use EFS Regional for multi-AZ apps | Depend on a single EBS volume for shared data |
| **Governance** | Tag volumes (`Backup`, `Env`, `Owner`) | Leave resources untagged |

---

<div align="center">

### 🎓 Happy Learning!

*Practice every command yourself, break things in a test environment (not in production), and always clean up after yourself.* ☁️

</div>
