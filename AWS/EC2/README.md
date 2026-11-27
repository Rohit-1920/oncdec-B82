<div align="center">

# ☁️ AWS EC2 — Complete Study Notes

### From Virtualization Basics to Launch Templates

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-Server-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-Web_Server-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner_→_Intermediate-blue?style=for-the-badge)

*Hands-on, beginner-friendly notes with diagrams, commands, tables, labs and revision cheat-sheets.*

</div>

---

## 📚 Table of Contents

| # | Module | What you will learn |
|---|--------|---------------------|
| 1 | [Virtualization & Cloud Computing](#-module-1--virtualization--cloud-computing) | Virtualization, hypervisors, IaaS/PaaS/SaaS, AWS account creation |
| 2 | [Getting Started with AWS & EC2](#-module-2--getting-started-with-aws--ec2) | Console, Regions vs AZs, first Ubuntu instance |
| 3 | [Security Groups, Windows & Remote Access](#-module-3--security-groups-windows-instance--remote-access) | SSH/RDP ports, Windows EC2, connecting to machines |
| 4 | [Linux Essentials & Web Server](#-module-4--linux-essentials--web-server-deployment) | Key-based SSH, new users, NGINX deployment |
| 5 | [EC2 Dashboard & Advanced Features](#-module-5--ec2-dashboard--advanced-features) | Instance types, status checks, AMI, Launch Templates, pricing |
| 6 | [Cheat Sheet](#-quick-revision-cheat-sheet) | One-page revision |
| 7 | [Troubleshooting](#-troubleshooting-guide) | Common errors and fixes |
| 8 | [Interview Questions](#-interview-questions) | Self-test |
| 9 | [Practice Labs](#-practice-labs) | Do-it-yourself exercises |

> [!TIP]
> Read the notes in order, then do the **Practice Labs** at the end. Hands-on practice is what makes this stick.

---

# 🧩 Module 1 — Virtualization & Cloud Computing

## 1.1 Introduction to Virtualization

**Virtualization** is the technology that lets **one physical machine run multiple isolated virtual machines (VMs)**, each behaving like a complete computer with its own OS, CPU, RAM, storage and network.

### 🤔 Why was it needed?

| Before virtualization | After virtualization |
|-----------------------|----------------------|
| 1 server = 1 application | 1 server = many VMs |
| Servers sat at 10–15% utilization | Hardware used efficiently |
| Buying hardware took weeks | A VM is ready in minutes |
| High power, cooling, space cost | Lower cost |
| Hard to back up or move | VMs can be copied, snapshotted, migrated |

### 🏗️ How it works

```mermaid
flowchart TB
    HW["🖥️ Physical Hardware<br/>(CPU, RAM, Disk, NIC)"]
    HV["⚙️ Hypervisor<br/>(Virtual Machine Monitor)"]
    VM1["VM 1<br/>Ubuntu + App A"]
    VM2["VM 2<br/>Windows + App B"]
    VM3["VM 3<br/>Amazon Linux + App C"]
    HW --> HV
    HV --> VM1
    HV --> VM2
    HV --> VM3
```

The **hypervisor** is the software layer that creates, runs and isolates VMs, and shares the physical resources among them.

### 🔹 Types of Hypervisors

| | **Type 1 (Bare-metal)** | **Type 2 (Hosted)** |
|---|---|---|
| Runs on | Directly on hardware | On top of a host OS |
| Performance | High | Lower (extra OS layer) |
| Used for | Data centers, cloud providers | Learning, desktops, testing |
| Examples | VMware ESXi, Microsoft Hyper-V, KVM, Xen | VirtualBox, VMware Workstation, Parallels |

> [!NOTE]
> AWS runs its own **Nitro System**, a lightweight KVM-based hypervisor with dedicated hardware cards. This is why EC2 gives near bare-metal performance.

### 🔹 Types of Virtualization

- **Server virtualization**: many VMs on one server (what EC2 is built on)
- **Storage virtualization**: pooling physical disks into logical volumes
- **Network virtualization**: virtual switches, routers, firewalls (like AWS VPC)
- **Desktop virtualization**: remote desktops (VDI)
- **OS-level virtualization**: containers such as Docker

### 🔹 VM vs Container (quick comparison)

| Feature | Virtual Machine | Container |
|---------|----------------|-----------|
| Isolation | Full OS per VM | Shares host kernel |
| Size | GBs | MBs |
| Startup | Minutes | Seconds |
| Best for | Different OSes, strong isolation | Microservices, fast scaling |

---

## 1.2 Virtualization vs Cloud Computing

> [!IMPORTANT]
> **Virtualization is a technology. Cloud computing is a service model built on top of it.** They are not the same thing.

| Aspect | Virtualization | Cloud Computing |
|--------|----------------|-----------------|
| What is it? | Technology that splits hardware into VMs | Delivery of IT services over the internet |
| Who manages it? | Your own IT team | The provider (AWS, Azure, GCP) |
| Self-service | Usually no | Yes: console, CLI, API |
| Scalability | Limited by your hardware | Practically unlimited |
| Billing | Capital expense (buy hardware) | Pay-as-you-go (operating expense) |
| Elasticity | Manual | Automatic |
| Example | VMware in your office | Launching an EC2 instance |

### ☁️ Five Essential Characteristics of Cloud (NIST)

1. **On-demand self-service**: provision resources without calling anyone
2. **Broad network access**: reachable over the internet
3. **Resource pooling**: multi-tenant, shared hardware
4. **Rapid elasticity**: scale up or down quickly
5. **Measured service**: pay only for what you use

### ✅ Benefits of Cloud

- 💰 Pay-as-you-go pricing
- 🚀 Speed and agility
- 🌍 Global reach in minutes
- 📈 Elastic scaling
- 🔐 Strong built-in security tooling
- 🛠️ No hardware maintenance

---

## 1.3 Cloud Service Models: IaaS, PaaS, SaaS

```mermaid
flowchart LR
    subgraph IaaS["IaaS: Infrastructure as a Service"]
    A["You manage:<br/>OS, Runtime, App, Data"]
    end
    subgraph PaaS["PaaS: Platform as a Service"]
    B["You manage:<br/>App, Data"]
    end
    subgraph SaaS["SaaS: Software as a Service"]
    C["You manage:<br/>Just your usage"]
    end
    IaaS --> PaaS --> SaaS
```

### 🧱 Responsibility Matrix

| Layer | On-Premises | IaaS | PaaS | SaaS |
|-------|:-----------:|:----:|:----:|:----:|
| Application | You | You | You | Provider |
| Data | You | You | You | Provider* |
| Runtime | You | You | Provider | Provider |
| Operating System | You | You | Provider | Provider |
| Virtualization | You | Provider | Provider | Provider |
| Servers / Storage / Network | You | Provider | Provider | Provider |

*You are always responsible for your own data governance and access control.

### 📦 Model Summary

| Model | Meaning | AWS Examples | Other Examples | Analogy 🍕 |
|-------|---------|--------------|----------------|------------|
| **IaaS** | Raw compute, storage, network | **EC2**, EBS, VPC | Azure VMs | Rent a kitchen and cook yourself |
| **PaaS** | Platform to run your code | Elastic Beanstalk, RDS, Lambda* | Heroku, Google App Engine | Ingredients and kitchen provided; you cook |
| **SaaS** | Ready-to-use software | WorkMail, Amazon Chime | Gmail, Office 365, Salesforce | Order a ready pizza |

*Lambda is often classified as FaaS (serverless), a close relative of PaaS.

> [!NOTE]
> **EC2 is IaaS.** You get a virtual server and you are responsible for the OS, patches, software and security configuration.

### 🌐 Cloud Deployment Models

| Model | Description |
|-------|-------------|
| **Public** | Shared provider infrastructure (AWS, Azure, GCP) |
| **Private** | Dedicated to one organization |
| **Hybrid** | Public + private connected together |
| **Multi-cloud** | Using more than one public provider |

### 🤝 AWS Shared Responsibility Model

| Responsibility | Owner |
|----------------|-------|
| **Security *of* the cloud**: data centers, hardware, hypervisor | ☁️ AWS |
| **Security *in* the cloud**: OS patches, firewall rules, IAM, data, encryption | 👤 You |

---

## 1.4 AWS Account Creation

### 📋 Prerequisites

- A valid **email address** (unique to this account)
- A **mobile number** (for verification)
- A **debit/credit card** with international payments enabled (a small verification charge may appear and be reversed)
- Government ID/address details may be requested in some regions

### 🪜 Step-by-Step

1. Open **https://aws.amazon.com** and click **Create an AWS Account**.
2. Enter your **root user email** and an **AWS account name**, then verify the email code.
3. Set a **strong root password**.
4. Choose account type (**Personal** for learning, **Business** for companies) and fill in contact details.
5. Add **payment information** (card details).
6. Verify your **phone number** (SMS or voice call).
7. Choose a **support plan** (select **Basic / free** for learning).
8. Sign in to the **AWS Management Console** as the root user.

> [!WARNING]
> The **root user** has unlimited power. Never use it for daily work.

### 🔐 Must-do Right After Creating an Account

| ✅ Step | Why |
|--------|-----|
| Enable **MFA** on the root user | Protects against password theft |
| Create an **IAM user** (or IAM Identity Center user) with admin permissions for daily work | Avoid using root |
| Set up a **Budget / Billing alert** (Billing → Budgets) | Avoid surprise bills |
| Choose your default **Region** (e.g. `ap-south-1` Mumbai) | Resources are regional |
| Never share or commit access keys to GitHub | Leaked keys are abused within minutes |

### 💸 Free Tier Reminder

AWS offers a free tier / starter credits for new accounts, but the **terms change over time**. Always check the current rules on the AWS Free Tier page and the **Billing → Free Tier** dashboard. Stop or terminate lab resources when you finish.

---

# 🚀 Module 2 — Getting Started with AWS & EC2

## 2.1 Introduction to the AWS Management Console

When you sign in you land on the **Console Home**. Key parts:

| Area | Purpose |
|------|---------|
| 🔍 **Search bar** | Find any service quickly (`Alt+S`) |
| 🌍 **Region selector** (top right) | Choose where resources are created |
| 👤 **Account menu** | Account, billing, security credentials, sign out |
| 🧰 **Services menu** | All AWS services by category |
| 🏠 **Recently visited** | Shortcuts to services you used |
| 💰 **Cost and usage widget** | Quick view of spending |
| ⌨️ **CloudShell** (terminal icon) | Browser-based CLI with your credentials |

> [!TIP]
> Always check the **Region** in the top-right corner before creating anything. "I can't see my instance" is usually because you are in a different region.

---

## 2.2 Region vs Availability Zone (AZ)

```mermaid
flowchart TB
    subgraph R["🌍 Region: ap-south-1 (Mumbai)"]
        subgraph AZ1["AZ: ap-south-1a<br/>(1+ data centers)"]
            I1["EC2"]
        end
        subgraph AZ2["AZ: ap-south-1b<br/>(1+ data centers)"]
            I2["EC2"]
        end
        subgraph AZ3["AZ: ap-south-1c<br/>(1+ data centers)"]
            I3["EC2"]
        end
    end
```

| Concept | Region | Availability Zone |
|---------|--------|-------------------|
| Definition | A separate **geographic area** | One or more **isolated data centers** inside a Region |
| Example | `ap-south-1` (Mumbai), `us-east-1` (N. Virginia) | `ap-south-1a`, `ap-south-1b` |
| Isolation | Fully independent from other Regions | Independent power, cooling, networking, but connected by low-latency links |
| Purpose | Latency, compliance, data residency | **High availability** and fault tolerance |
| Typical count | 30+ Regions worldwide | Usually 3 or more per Region |

### 🧠 Key Points

- Most AWS resources are **regional** (EC2, VPC, RDS). IAM and Route 53 are **global**.
- Data **does not leave a Region** unless you move it.
- Spread workloads across **multiple AZs** so one failure doesn't take you down.
- **Choosing a Region**: compliance, latency to users, service availability, price.
- Besides Regions and AZs there are also **Edge Locations** (CloudFront CDN) and **Local Zones**.
- For India: Mumbai (`ap-south-1`) and Hyderabad (`ap-south-2`) are the Regions.

---

## 2.3 Introduction to the EC2 Service

**Amazon EC2 (Elastic Compute Cloud)** provides **resizable virtual servers (instances)** in the AWS cloud. It is AWS's core **IaaS** compute service.

### ✨ Why "Elastic"?

You can launch one or hundreds of servers, resize them, and shut them down, paying **per second** (Linux) or per hour/second depending on the OS and pricing model.

### 🧱 Core EC2 Building Blocks

| Component | Description |
|-----------|-------------|
| **Instance** | The virtual server |
| **AMI** | Template (OS + software) used to launch an instance |
| **Instance type** | CPU, RAM, network capacity (e.g. `t3.micro`) |
| **Key pair** | Public/private key used for secure login |
| **Security Group** | Virtual firewall for the instance |
| **EBS volume** | Persistent block storage (the "hard disk") |
| **VPC / Subnet** | The network the instance lives in |
| **Elastic IP** | Static public IPv4 address |
| **Tags** | Key-value labels for organization and billing |
| **User data** | Script that runs automatically at first boot |

### 🔄 Instance Lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running
    running --> stopping
    stopping --> stopped
    stopped --> pending : Start
    running --> shutting_down : Terminate
    stopped --> shutting_down : Terminate
    shutting_down --> terminated
    terminated --> [*]
    running --> running : Reboot
```

| State | Billed for compute? | Notes |
|-------|:-------------------:|-------|
| **pending** | No | Starting up |
| **running** | ✅ Yes | Ready to use |
| **stopping / stopped** | ❌ No | **EBS storage is still billed**; public IP changes on restart (unless Elastic IP) |
| **shutting-down / terminated** | ❌ No | Instance deleted permanently; root volume deleted by default |

> [!WARNING]
> **Stop ≠ Terminate.** Stop keeps your data on EBS. Terminate deletes the instance and, by default, its root volume. Terminate cannot be undone.

### 💾 Storage Quick Notes

- **EBS (Elastic Block Store)**: persistent, network-attached disk. Survives stop/start.
- **Instance Store**: temporary disk physically attached to the host. **Data is lost** when the instance is stopped or terminated.

### 🌐 IP Addressing Quick Notes

| Type | Behavior |
|------|----------|
| **Private IP** | Fixed for the life of the instance, reachable inside the VPC only |
| **Public IP** | Auto-assigned, **changes on stop/start** |
| **Elastic IP** | Static public IPv4 you own until released |

> [!NOTE]
> AWS charges for **all public IPv4 addresses** (including those attached to running instances). Release Elastic IPs you are not using.

---

## 2.4 Lab: Create Your First Ubuntu Instance

### 🪜 Steps

1. Console → **EC2** → **Instances** → **Launch instances**.
2. **Name and tags**: `my-first-ubuntu`.
3. **Application and OS Images (AMI)**: choose **Ubuntu Server 22.04 or 24.04 LTS** (marked *Free tier eligible* if applicable).
4. **Instance type**: `t2.micro` or `t3.micro` (whichever is free-tier eligible in your Region).
5. **Key pair (login)**: click **Create new key pair**.
   - Name: `my-ec2-key`
   - Type: **RSA** (or ED25519)
   - Format: **`.pem`** (Linux/macOS/Windows 10+ OpenSSH) or **`.ppk`** (PuTTY)
   - The file downloads **only once. Store it safely.**
6. **Network settings**:
   - Keep default VPC and subnet.
   - **Auto-assign public IP**: Enable.
   - **Security group**: create new, allow **SSH (22)** from **My IP**.
7. **Configure storage**: 8 GiB `gp3` is fine.
8. Review the **Summary** panel and click **Launch instance**.
9. Wait until **Instance state = Running** and **Status check = 2/2 checks passed**.

### 🔌 Connect to the Instance

**Option A: EC2 Instance Connect (browser)**
Instances → select instance → **Connect** → *EC2 Instance Connect* → **Connect**.

**Option B: SSH from your terminal**

```bash
# 1. Protect the private key (SSH refuses keys that are too open)
chmod 400 my-ec2-key.pem

# 2. Connect (default username for Ubuntu AMIs is "ubuntu")
ssh -i my-ec2-key.pem ubuntu@<PUBLIC_IP>
```

### 👤 Default Usernames by AMI

| AMI | Default user |
|-----|--------------|
| Ubuntu | `ubuntu` |
| Amazon Linux 2 / 2023 | `ec2-user` |
| RHEL | `ec2-user` |
| Debian | `admin` |
| SUSE | `ec2-user` |
| Windows | `Administrator` |

### ✅ First Commands After Login

```bash
whoami                    # current user
hostnamectl               # OS and hostname info
sudo apt update && sudo apt upgrade -y
df -h                     # disk usage
free -h                   # memory
```

---

# 🔐 Module 3 — Security Groups, Windows Instance & Remote Access

## 3.1 Security Groups

A **Security Group (SG)** is a **virtual, stateful firewall** that controls traffic to and from your EC2 instance (specifically, its network interface).

```mermaid
flowchart LR
    U["👤 Internet User"] -->|"Port 22 / 80 / 443"| SG{"🛡️ Security Group<br/>Inbound Rules"}
    SG -->|Allowed| EC2["🖥️ EC2 Instance"]
    SG -.->|Denied| X["🚫 Dropped"]
    EC2 -->|"Outbound Rules<br/>(default: all allowed)"| NET["🌐 Internet"]
```

### 🔑 Key Characteristics

| Property | Detail |
|----------|--------|
| **Stateful** | If inbound traffic is allowed, the **response is automatically allowed** out (and vice versa) |
| **Allow rules only** | You cannot create "deny" rules |
| **Default inbound** | **All denied** until you add rules |
| **Default outbound** | **All allowed** |
| **Applied at** | Instance (network interface) level |
| **Changes** | Take effect **immediately**, no reboot needed |
| **Multiple SGs** | An instance can have several; rules are combined (union) |
| **Scope** | Tied to a VPC and Region |
| **Source can be** | CIDR block, another SG, or a prefix list |

### 🧾 Anatomy of a Rule

| Field | Example |
|-------|---------|
| **Type** | SSH, HTTP, HTTPS, RDP, Custom TCP |
| **Protocol** | TCP / UDP / ICMP |
| **Port range** | 22, 80, 443, 3389 |
| **Source / Destination** | `203.0.113.5/32` (a single IP), `0.0.0.0/0` (anywhere), `sg-0abc...` |

### 🔢 Important Ports

| Port | Protocol | Service | Used for |
|:----:|:--------:|---------|----------|
| **22** | TCP | **SSH** | Remote login to **Linux** |
| **3389** | TCP | **RDP** | Remote Desktop to **Windows** |
| **80** | TCP | HTTP | Web traffic |
| **443** | TCP | HTTPS | Secure web traffic |
| 3306 | TCP | MySQL | Database |
| 5432 | TCP | PostgreSQL | Database |
| 1433 | TCP | MS SQL Server | Database |

> [!CAUTION]
> Opening **SSH (22)** or **RDP (3389)** to `0.0.0.0/0` exposes your server to the entire internet, where bots scan and brute-force constantly. **Always restrict these ports to *My IP*** (or a VPN/bastion range).

### Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---------|----------------|-------------|
| Level | Instance | Subnet |
| State | **Stateful** | **Stateless** |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules evaluated | Rules processed in number order |
| Default | Deny inbound, allow outbound | Default NACL allows all |

### 🛠️ Creating / Editing a Security Group

1. EC2 → **Network & Security** → **Security Groups** → **Create security group**.
2. Add a name, description and choose the **VPC**.
3. **Inbound rules → Add rule** (Type: SSH, Source: My IP).
4. **Create security group**.

To edit an existing one: select the SG → **Inbound rules** tab → **Edit inbound rules**.

---

## 3.2 Lab: Create a Windows Instance

### 🪜 Steps

1. EC2 → **Launch instances**; name it `my-windows-server`.
2. **AMI**: *Microsoft Windows Server 2022 Base* (or 2025).
3. **Instance type**: `t3.medium` is recommended for a usable desktop. Smaller types (`t2.micro`/`t3.micro`) work but feel slow because Windows needs more RAM.
4. **Key pair**: select an existing key pair or create one. **Windows uses the key pair only to decrypt the Administrator password**, not to log in directly.
5. **Security Group**: allow **RDP (3389)** from **My IP**.
6. **Storage**: default 30 GiB `gp3` or more.
7. **Launch instance** and wait for **2/2 checks passed**.

### 🔓 Get the Administrator Password

1. Select the instance → **Connect** → **RDP client** tab.
2. Click **Get password**.
3. **Upload** your `.pem` private key file → **Decrypt password**.
4. Copy the **Public DNS/IP, username (`Administrator`) and password**.

> [!NOTE]
> The password becomes available a few minutes after launch. If "Get password" fails, wait 4–5 minutes and retry.

---

## 3.3 Remote Access to Linux & Windows

```mermaid
flowchart LR
    PC["💻 Your Computer"]
    PC -->|"SSH (22)<br/>key-based"| L["🐧 Linux EC2"]
    PC -->|"RDP (3389)<br/>username + password"| W["🪟 Windows EC2"]
    PC -.->|"HTTPS (via AWS)<br/>No open port needed"| SSM["Session Manager /<br/>EC2 Instance Connect"]
    SSM -.-> L
    SSM -.-> W
```

### 🐧 Accessing Linux

| Method | Details |
|--------|---------|
| **Terminal (Linux/macOS)** | `ssh -i key.pem ubuntu@<IP>` |
| **PowerShell / CMD (Windows 10/11)** | Built-in OpenSSH: `ssh -i key.pem ubuntu@<IP>` |
| **PuTTY (Windows)** | Convert `.pem` to `.ppk` with **PuTTYgen**, then load it under *Connection → SSH → Auth → Credentials* |
| **EC2 Instance Connect** | Browser-based, from the console's **Connect** button |
| **Session Manager (SSM)** | Browser shell, no inbound port needed; requires an IAM role with SSM permissions |
| **CloudShell** | Browser CLI; connect onward with SSH |

**SSH key permission errors**

```bash
chmod 400 my-ec2-key.pem      # Linux/macOS
```

On Windows, right-click the `.pem` → **Properties → Security → Advanced**: disable inheritance and give only your user **Read** access.

### 🪟 Accessing Windows via RDP

| Your computer | Tool |
|---------------|------|
| **Windows** | **Remote Desktop Connection** (`mstsc`) |
| **macOS** | **Windows App / Microsoft Remote Desktop** (App Store) |
| **Linux** | **Remmina** or `xfreerdp` |

**Steps (Windows PC)**

1. Press `Win + R` → type `mstsc` → Enter.
2. **Computer**: paste the instance **Public IPv4 address/DNS**.
3. Click **Connect** → username `Administrator` → paste the decrypted password.
4. Accept the certificate warning.

### 🆚 SSH vs RDP

| | SSH | RDP |
|---|-----|-----|
| Target OS | Linux | Windows |
| Port | 22 | 3389 |
| Interface | Command line (text) | Graphical desktop |
| Auth | Key pair | Username + password |
| Encrypted | Yes | Yes |

---

# 🛠️ Module 4 — Linux Essentials & Web Server Deployment

## 4.1 SSH Service & Key-Based Authentication

**SSH (Secure Shell)** gives encrypted remote command-line access. The server runs the **`sshd`** daemon (service name `ssh` on Ubuntu) on **port 22**.

### 🔑 How Key-Based Authentication Works

```mermaid
sequenceDiagram
    participant C as 💻 Client (private key)
    participant S as 🖥️ Server (public key in authorized_keys)
    C->>S: 1. I want to log in as "ubuntu"
    S->>C: 2. Here is a random challenge
    C->>S: 3. Signed with my PRIVATE key
    S->>S: 4. Verify using stored PUBLIC key
    S-->>C: 5. ✅ Access granted (no password sent)
```

| Key | Where it lives | Share it? |
|-----|----------------|-----------|
| **Private key** (`.pem`, `id_ed25519`) | Your computer | ❌ **Never** |
| **Public key** (`.pub`) | Server: `~/.ssh/authorized_keys` | ✅ Safe to share |

### ✅ Why keys beat passwords

- Not guessable or brute-forceable like passwords
- Nothing secret travels over the network
- Easy to revoke (remove one line)
- Works well for automation

### 📂 Important SSH Files

| File | Purpose |
|------|---------|
| `~/.ssh/authorized_keys` | Public keys allowed to log in as that user |
| `~/.ssh/id_ed25519` / `id_rsa` | Your private key (client side) |
| `~/.ssh/known_hosts` | Servers your client has trusted before |
| `/etc/ssh/sshd_config` | Server configuration |
| `/etc/ssh/sshd_config.d/*.conf` | Drop-in overrides (checked before the main file's later lines) |

### 🔒 Required Permissions

```text
~/.ssh                    → 700  (drwx------)
~/.ssh/authorized_keys    → 600  (-rw-------)
Private key               → 400 or 600
```

If these are too open, SSH **silently ignores** the keys.

---

## 4.2 Practical: Create Another Login User (with SSH key)

> Goal: create a user `devuser` who can log in with **their own key pair**, without sharing the original `.pem`.

### Step 1: Create the user (on the server)

```bash
sudo adduser devuser                 # asks for password and details
sudo usermod -aG sudo devuser        # optional: give admin (sudo) rights
id devuser                           # verify
```

### Step 2: Generate a key pair (on the **user's own computer**)

```bash
ssh-keygen -t ed25519 -C "devuser@mylaptop"
# Press Enter to accept the default path; set a passphrase (recommended)
cat ~/.ssh/id_ed25519.pub            # copy this single line
```

### Step 3: Install the public key (on the server)

```bash
sudo mkdir -p /home/devuser/.ssh
sudo nano /home/devuser/.ssh/authorized_keys     # paste the public key, save

sudo chmod 700 /home/devuser/.ssh
sudo chmod 600 /home/devuser/.ssh/authorized_keys
sudo chown -R devuser:devuser /home/devuser/.ssh
```

*Shortcut: from the user's machine, if password login is still enabled:*

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub devuser@<PUBLIC_IP>
```

### Step 4: Test (open a **new** terminal)

```bash
ssh -i ~/.ssh/id_ed25519 devuser@<PUBLIC_IP>
```

### Step 5 (optional hardening): disable password login

```bash
sudo nano /etc/ssh/sshd_config
#   PasswordAuthentication no
#   PermitRootLogin no

# Ubuntu cloud images may override this here, so check:
grep -r "PasswordAuthentication" /etc/ssh/sshd_config.d/

sudo sshd -t                         # test config for syntax errors
sudo systemctl restart ssh           # service is "ssh" on Ubuntu ("sshd" on RHEL/Amazon Linux)
```

> [!CAUTION]
> Keep your **current SSH session open** while testing a new login in another window. A typo in `sshd_config` can lock you out of the server.

### 🧰 Handy User Management Commands

| Task | Command |
|------|---------|
| Add user | `sudo adduser name` |
| Set/change password | `sudo passwd name` |
| Add to sudo group | `sudo usermod -aG sudo name` |
| Switch user | `su - name` |
| List users | `cut -d: -f1 /etc/passwd` |
| Lock account | `sudo usermod -L name` |
| Delete user + home | `sudo deluser --remove-home name` |
| Who is logged in | `who` / `w` |

---

## 4.3 Deploy a Web Server Using NGINX

**NGINX** (pronounced "engine-x") is a fast, lightweight **web server**, **reverse proxy** and **load balancer**.

```mermaid
flowchart LR
    B["🌐 Browser"] -->|"HTTP :80"| SG["🛡️ Security Group"]
    SG --> N["NGINX on EC2"]
    N --> F["📄 /var/www/html/index.html"]
```

### 🪜 Step 1: Open port 80 in the Security Group

EC2 → Instance → **Security** tab → click the SG → **Edit inbound rules** → **Add rule**:
**HTTP | TCP | 80 | 0.0.0.0/0**. (Also add **HTTPS 443** if you plan to use SSL.)

### 🪜 Step 2: Install NGINX

```bash
sudo apt update
sudo apt install nginx -y
```

### 🪜 Step 3: Manage the service

```bash
sudo systemctl status nginx          # is it running?
sudo systemctl start nginx
sudo systemctl enable nginx          # auto-start on boot
sudo systemctl restart nginx         # full restart
sudo systemctl reload nginx          # reload config with no downtime
```

### 🪜 Step 4: Test

Open `http://<PUBLIC_IP>` in a browser. You should see **"Welcome to nginx!"**.
From the server: `curl http://localhost`

> [!NOTE]
> Use **`http://`**, not `https://`. Some browsers auto-upgrade to HTTPS and show a timeout because port 443 isn't configured.

### 🪜 Step 5: Deploy your own page

```bash
sudo nano /var/www/html/index.html
```

```html
<!DOCTYPE html>
<html>
<head><title>My EC2 Website</title></head>
<body style="font-family:Arial; text-align:center; margin-top:15%">
  <h1>🚀 Hello from my EC2 instance!</h1>
  <p>Served by NGINX on Ubuntu.</p>
</body>
</html>
```

Refresh the browser to see the change.

### 📁 Important NGINX Paths

| Path | Purpose |
|------|---------|
| `/var/www/html/` | Default web root (your site files) |
| `/etc/nginx/nginx.conf` | Main configuration |
| `/etc/nginx/sites-available/` | Site configs (all) |
| `/etc/nginx/sites-enabled/` | Active site configs (symlinks) |
| `/var/log/nginx/access.log` | Every request |
| `/var/log/nginx/error.log` | Errors, the first place to look when debugging |

### 🧪 Basic Custom Server Block (optional)

```nginx
# /etc/nginx/sites-available/mysite
server {
    listen 80;
    server_name _;

    root /var/www/mysite;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
sudo mkdir -p /var/www/mysite
sudo ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default     # remove default site if needed
sudo nginx -t                                # ALWAYS test before reloading
sudo systemctl reload nginx
```

### 🔎 Useful Debug Commands

```bash
sudo nginx -t                         # check config syntax
sudo tail -f /var/log/nginx/error.log # live error log
sudo ss -tulpn | grep :80             # is something listening on port 80?
curl -I http://localhost              # check response headers
```

---

# 📊 Module 5 — EC2 Dashboard & Advanced Features

## 5.1 The Complete EC2 Dashboard

The left navigation menu of the EC2 console groups features like this:

| Section | Items | What it's for |
|---------|-------|---------------|
| **Instances** | Instances, Instance Types, **Launch Templates**, Spot Requests, **Savings Plans**, **Reserved Instances**, **Dedicated Hosts**, Capacity Reservations | Compute and pricing |
| **Images** | **AMIs**, AMI Catalog | Server templates |
| **Elastic Block Store** | **Volumes**, **Snapshots**, Lifecycle Manager | Disks and backups |
| **Network & Security** | **Security Groups**, **Elastic IPs**, Placement Groups, **Key Pairs**, Network Interfaces | Networking and access |
| **Load Balancing** | Load Balancers, Target Groups | Distribute traffic |
| **Auto Scaling** | Auto Scaling Groups | Automatic scaling and self-healing |

### 🖥️ Instance Details Tabs

| Tab | Shows |
|-----|-------|
| **Details** | IDs, IPs, DNS, AMI, type, AZ, IAM role |
| **Status and alarms** | Status checks and CloudWatch alarms |
| **Monitoring** | CPU, network, disk graphs (5-min default, 1-min with detailed monitoring) |
| **Security** | SG rules, IAM role, key pair |
| **Networking** | Interfaces, VPC, subnet, IPs |
| **Storage** | Attached EBS volumes |
| **Tags** | Labels |

### ⚙️ Instance State & Actions Menu

| Menu | Options |
|------|---------|
| **Instance state** | Stop, Start, Reboot, Hibernate, Terminate |
| **Actions → Security** | Modify security groups, Modify IAM role |
| **Actions → Networking** | Change source/destination check, attach network interface |
| **Actions → Image and templates** | **Create image (AMI)**, **Create template from instance** |
| **Actions → Instance settings** | Change instance type, termination protection, user data |
| **Actions → Monitor and troubleshoot** | Get system log, screenshot, EC2 Serial Console |

> [!TIP]
> Enable **Termination protection** on important servers to prevent accidental deletion. Changing the **instance type** requires the instance to be **stopped** first.

---

## 5.2 Instance Types

### 🏷️ Understanding the Naming Convention

```text
        m 7 i . large
        │ │ │   │
        │ │ │   └── Size   (nano, micro, small, medium, large, xlarge, 2xlarge ...)
        │ │ └────── Attribute / processor (i = Intel, a = AMD, g = Graviton/ARM)
        │ └──────── Generation (higher = newer, usually better price/performance)
        └────────── Family (m = general purpose)
```

| Suffix | Meaning |
|:------:|---------|
| `a` | AMD processor |
| `g` | AWS Graviton (ARM) processor |
| `i` | Intel processor |
| `d` | Local NVMe instance storage included |
| `n` | Enhanced networking |
| `e` | Extra memory or storage |
| `flex` | Flexible performance (e.g. `m7i-flex`) |

### 🧬 Instance Families

| Category | Families | Optimized for | Typical use cases |
|----------|----------|---------------|-------------------|
| **General Purpose** | `T`, `M` | Balanced CPU/RAM/network | Web servers, dev/test, small databases |
| **Compute Optimized** | `C` | High CPU | Batch processing, gaming, video encoding, HPC |
| **Memory Optimized** | `R`, `X`, `z` | Large RAM | In-memory databases, caching, big data analytics |
| **Storage Optimized** | `I`, `D`, `H` | High disk I/O | NoSQL, data warehousing, log processing |
| **Accelerated Computing** | `P`, `G`, `Inf`, `Trn`, `F` | GPU / ML chips / FPGA | AI/ML training and inference, graphics |
| **HPC Optimized** | `Hpc` | High-performance computing | Simulations, scientific workloads |

### ⚡ Burstable Instances (T-series)

`T` instances (`t2`, `t3`, `t3a`, `t4g`) earn **CPU credits** while idle and spend them during bursts.

| Mode | Behavior |
|------|----------|
| **Standard** | Throttles to baseline when credits run out |
| **Unlimited** | Keeps bursting but may incur **extra charges** |

Great for low-traffic websites and labs; poor for sustained heavy CPU.

### 📏 Example Sizes (illustrative)

| Type | vCPU | RAM |
|------|:----:|:---:|
| `t3.micro` | 2 | 1 GiB |
| `t3.small` | 2 | 2 GiB |
| `t3.medium` | 2 | 4 GiB |
| `m5.large` | 2 | 8 GiB |
| `c5.large` | 2 | 4 GiB |
| `r5.large` | 2 | 16 GiB |

> [!NOTE]
> Specs and availability change. Verify in **EC2 → Instance Types** or the AWS documentation.

### 🎯 How to Choose

1. Identify the workload: CPU-bound, memory-bound, I/O-bound, or GPU?
2. Start small, **measure** with CloudWatch, then **right-size**.
3. Consider **Graviton (`g`)** instances for better price/performance if your software supports ARM.
4. Check the price in your Region.

---

## 5.3 Status Checks

EC2 runs automated checks **every minute** to detect problems.

```mermaid
flowchart TB
    subgraph SC["Status Checks"]
        S["🔧 System Status Check<br/>AWS side: host hardware, power, network"]
        I["💻 Instance Status Check<br/>Your side: OS, kernel, config, memory"]
        E["💾 Attached EBS Status Check<br/>Volume reachability and I/O"]
    end
```

| Check | Monitors | Typical failures | Who fixes it? | Fix |
|-------|----------|------------------|---------------|-----|
| **System status** | AWS infrastructure under your instance | Host hardware failure, power/network loss | **AWS** | **Stop and start** the instance (moves it to new hardware) or use **auto-recovery** |
| **Instance status** | The OS and network config of your instance | Kernel panic, wrong network config, full disk, exhausted memory, corrupt file system | **You** | Reboot, check system log, fix config, use Serial Console |
| **Attached EBS status** | EBS volumes attached | Volume I/O problems | AWS / you | Check volume status, restore from snapshot |

### 📟 Reading the Status Column

| Display | Meaning |
|---------|---------|
| ✅ **2/2 checks passed** | Healthy |
| 🔄 **Initializing** | Just launched, wait a few minutes |
| ⚠️ **1/2 checks passed** | Investigate which check failed |
| ❌ **Insufficient data** | Not enough data yet |

### 🛟 Automation

- Create a **CloudWatch alarm** on `StatusCheckFailed_System` → action **Recover this instance**.
- Create an alarm on `StatusCheckFailed_Instance` → action **Reboot**.
- Use **Actions → Monitor and troubleshoot → Get system log / Get instance screenshot** to diagnose.

> [!NOTE]
> Status checks are **not** the same as CloudWatch monitoring or application health checks. A web app can be down while status checks still show 2/2.

---

## 5.4 AMI (Amazon Machine Image)

An **AMI** is a **template** that contains everything needed to launch an instance: **OS, pre-installed software, configuration, and storage mapping**.

### 🧱 What's inside an AMI

| Component | Description |
|-----------|-------------|
| **Root volume template** | Snapshot of the OS disk (EBS snapshot) |
| **Launch permissions** | Who can use it (private, specific accounts, public) |
| **Block device mapping** | Which volumes attach and how |
| **Metadata** | Architecture (x86_64/arm64), virtualization type, boot mode |

```mermaid
flowchart LR
    A["Running EC2<br/>(configured with NGINX, apps)"] -->|Create image| B[("AMI<br/>+ EBS Snapshot")]
    B -->|Launch| C["New EC2 #1"]
    B -->|Launch| D["New EC2 #2"]
    B -->|Copy| E[("AMI in another Region")]
    E -->|Launch| F["EC2 in other Region"]
```

### 🗂️ Types of AMIs

**By source**

| Type | Description |
|------|-------------|
| **AWS-provided (Quick Start)** | Official, maintained by AWS: Amazon Linux, Ubuntu, Windows, RHEL, etc. |
| **AWS Marketplace** | Pre-configured vendor software (may carry extra software cost) |
| **Community AMIs** | Shared publicly by other users; **use with caution** |
| **My AMIs** | Created by you or shared with your account |

**By root device**

| Type | EBS-backed | Instance store-backed |
|------|-----------|----------------------|
| Root volume | EBS | Temporary local storage |
| Stop/Start | ✅ Supported | ❌ Not supported |
| Data persistence | Persists | Lost on stop/terminate |
| Boot time | Fast | Slower |
| Popularity | **Most common** | Rare, legacy |

**Other classification:** by **architecture** (x86_64 / arm64), **OS** (Linux / Windows), **virtualization** (HVM is standard today), **boot mode** (BIOS / UEFI).

### 🛠️ Create an AMI from an Instance

1. EC2 → **Instances** → select the configured instance.
2. **Actions → Image and templates → Create image**.
3. Enter **Image name** (e.g. `ubuntu-nginx-v1`) and description.
4. **No reboot**: leave **unchecked** for a consistent file system (AWS reboots the instance briefly), or tick it to avoid downtime at the risk of inconsistency.
5. Add tags → **Create image**.
6. Track it under **Images → AMIs** until status is **Available**. A **snapshot** is created automatically under **Snapshots**.

### 📋 Copy an AMI (to another Region or within the same Region)

1. EC2 → **AMIs** → select the AMI.
2. **Actions → Copy AMI**.
3. Choose **Destination Region**, name, and optionally **encrypt** the snapshot.
4. Click **Copy AMI**, then switch to the destination Region and wait for **Available**.

**Why copy?**

- Launch the same server in **another Region** (disaster recovery, global rollout)
- **Encrypt** an unencrypted AMI
- Keep an independent **backup copy**

### 🔁 Share an AMI

Select AMI → **Actions → Edit AMI permissions** → add **AWS account IDs** (or make public, which is rarely wise).

### 🧹 Delete an AMI (two steps!)

1. **Deregister** the AMI (Actions → Deregister AMI).
2. **Delete the associated snapshot(s)** (Snapshots page). Otherwise you keep paying for them.

> [!IMPORTANT]
> **AMIs are Region-specific.** An AMI in `ap-south-1` is invisible in `us-east-1` until you copy it.

---

## 5.5 Launch Templates

A **Launch Template** saves all your instance launch settings so you can create instances **consistently** and **repeatably**, from the console, CLI, or an Auto Scaling Group.

### 📦 What it can store

AMI ID, instance type, key pair, security groups, subnet/network settings, EBS volumes, IAM instance profile, **user data**, tags, purchasing options (Spot), and more. **All fields are optional.**

### 🔄 Versioning

```mermaid
flowchart LR
    V1["Version 1<br/>t3.micro, AMI-A"] --> V2["Version 2<br/>t3.small, AMI-A"] --> V3["Version 3<br/>t3.small, AMI-B (default)"]
```

- A template can have **many versions**; you pick which is the **default**.
- Versions are **immutable**. To change anything, create a **new version**.
- Reference `$Default` or `$Latest` or a specific number when launching.

### ✅ Launch Template vs Launch Configuration

| Feature | Launch Template | Launch Configuration (legacy) |
|---------|:---------------:|:-----------------------------:|
| Versioning | ✅ | ❌ |
| Mixed instance types / Spot + On-Demand | ✅ | ❌ |
| Latest EC2 features | ✅ | ❌ |
| Status | **Recommended** | Deprecated; AWS recommends migrating |

### 🛠️ Create a Launch Template

1. EC2 → **Instances → Launch Templates → Create launch template**.
2. Name it (`web-server-template`) and add a version description.
3. Pick the **AMI**, **instance type**, **key pair**, **security group**.
4. (Optional) Under **Advanced details → User data**, add a bootstrap script:

```bash
#!/bin/bash
apt update -y
apt install -y nginx
systemctl enable --now nginx
echo "<h1>Server: $(hostname)</h1>" > /var/www/html/index.html
```

5. **Create launch template**.
6. Use it: **Actions → Launch instance from template**.

> [!TIP]
> Quick path: select a running instance → **Actions → Image and templates → Create template from instance**.

### 🎯 Where Launch Templates are used

- **Auto Scaling Groups**: automatically launch identical instances
- **Spot Fleet / EC2 Fleet**
- **Standardized deployments** across teams
- **Infrastructure as Code** workflows

---

## 5.6 Purchasing Options

```mermaid
flowchart TB
    P["💳 EC2 Purchasing Options"]
    P --> OD["On-Demand<br/>Pay per second, no commitment"]
    P --> RI["Reserved Instances<br/>1 or 3 year commitment"]
    P --> SP["Savings Plans<br/>$/hour commitment"]
    P --> SPOT["Spot Instances<br/>Spare capacity, up to ~90% off"]
    P --> DH["Dedicated Hosts / Instances<br/>Physical server isolation"]
    P --> CR["Capacity Reservations<br/>Reserve capacity in an AZ"]
```

| Option | How it works | Discount vs On-Demand | Commitment | Best for | Watch out |
|--------|--------------|:---------------------:|------------|----------|-----------|
| **On-Demand** | Pay per second (Linux) with no upfront cost | None (baseline) | None | Short-term, unpredictable, new apps, labs | Most expensive for long-running steady loads |
| **Reserved Instances (RI)** | Commit to instance attributes for **1 or 3 years** (Standard or Convertible; No/Partial/All upfront) | Up to ~72% | 1 or 3 years | Steady-state, predictable workloads (databases, core servers) | Less flexible; Standard RIs lock you in |
| **Savings Plans** | Commit to a **$ per hour** spend for 1 or 3 years | Up to ~72% | 1 or 3 years | Flexible commitment across instance types, Regions (Compute SP) or a family in a Region (EC2 Instance SP) | You pay the commitment even if usage drops |
| **Spot Instances** | Bid on **spare AWS capacity** | Up to ~90% | None | Fault-tolerant jobs: batch, CI/CD, big data, containers, stateless workers | AWS can reclaim with a **2-minute warning** |
| **Dedicated Hosts** | An entire **physical server** for you | Varies | On-Demand or 1/3 yr | Compliance, **BYOL** licensing (per-socket/core) | Most costly; you manage placement |
| **Dedicated Instances** | Instances on hardware dedicated to your account | Premium | None | Isolation without host-level control | Extra hourly fee |
| **Capacity Reservations** | Reserve capacity in a specific AZ | None by itself (pair with RI/SP for discounts) | None | Guaranteed capacity for events or critical DR | Pay whether you use it or not |

### 🧠 Quick Decision Guide

| Situation | Choose |
|-----------|--------|
| Learning, testing, unpredictable workload | **On-Demand** |
| 24x7 steady workload for 1–3 years | **Savings Plan / Reserved Instance** |
| Interruptible, flexible batch jobs | **Spot** |
| Strict compliance or license needs | **Dedicated Host** |
| Must guarantee capacity in an AZ | **Capacity Reservation** |

### 💰 Cost-Saving Tips

- 🛑 **Stop** instances you aren't using; **terminate** what you don't need.
- 🧹 Delete unused **EBS volumes, snapshots, AMIs, Elastic IPs**.
- 📏 **Right-size** using CloudWatch and AWS Compute Optimizer.
- 🧪 Use **Spot** for fault-tolerant jobs.
- 💡 Mix: Savings Plans for the baseline + On-Demand/Spot for peaks.
- 🔔 Set **AWS Budgets** alerts.

---

# 📝 Quick Revision Cheat Sheet

### 🔑 Core Concepts

| Term | One-liner |
|------|-----------|
| Virtualization | Many VMs on one physical machine via a hypervisor |
| Cloud | On-demand, pay-as-you-go IT services over the internet |
| IaaS / PaaS / SaaS | Infrastructure / Platform / Software as a Service |
| EC2 | Virtual servers in AWS (IaaS) |
| Region | Geographic area with multiple AZs |
| AZ | Isolated data center(s) inside a Region |
| AMI | Template used to launch instances (Region-specific) |
| Security Group | Stateful, allow-only firewall at instance level |
| Key pair | Public key on server + private key with you |
| EBS | Persistent block storage |
| Launch Template | Saved, versioned launch configuration |

### 🔢 Ports to Remember

```text
SSH   22   |  RDP  3389  |  HTTP 80  |  HTTPS 443
MySQL 3306 |  PostgreSQL 5432 | MS SQL 1433
```

### ⌨️ Command Cheat Sheet

```bash
# --- SSH ---
chmod 400 key.pem
ssh -i key.pem ubuntu@<IP>
ssh-keygen -t ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@<IP>

# --- Users ---
sudo adduser devuser
sudo usermod -aG sudo devuser

# --- NGINX ---
sudo apt update && sudo apt install nginx -y
sudo systemctl enable --now nginx
sudo nginx -t && sudo systemctl reload nginx
sudo tail -f /var/log/nginx/error.log

# --- System ---
df -h ; free -h ; top ; ss -tulpn
```

### ⚖️ Key Comparisons

| | | |
|---|---|---|
| **Stop** keeps data and EBS billed | vs | **Terminate** deletes the instance |
| **Public IP** changes on stop/start | vs | **Elastic IP** stays |
| **EBS** persistent | vs | **Instance Store** ephemeral |
| **Security Group** stateful, instance level | vs | **NACL** stateless, subnet level |
| **System check** = AWS problem | vs | **Instance check** = your OS problem |
| **Spot** cheap but interruptible | vs | **On-Demand** reliable but costlier |

---

# 🩺 Troubleshooting Guide

| ❗ Problem | 🔍 Likely cause | ✅ Fix |
|-----------|----------------|--------|
| `Permission denied (publickey)` | Wrong username, wrong key, or wrong key permissions | Use the correct user (`ubuntu`/`ec2-user`), correct `.pem`, `chmod 400` |
| `WARNING: UNPROTECTED PRIVATE KEY FILE` | Key permissions too open | `chmod 400 key.pem` |
| SSH `Connection timed out` | Port 22 not open to your IP, instance has no public IP, wrong subnet/route, or your IP changed | Edit SG inbound: SSH from **My IP**; check public IP, route table, internet gateway |
| SSH `Connection refused` | `sshd` not running | Use EC2 Instance Connect / Serial Console; `sudo systemctl start ssh` |
| RDP can't connect | Port 3389 closed or Windows still initializing | Open RDP to your IP; wait for 2/2 checks |
| "Get password" unavailable | Instance still booting or wrong key | Wait 4–5 min; upload the correct `.pem` |
| Website not loading | Port 80 not in SG, NGINX stopped, or using `https://` | Open port 80; `systemctl status nginx`; use `http://` |
| Browser shows default NGINX page after edit | Edited wrong file/cache | Check `/var/www/html/index.html`; hard refresh (`Ctrl+Shift+R`) |
| `nginx: [emerg] bind() to 0.0.0.0:80 failed` | Another service uses port 80 | `sudo ss -tulpn \| grep :80`; stop the other service |
| Public IP changed after restart | Normal for non-Elastic IPs | Use an **Elastic IP** or DNS name |
| Can't see instance | Wrong Region | Check the Region selector |
| `InsufficientInstanceCapacity` | AWS lacks capacity in that AZ | Try another AZ or instance type |
| `Instance limit exceeded` / `vCPU limit` | Service quota reached | Request a quota increase |
| Locked out after editing `sshd_config` | Bad config | Use EC2 Serial Console, Session Manager, or mount the volume on a rescue instance |
| Unexpected bill | Forgotten instances, EBS, snapshots, Elastic IPs, public IPv4 | Clean up; check **Billing → Cost Explorer** |

---

# 🎤 Interview Questions

<details>
<summary><b>1. What is the difference between virtualization and cloud computing?</b></summary>

Virtualization is the **technology** that creates multiple virtual machines on one physical host using a hypervisor. Cloud computing is a **service model** that delivers on-demand resources over the internet with self-service, elasticity and pay-as-you-go billing, and it typically uses virtualization underneath.
</details>

<details>
<summary><b>2. Explain IaaS, PaaS and SaaS with examples.</b></summary>

**IaaS**: raw infrastructure (EC2). **PaaS**: platform to run code without managing servers (Elastic Beanstalk, Heroku). **SaaS**: complete software delivered to users (Gmail, Office 365).
</details>

<details>
<summary><b>3. What is the difference between a Region and an Availability Zone?</b></summary>

A **Region** is a geographic area; an **AZ** is one or more isolated data centers within that Region. Deploying across multiple AZs gives high availability; deploying across Regions gives disaster recovery and lower latency to distant users.
</details>

<details>
<summary><b>4. What does "stateful" mean for Security Groups?</b></summary>

If a request is allowed in, the **return traffic is automatically allowed** regardless of outbound rules, and vice versa. NACLs are stateless and need explicit rules both ways.
</details>

<details>
<summary><b>5. Which ports do SSH and RDP use?</b></summary>

SSH: **22 (TCP)** for Linux. RDP: **3389 (TCP)** for Windows.
</details>

<details>
<summary><b>6. What happens to a public IP when an instance is stopped and started?</b></summary>

It **changes**. Use an **Elastic IP** for a fixed address.
</details>

<details>
<summary><b>7. Difference between Stop and Terminate?</b></summary>

**Stop** powers off the instance and keeps EBS data (no compute charge, storage still billed). **Terminate** permanently deletes the instance; the root volume is deleted by default.
</details>

<details>
<summary><b>8. What are the EC2 status checks?</b></summary>

**System status** (AWS hardware/network), **Instance status** (your OS/network config) and **Attached EBS status**. System failures are fixed by stop/start or auto-recovery; instance failures by you.
</details>

<details>
<summary><b>9. What is an AMI and is it Region-specific?</b></summary>

A template (OS + software + volume snapshot) for launching instances. Yes, it is Region-specific; copy it to use elsewhere.
</details>

<details>
<summary><b>10. Launch Template vs Launch Configuration?</b></summary>

Launch Templates support **versioning**, mixed instance types and newer EC2 features; Launch Configurations are legacy and deprecated.
</details>

<details>
<summary><b>11. When would you use Spot Instances?</b></summary>

For **fault-tolerant, flexible** workloads (batch jobs, CI, data processing, stateless containers) to save up to ~90%, accepting that AWS may reclaim capacity with a 2-minute notice.
</details>

<details>
<summary><b>12. How does SSH key-based authentication work?</b></summary>

The public key sits in `~/.ssh/authorized_keys` on the server; the client proves it owns the matching **private key** by signing a challenge. The private key never leaves the client.
</details>

<details>
<summary><b>13. How do you decrypt the Windows Administrator password?</b></summary>

Console → **Connect → RDP client → Get password** → upload the key pair's private `.pem` file → **Decrypt**.
</details>

<details>
<summary><b>14. What does the instance type <code>m7i.large</code> mean?</b></summary>

Family **m** (general purpose), generation **7**, Intel processor (**i**), size **large**.
</details>

---


---

# 🧠 Best Practices Summary

| Area | Do ✅ | Don't ❌ |
|------|------|---------|
| **Account** | Enable MFA, use IAM users/roles | Use the root user daily |
| **Access** | Key-based SSH; SSH/RDP only from known IPs | Open port 22/3389 to `0.0.0.0/0` |
| **Secrets** | Keep private keys offline, rotate when needed | Commit keys or credentials to Git |
| **Security Groups** | Least privilege; descriptive names/rules | Allow "All traffic" |
| **Patching** | `apt update && apt upgrade` regularly | Run outdated OS images |
| **Backups** | EBS snapshots and AMIs on a schedule | Assume instances are backed up automatically |
| **Cost** | Tag resources, set budgets, right-size, clean up | Leave test resources running |
| **HA** | Spread across multiple AZs | Depend on a single instance for production |

---

<div align="center">

### 🎓 Happy Learning!

*Practice every command yourself, break things in a lab (not in production), and always clean up after yourself.* ☁️


</div>
